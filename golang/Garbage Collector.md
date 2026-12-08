# Garbage Collector

**What it is:** Automatic memory management system in the [[Go Runtime]] that reclaims unused [[Heap]] memory, running concurrently with application code to minimize pause times

**Classic memory leaks don't exist in Go** - GC automatically frees unreachable memory. However, [[Memory Leaks]] can still occur when memory remains reachable (so GC won't free it) but is no longer actually used by your program.

## How GC Works: Mark-and-Sweep

Go uses a **tri-color mark-and-sweep** algorithm to identify and free garbage.

### Phase 1: Find Roots

**Roots** are starting points for reachability:
- Stack pointers (local variables in all [[Goroutine]] stacks)
- Global variables
- CPU registers holding pointers

These are the "known live" starting points.

### Phase 2: Mark Phase

**Traverse from roots, mark everything reachable:**

```
Root → Object A → Object B → Object C
                → Object D

Mark bits set: A ✓, B ✓, C ✓, D ✓
Object E (unreachable) → unmarked
```

**Implementation:** GC workers follow every pointer, setting a "mark bit" in the object's metadata. Marked = reachable = live.

### Phase 3: Sweep Phase

**Free unmarked objects:**
- Walk through [[Heap]], check mark bits
- Unmarked objects = garbage (no pointers to them)
- Return memory to allocator's free lists

**After sweep:** Only live objects remain, ready for next cycle.

## Concurrent GC

**Go's GC runs alongside your program** - not a full stop-the-world (STW) pause.

**How it works:**
- GC spawns multiple worker [[Goroutine|goroutines]] (scheduled normally in [[G-M-P Model]])
- Workers run on [[G-M-P Model|Ps]], doing marking/sweeping work
- Your application goroutines run concurrently on other Ps
- **Brief STW pauses** (<1ms typically) at start/end of cycle for stack scanning

**Concurrent marking safety:** [[Write Barriers]] are compiler-inserted checks on pointer writes during marking that prevent GC from missing newly-reachable objects when your code changes pointers mid-cycle.

**GC workers:** Multiple goroutines mark the heap in parallel for speed. More workers = faster GC completion, but steals more CPU from application.

## When Does GC Trigger?

**The runtime triggers GC automatically** when heap size crosses a threshold.

### GOGC: The Tuning Knob

**GOGC** controls how much heap can grow before next GC cycle.

**Formula:** `Next GC = live heap size × (1 + GOGC/100)`

**Default: GOGC=100**
```
After GC: 10MB live data
Next GC triggers at: 10MB × (1 + 100/100) = 20MB
(heap must double)
```

**Examples:**
```bash
GOGC=100  # Default - GC at 2x (10MB → 20MB)
GOGC=200  # GC at 3x (10MB → 30MB) - less frequent, more memory
GOGC=50   # GC at 1.5x (10MB → 15MB) - more frequent, less memory
GOGC=off  # Disable GC (dangerous - memory grows forever)
```

### Setting GOGC

**Environment variable:**
```bash
GOGC=200 go run main.go
```

**Programmatically:**
```go
import "runtime/debug"

debug.SetGCPercent(200)  // Same as GOGC=200
```

**Manual trigger (rarely needed):**
```go
runtime.GC()  // Force GC cycle now
```

**Trade-off:**
- Higher GOGC = less CPU (fewer GC cycles), more memory usage
- Lower GOGC = more CPU (more GC cycles), less memory usage

**Default GOGC=100 is optimal for most programs.** Only tune after profiling shows GC issues.

## Performance Implications

### CPU Cost: GC Pressure

**GC workers steal CPU time** from your application goroutines. More heap allocations = more frequent GC = more CPU stolen.

**High GC pressure example (bad):**
```go
// 1M heap allocations
for i := 0; i < 1_000_000; i++ {
    data := make([]byte, 100)  // New allocation each loop
    process(data)
}
```

