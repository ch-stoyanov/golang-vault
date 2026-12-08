# G-M-P Model

**What it is**: Go scheduler's three-component architecture - G (goroutine), M (OS thread), P (execution context)

## The Three Components

### G (Goroutine)
- Work item to execute
- Lightweight [[User Thread]] (~2KB initial [[Stack]])
- Contains: code to run, stack, [[Program Counter]]

### M (Machine)
- [[OS Thread]] - the actual worker/executor
- Runs on [[CPU Core]]
- **Dynamic count**: Runtime creates/destroys as needed (you don't control directly)
- Created when: Ms block on syscalls, global queue has work
- Name misleading - it's literally just an OS thread, not a "machine"
- Size: ~1MB+ each

### P (Processor)
- **Execution context** - queue + scheduling state + memory cache
- **Fixed count**: Set by [[GOMAXPROCS]] at startup (default = CPU cores)
- Represents **parallelism capacity** - max goroutines running simultaneously
- Contains: local queue (256 capacity), scheduling state, mcache
- Name misleading - it's primarily a queue + context, not a "processor"
- Size: ~100KB total for all Ps

**User's insight:** "P is the future work + necessary stuff around it"

## Key Distinction: P vs M

**P (Processor) - User Controlled:**
- Count = [[GOMAXPROCS]] (default: number of CPU cores)
- **Fixed at startup** - doesn't change during execution
- Represents **parallelism capacity** (max goroutines running simultaneously)
- Example: GOMAXPROCS=8 → max 8 goroutines can execute at once

**M (Machine) - Runtime Controlled:**
- Count = **dynamic** (starts at 2-3, grows as needed)
- Runtime creates when: M blocks on syscall, global queue overflows
- Represents **OS threads** (actual workers)
- Example: 8 Ps, but could have 20 Ms (some blocked, some idle)

**Why more Ms than Ps?**
- Ms block on syscalls/IO → need extra Ms to keep Ps busy
- Idle M pool enables fast handoff (1μs vs 1ms to create new)
- P = slots for parallel work, M = workers (some waiting/blocked)

## Why P Exists

**Key insight**: P is **movable** between Ms

**Scheduler is distributed**: [[Go Scheduler]] code runs independently on each M (not centralized). Each M picks from its own P's queue, coordinating through shared structures. See [[M:N Threading]] for how this distributed scheduling enables the M→N mapping.

### The Problem Without P
> [!example]- Code Example
> ```text
> M1 (blocked on syscall)
>   ├─ Queue [G1, G2, G3, G4]  ← STUCK with blocked thread!
>   └─ Running goroutine (blocked in syscall)
> 
> M2 (idle) ← can't access M1's queue
> ```

### The Solution With P
> [!example]- Code Example
> ```text
> M1 (blocked on syscall)
>   └─ Running goroutine only (blocked in syscall)
> 
> P1 [G1, G2, G3, G4] ← DETACHES and moves to M2
> 
> M2 (was idle)
>   └─ Gets P1, keeps running G1-G4
> ```

**Why this matters:**
- When M blocks on [[Syscall]], P detaches and moves to different M
- Waiting goroutines (in P's queue) keep running
- Running goroutine stays with blocked M (not in P)
- Enables parallelism even when threads block

## P Contents

**What P holds:**
- **Local queue** - up to 256 goroutines waiting to run
- **Scheduling state** - runtime metadata
- **mcache** - memory allocation cache for fast allocation

**What P does NOT hold:**
- Currently running goroutine (that's attached to M, not in queue)

## GOMAXPROCS

**Sets P count** (default = number of [[CPU Core|CPU cores]])

> [!example]- Code Example
> ```go
> runtime.GOMAXPROCS(n)  // Set P count to n
> // P count = parallelism limit
> // More Ps = more goroutines can run simultaneously
> ```

**Key points:**
- Controls **parallelism** (how many goroutines run in parallel)
- Does NOT control M count (Ms created dynamically by runtime)
- Setting GOMAXPROCS=1 → single-threaded execution (for debugging)
- Setting GOMAXPROCS > cores → can help with blocking I/O, hurts pure CPU work

## M Count (Not User Controlled)

**Cannot directly set M count** - runtime manages it automatically

**Only limit available:**
```go
debug.SetMaxThreads(n)  // Hard cap on Ms (use cautiously)
```

**Why you can't control M count:**
- Runtime needs flexibility to create Ms when threads block
- M creation is a response to blocking, not parallelism planning
- P count controls parallelism; M count is an implementation detail

### Typical Setup
> [!example]- Real System Example
> ```text
> 8 CPU cores
> 8 Ps (GOMAXPROCS=8, fixed)          ← You control this
> ~10-20 Ms (created as needed)       ← Runtime controls this
> 10,000+ goroutines
> 
> Why 10-20 Ms for 8 Ps?
> - Some Ms blocked on syscalls
> - Idle M pool for fast handoff
> - Only 8 Ms actively running (one per P)
> ```

## M Creation (Lazy)

**Start with 1 M (m0)** at program startup

**Additional Ms at startup:**
- Sysmon M (system monitor, runs outside G-M-P)
- CGo extra M (if using [[CGo]] or on Windows - see Go issue #6751)

**Total at startup:** 2-3 Ms (m0 + sysmon + optional CGo extra)

**Create more Ms only when:**
1. Global queue has work (overflow from local at 256)
2. M blocks on [[Syscall]]/[[CGo]]
3. Sysmon wakes idle P (rare, background)

**NOT created** just because P has work

### Why More Ms Than Ps

**Idle pool for fast handoff:**
- Creating thread: ~1ms
- Reusing from pool: ~1μs (1000x faster!)
- Idle Ms destroyed after ~10 minutes

### Example: 100 Goroutines, No Blocking
> [!example]- Code Example
> ```text
> 100 goroutines, no syscalls, no blocking
> → Stays on single M + single P
> → NO parallelism! (until something blocks)
> ```

**One [[Syscall]] changes everything:**
- Goroutine makes syscall → M1 blocks
- P detaches from M1
- Runtime creates/reuses M2
- P moves to M2
- Now 2 Ms running → parallelism begins

## P Creation (Eager)

**All Ps created at startup** (GOMAXPROCS count)

**Why pre-create:**
- Cheap (~100KB total)
- Ready capacity
- No latency when needed
- Simpler runtime

**Ps are slots** (infrastructure, cheap)
**Ms are workers** (expensive, create on demand)

## Syscall Blocking Mechanics

**What happens:**
1. Goroutine makes [[Syscall]] (e.g., read file)
2. M hands control to OS kernel
3. Hardware does I/O work, **M waits in kernel**
4. M cannot do other work (blocked in OS)

**Scheduler response:**
1. P detaches from blocked M
2. Running goroutine stays with M (not in queue)
3. P (with queue) moves to new/idle M
4. Waiting goroutines keep running

**When syscall completes:**
- M tries to reacquire a P
- If none available: goroutine goes to global queue
- M goes idle (or parks)

## Real-World Behavior

### Pure CPU Work (No Blocking)
> [!example]- Code Example
> ```text
> 100 goroutines, pure CPU work, no syscalls
> 8 cores, GOMAXPROCS=8 (8 Ps)
> 
> Result: Stays on 1 M initially
> → Limited by single thread until queue overflows!
> → Work stealing eventually activates other Ms
> ```

### With Any Blocking
> [!example]- Code Example
> ```text
> 100 goroutines, 1 makes syscall
> 8 cores, GOMAXPROCS=8
> 
> Result: M1 blocks → M2 created → parallelism
> → Work stealing distributes load
> → Full utilization across cores
> ```

## Confusing Names

**Why the names are misleading:**

| Name | Actual Meaning | Better Name Would Be |
|------|----------------|---------------------|
| M (Machine) | OS thread, literally | Worker, Thread |
| P (Processor) | Queue + context | Context, WorkQueue |

**Historical:** Names from 2012 design doc, abstract terminology, stuck now

## Understanding the Design Choices

The P component serves as a movable execution context, not just a simple queue. It contains the local queue, scheduler state, and memory cache (mcache), and can move between Ms when an M blocks. This mobility is crucial for maintaining system responsiveness.

During a [[Syscall]], the running goroutine stays attached to the M while the P detaches and moves to another M. The P contains only waiting goroutines in its queue, not the currently executing one. This separation allows the system to continue processing queued work even when the executing goroutine blocks.

The system maintains more Ms than Ps to create an idle pool for fast handoff when an M blocks. Creating a new thread takes approximately 1ms, while reusing an existing thread from the idle pool takes only about 1μs - a 1000x performance difference. This pool enables rapid response to blocking operations.

M creation follows a lazy strategy rather than proactive allocation. The runtime doesn't create Ms simply because a P has work. New Ms are created only when necessary: when the global queue overflows (local queue exceeds 256 capacity), when an M blocks on a [[Syscall]], or when [[Sysmon]] detects a need for additional parallelism.

In contrast, all Ps are pre-created at startup because they're cheap (approximately 100KB total for all Ps) and provide ready capacity. Ps function as slots in the infrastructure, while Ms represent expensive OS thread resources. This design keeps the runtime simpler and meets performance expectations.

The naming of components can be confusing. M stands for "Machine" but is literally just an [[OS Thread]], and P stands for "Processor" but is really a queue plus execution context. These abstract names originate from the 2012 design document and cannot be changed now due to widespread adoption throughout the codebase and documentation.

This model is used by [[Go Scheduler]] to manage [[Goroutine|goroutines]], coordinating with [[Sysmon]] for monitoring. The P's movability enables [[Work Stealing]] and handles [[Syscall]] blocking. [[GOMAXPROCS]] controls P count, while [[Stack Growth]] manages each G's dynamic stack expansion. The [[Network Poller]] integrates with this model for efficient I/O. See [[Blocking IO]] for how external resources affect the model.

