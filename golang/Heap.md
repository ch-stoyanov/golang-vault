# Heap

**What it is:** Shared memory region in RAM for dynamic allocations that outlive function scope, managed by the [[Go Runtime]]'s memory allocator and [[Garbage Collector]]

## Heap vs Stack

| Aspect | Stack | Heap |
|--------|-------|------|
| **Ownership** | Per-[[Goroutine]] (private) | Shared across all [[Goroutine\|goroutines]] |
| **Allocation** | Automatic (move stack pointer) | Explicit (`new()`, `make()`, `&T{}`) |
| **Deallocation** | Automatic (function returns) | [[Garbage Collector]] decides |
| **Speed** | Fast (~2-3ns) | Slower (~10-100ns small, ~1-10μs large) |
| **Lifetime** | Function scope only | Until GC collects |
| **Size** | Small (2KB initial, grows to ~MB) | Large (GBs available) |
| **Access** | Single [[Goroutine]] only | Any [[Goroutine]] (needs [[Mutex\|sync]]!) |

**Key distinction:** [[Stack]] data disappears when function returns (volatile). Heap data persists until no longer referenced (durable).

## Why Heap is Slower Than Stack

**Stack allocation (~2-3ns):**
1. Check space available (already done at function entry)
2. Move stack pointer (one instruction: `SP -= 8`)
3. Write data

**Heap allocation is 5-1000x slower for three reasons:**

### 1. Finding Free Space

**Stack:** Next free spot always known (stack pointer points to it)

**Heap:** Must search for suitable free block in fragmented memory:
```
Heap memory (fragmented):
[used][free 8B][used][free 100B][used][free 50B]
       ↑ too small        ↑ perfect!        ↑ too big
```

Runtime searches free lists to find best-fit block. Small allocations use fast-path cache (per-P mcache), large allocations use central allocator with contention.

### 2. Bookkeeping Metadata

**Stack:** No metadata - function returns, entire frame freed

**Heap:** Must track allocation size, type information (which bytes are pointers), liveness (is this reachable?), and free list pointers. Each heap allocation requires writing metadata, zeroing memory, and maintaining data structures.

### 3. Garbage Collection Overhead

**Stack:** Freed immediately on function return (zero cost)

**Heap:** [[Garbage Collector]] must periodically:
- Mark phase: trace pointers from roots, mark reachable objects
- Sweep phase: find unreachable objects, free them
- Concurrent work: GC runs alongside program (steals CPU time)

More heap allocations = more "GC pressure" = GC runs more frequently.

## Heap Organization

Go organizes heap by allocation size for efficiency:

```
Heap Structure:
├─ Tiny allocations (< 16 bytes)    → Per-P cache, very fast
├─ Small allocations (16B - 32KB)   → 67 size classes
└─ Large allocations (> 32KB)       → Direct from OS via mmap()
```

### Size Classes (16B - 32KB)

Small allocations use **67 pre-defined size classes**: 8B, 16B, 32B, 48B, ... 32KB

**When you allocate 25 bytes:**
- Runtime rounds up to nearest class: **32 bytes**
- Some space wasted (~7 bytes), but allocation is fast
- Trade-off: waste space vs. fast reuse

**Why size classes?**
- Reduces fragmentation (keep similar sizes together)
- Fast reuse (freed 32B block reuses for another 32B allocation)
- No searching for perfect fit

### Per-P Memory Cache (mcache)

Each [[G-M-P Model|P]] has its own memory cache holding **pointers to free blocks** in the shared heap:

```
                    One Shared Heap (in RAM)
         ┌──────────────────────────────────────────┐
         │  [8B blocks][16B blocks][32B blocks]...  │
         └──────────────────────────────────────────┘
                    ↑           ↑           ↑
                    │           │           │
            P1's mcache     P2's mcache     P3's mcache
            (pointers to    (pointers to    (pointers to
             free blocks)    free blocks)    free blocks)
```

**Allocation fast path:**
1. Need 8 bytes → check P's mcache for free 8B block pointer
2. Cache hit? → Use it! (~10ns, no lock)
3. Cache miss? → Lock central allocator, grab batch, refill cache

**Why per-P?** Eliminates lock contention - each P allocates independently from its cache. Only locks when cache needs refilling.

### Large Allocations (> 32KB)

```go
huge := make([]byte, 1_000_000)  // 1MB
```

**Process:**
1. Runtime sees: size > 32KB
2. Skip size classes and mcache entirely
3. Make syscall to OS: `mmap()` (Linux/macOS) or `VirtualAlloc` (Windows)
4. OS allocates memory pages
5. Return pointer

**Why bypass caching?** Large objects are rare. Pre-allocating many 1MB blocks per P would waste heap memory. Direct OS allocation is slow (~1-10μs) but acceptable for rare large allocations.

## Memory Layout

**Process memory in RAM:**