**Low GC pressure example (good):**
```go
// 1 heap allocation, reused
buf := make([]byte, 100)
for i := 0; i < 1_000_000; i++ {
    process(buf)  // Reuse same buffer
}
```

**Rule of thumb:** If profiling shows **>20% CPU in GC**, optimize allocations.

### Pause Time

**STW pauses are brief:**
- Typically **100-500 microseconds** (0.1-0.5ms)
- Only matters for ultra-low-latency systems (trading platforms, real-time systems)
- Most applications won't notice <1ms pauses

**Large heaps = longer pauses:**
- 10GB+ live heap can cause 10-100ms pauses
- More live data = more to scan during STW phase

### Memory Overhead

**Live heap + garbage:**
- With GOGC=100, heap can reach **2x live data size** (worst case: just before GC)
- Example: 50MB live data → up to 100MB actual memory usage

## Reducing GC Pressure

**Strategies to minimize heap allocations:**

**1. Reuse allocations:**
```go
// Object pooling with sync.Pool
var bufPool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 1024)
    },
}

buf := bufPool.Get().([]byte)
// ... use buf ...
bufPool.Put(buf)  // Return for reuse
```

**2. Prefer stack allocation:**
- See [[Escape Analysis]] for rules on stack vs heap
- Check with `go build -gcflags='-m'` to verify allocations
- Keep data local, avoid returning pointers when possible

**3. Preallocate slices:**
```go
// Bad - repeated allocations during append
s := []int{}
for i := 0; i < 1000; i++ {
    s = append(s, i)  // May reallocate multiple times
}

// Good - single allocation
s := make([]int, 0, 1000)
for i := 0; i < 1000; i++ {
    s = append(s, i)  // No reallocation
}
```

**4. Avoid allocations in hot paths:**
- Don't create new objects in tight loops
- Don't use `fmt.Sprintf` in performance-critical code (allocates strings)
- Profile first, then optimize the hottest paths

## Detecting GC Issues

### 1. Live GC Trace

**GODEBUG environment variable:**
```bash
GODEBUG=gctrace=1 go run main.go
```

**Output:**
```
gc 1 @0.005s 3%: 0.018+1.3+0.076 ms clock, 0.054+0.35/1.2/0+0.23 ms cpu, 4->4->3 MB, 5 MB goal, 4 P
```

**Key metrics:**
- `3%` = GC used 3% of total CPU time (**>20% is problem**)
- `4->4->3 MB` = heap before GC → after mark → after sweep
- `0.018+1.3+0.076 ms` = STW + concurrent + STW pause times

### 2. Programmatic Memory Stats

```go
import "runtime"

var m runtime.MemStats
runtime.ReadMemStats(&m)

fmt.Printf("Alloc: %v MB\n", m.Alloc/1024/1024)           // Current heap
fmt.Printf("TotalAlloc: %v MB\n", m.TotalAlloc/1024/1024) // Cumulative allocations
fmt.Printf("NumGC: %v\n", m.NumGC)                         // Number of GC cycles
fmt.Printf("PauseTotal: %v ms\n", m.PauseTotalNs/1e6)      // Total pause time
```

### 3. Profiling for Allocation Hotspots

**CPU profiling:**
```bash
go test -cpuprofile=cpu.prof
go tool pprof cpu.prof
> top  # See where CPU is spent
```

Look for `runtime.mallocgc` high in profile = lots of allocations.

**Heap profiling:**
```bash
go test -memprofile=mem.prof
go tool pprof mem.prof
> top  # See allocation hotspots
```

**Production profiling (pprof HTTP):**
```go
import _ "net/http/pprof"

go func() {
    log.Println(http.ListenAndServe("localhost:6060", nil))
}()
```

Visit `http://localhost:6060/debug/pprof/` for live profiling in production.

**Workflow:** Start with `GODEBUG=gctrace=1` to check GC %. If high, use pprof to find allocation hotspots.

## Gotchas and Edge Cases

### 1. Use defer for Cleanup, Not GC

