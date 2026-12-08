# Go Runtime Facts - Official Source Verification

**Purpose:** Reference document with verified facts from official Go source code. Use this to verify vault accuracy.

**Last Updated:** 2026-04-30

---

## Verified from Go Source Code

### Stack Sizes
**Source:** `runtime/stack.go`
```go
const stackMin = 2048
```
- **Goroutine initial stack:** 2048 bytes (2KB)
- **OS thread stack:** Platform-dependent, typically 1MB on Linux/Mac, 2MB on Windows

### Queue Capacities
**Source:** `runtime/runtime2.go` line 802-818
```go
runq [256]guintptr
```
- **P local queue capacity:** 256 goroutines
- **Global queue:** Unbounded (dynamic)

### Thread Creation at Startup
**Source:** `runtime/proc.go`

**Initial threads:**
1. **m0** - Main thread (exists from program start)
2. **sysmon** - System monitor thread (created in `main()` function, lines 173-177)
3. **CGo extra M** - Created IF `iscgo || GOOS == "windows"` (lines 1951-1960, see issue #6751)

**Total at startup:** 2-3 threads (m0 + sysmon + optional CGo extra)

### GOMAXPROCS
**Source:** `runtime/proc.go`, Go FAQ

- **Controls:** P count (logical processors), NOT M count
- **Default:** `runtime.NumCPU()` (number of CPU cores)
- **Effect:** Maximum parallelism, not thread count
- **Ms created:** Lazily, as needed (blocking, work overflow)

### M (OS Thread) Creation Triggers
**Source:** `runtime/proc.go`

**Lazy creation - Ms created when:**
1. M blocks on syscall/CGo
2. Global queue has work (overflow from local at 256)
3. Sysmon wakes idle P (rare)

**NOT created:** Just because P has work or goroutines exist

### Goroutine Creation
**Source:** `runtime/proc.go`, `runtime/stack.go`

**When `go func()` called:**
1. Allocate stack (2KB) in heap
2. Create G structure (metadata)
3. Set PC to function's first instruction
4. Add to current P's local queue (or global if full at 256)
5. Continue current goroutine (no immediate switch)

---

## Claims Still Needing Verification

### Async Preemption Timing
**Claim in vault:** "10ms threshold for forced preemption"
**Status:** Could not locate `forcePreemptNS` constant in proc.go or runtime2.go
**Action needed:** Check other runtime files or mark as approximate

### Work Stealing Amount
**Claim in vault:** "Steals 50% of victim's queue"
**Status:** Not yet verified from source
**Action needed:** Check work stealing implementation

### Global Queue Check Frequency
**Claim in vault:** "Checks global queue every ~61 iterations"
**Status:** Not yet verified from source
**Action needed:** Check scheduler implementation

### Context Switch Costs
**Claim in vault:** "~1-2μs save/restore, ~10-100μs total with cache pollution"
**Status:** These are benchmarks, not source code constants
**Action needed:** Mark as approximate or cite benchmark source

### Sysmon Sleep Timing
**Claim in vault:** "20μs (busy) to 10ms (idle)"
**Status:** Not yet verified from source
**Action needed:** Check sysmon implementation

---

## Official Go Documentation URLs

- **FAQ:** https://go.dev/doc/faq
- **Effective Go:** https://go.dev/doc/effective_go
- **Language Spec:** https://go.dev/ref/spec
- **Runtime Source:** https://go.dev/src/runtime/
- **Key files:**
  - proc.go: Scheduler, M/P management
  - runtime2.go: Core data structures
  - stack.go: Stack management
  - mgc.go: Garbage collector
  - preempt.go: Preemption logic

---

## How to Use This Document

1. **Before adding to vault:** Check this document first
2. **If claim not here:** Verify from official Go source
3. **Update this document:** When you verify new facts
4. **Mark uncertainties:** Use "~" for approximations, note "implementation detail"
5. **Never trust vault alone:** Always cross-reference with official sources