```
High addresses
┌────────────────────┐
│   Kernel space     │
├────────────────────┤
│   Stack (G1) ↓     │ ← Many small regions, per-[[Goroutine]]
├────────────────────┤
│   Stack (G2) ↓     │
├────────────────────┤
│   Stack (G3) ↓     │
├────────────────────┤
│   [free space]     │
│                    │
│   Heap ↑           │ ← One shared region, grows upward
├────────────────────┤
│   Data segment     │ ← Global variables
├────────────────────┤
│   Code segment     │ ← Compiled instructions
└────────────────────┘
Low addresses
```

**Key points:**
- **Heap:** One shared region, all [[Goroutine|goroutines]] access via pointers
- **Stacks:** Many small regions, each [[Goroutine]] has private stack
- **Heap grows upward** (toward high addresses), **stacks grow downward** (toward low addresses)

## Stack Privacy vs Heap Sharing

**Stacks are private:** Each [[Goroutine]]'s [[Stack]] is isolated. You cannot access another goroutine's stack variables - the language design prevents this through scoping rules and [[Escape Analysis]]. Stack variables are temporary (function scope only) and have no shareable address.

**Heap is shared:** All [[Goroutine|goroutines]] can access heap data via [[pointers]]. This enables communication but requires synchronization ([[Mutex]], [[Channels]]) to prevent [[Race Conditions]]. Heap objects have stable addresses and flexible lifetimes.

**Note on `unsafe` package:** While the `unsafe` package allows raw memory access bypassing Go's safety guarantees, accessing another goroutine's stack this way is both difficult (requires manual address calculation) and unpredictable (undefined behavior if stack moves or is freed). The `unsafe` package is rarely needed and should be avoided in normal code.

## When Data Goes to Heap

The compiler's [[Escape Analysis]] automatically determines stack vs heap allocation. Variables go to heap when they:

1. **Escape function scope** - returned via pointer, stored in global/long-lived struct
   ```go
   func create() *int { x := 42; return &x }  // x → heap
   ```

2. **Shared across [[Goroutine|goroutines]]** - captured by closure launched with `go`
   ```go
   x := 42; go func() { fmt.Println(x) }()  // x → heap
   ```

3. **Too large for stack** - large arrays that would overflow small stack
   ```go
   var huge [1_000_000]int  // → heap
   ```

4. **Unknown size at compile time** - slices/maps with runtime-determined size
   ```go
   make([]int, n)  // n is runtime value → heap
   ```

5. **Assigned to interface** - interface values usually require heap allocation
   ```go
   var i interface{} = 42  // → heap (usually)
   ```

**Otherwise:** [[Stack]] allocation (default, faster, no GC cost)

**Check allocation decisions:**
```bash
go build -gcflags='-m' main.go
# Output: "moved to heap: x" or "x does not escape"
```

See [[Escape Analysis]] for complete rules, compiler behavior, and optimization techniques.

## Performance Implications

**Heap allocations create "GC pressure":**

```go
// High GC pressure (bad)
for i := 0; i < 1_000_000; i++ {
    x := make([]byte, 100)  // 1M heap allocations
    process(x)
}

// Low GC pressure (good)
buf := make([]byte, 100)  // 1 heap allocation
for i := 0; i < 1_000_000; i++ {
    process(buf)  // Reuse same buffer
}
```

**Optimization strategies:**
- **Prefer stack allocation** when possible (compiler decides via [[Escape Analysis]])
- **Reuse allocations** instead of allocating in loops
- **Object pooling** with `sync.Pool` for frequently allocated/freed objects
- **Preallocate slices** with known capacity to reduce repeated allocations

See [[Garbage Collector]] for how heap memory is reclaimed and GC tuning strategies.

## Who Manages the Heap

The **memory allocator** (component of [[Go Runtime]]) manages all heap allocations. When you write `new(int)`, `make([]int, 10)`, or `&User{}`, the compiler generates calls to runtime functions:

- `new(T)` → `runtime.newobject()`
- `make([]T, n)` → `runtime.makeslice()`
- `make(map[K]V)` → `runtime.makemap()`
- `make(chan T)` → `runtime.makechan()`

The memory allocator coordinates with [[G-M-P Model]] (per-P caches), [[Garbage Collector]] (tracks liveness), and OS (large allocations). You never directly manage heap memory - the runtime handles everything automatically.

## Heap and Concurrency

**Shared access requires synchronization:**

```go
counter := &Counter{}  // Heap allocation, shared

go func() { counter.Increment() }()  // Goroutine 1
go func() { counter.Increment() }()  // Goroutine 2

// Without Mutex → race condition!
// With Mutex → safe concurrent access
```

Heap objects accessed from multiple [[Goroutine|goroutines]] need [[Mutex]], [[Atomic Operations]], or [[Channels]] for safe access. [[Stack]] variables never need synchronization (private to goroutine).

See [[Race Conditions]] for why unsynchronized heap access causes bugs, and [[Mutex]] / [[Channels vs Mutex]] for synchronization strategies.