**Bad - relying on GC timing:**
```go
func process() {
    file, _ := os.Open("data.txt")
    // Hope GC closes file eventually... unpredictable!
}
```

**Good - explicit cleanup:**
```go
func process() {
    file, _ := os.Open("data.txt")
    defer file.Close()  // ✅ Runs on function exit (predictable)
}
```

**Why:** GC timing is unpredictable (might run seconds later, or not at all before program exits). Use `defer` for resources that need prompt cleanup (files, connections, locks).

### 2. Memory Not Returned to OS Immediately

**What happens:**
- GC frees memory back to Go's allocator (reusable by your program)
- OS doesn't see memory freed immediately
- Runtime returns memory to OS slowly (~5+ minutes of being idle)

**Why:** Avoids syscall overhead if you allocate again soon. Go assumes you'll reuse memory.

**Implication:** Your program's memory footprint (as seen by OS) stays high even after freeing lots of data. This is normal behavior, not a leak.

### 3. Large Heaps = Longer Pauses

**The problem:**
- More live data = more to scan during STW phase
- 10GB heap can have 10-100ms pauses (vs <1ms for small heaps)

**Solutions:**
- Reduce live heap size (avoid keeping large data structures in memory)
- Tune GOGC to trigger more frequently (smaller heap per cycle)
- Use external memory (mmap, off-heap storage via [[CGo]] 🔵)

### 4. Global Variables Are Never Collected

```go
var cache = make(map[string]*Data)

func addToCache(key string, data *Data) {
    cache[key] = data  // ❌ Stays in memory forever
}
```

**Why:** Global variables are always GC roots (always reachable). Large global maps/slices = permanent memory.

**Solutions:**
- Explicit cleanup: periodically remove old entries
- Size limits: evict entries when map reaches threshold
- Use `sync.Map` or LRU cache with eviction policy
- Weak references (via external libraries, not built-in)

## Relationship to Other Concepts

**[[Heap]]:** GC only manages heap memory. [[Stack]] memory is automatically freed on function return (zero GC cost). Understanding when data escapes to heap ([[Escape Analysis]]) determines GC pressure.

**[[Escape Analysis]]:** Compiler optimization that keeps data on [[Stack]] when safe, avoiding heap allocation. Variables that don't escape never create GC work. Reducing escapes = less GC pressure.

**[[G-M-P Model]]:** GC workers are regular [[Goroutine|goroutines]] scheduled on [[G-M-P Model|Ps]]. They compete for CPU time with application goroutines. Understanding the scheduler explains why GC steals application performance.

**[[Go Runtime]]:** GC is a component of the runtime (along with [[Go Scheduler]], [[Network Poller]], memory allocator). The runtime automatically manages GC without programmer intervention.

**[[sync.Pool]]:** Standard library type for object pooling to reduce allocations. Pool stores reusable objects; GC can clear the pool during collection. Primary use case: reducing GC pressure in hot paths.

**Performance:** More heap allocations = more GC pressure = more CPU stolen = slower program. This is why allocation profiling and optimization matter in performance-critical code.

## Key Takeaways

1. **Automatic and concurrent** - GC runs as regular goroutines, mostly without stopping your program
2. **Mark-and-sweep** - finds roots, marks reachable objects, sweeps unmarked garbage
3. **GOGC controls frequency** - default 100 means GC at 2x heap growth (good for most programs)
4. **GC pressure = allocation rate** - more heap allocations = more CPU spent in GC
5. **STW pauses are brief** - typically <1ms, only matters for ultra-low-latency systems
6. **Detect with gctrace** - `GODEBUG=gctrace=1` shows GC %, >20% means optimize
7. **Reduce pressure** - reuse allocations, prefer stack, preallocate, avoid hot-path allocations
8. **Use defer, not GC** - never rely on GC timing for resource cleanup

The beauty of Go's GC is that it's automatic and generally "good enough" - most programs never need to think about it. When you do care (high-performance systems), the tools exist to measure and optimize allocation patterns. Profile first, optimize only when needed.
