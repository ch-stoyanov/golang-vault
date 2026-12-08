# Go Scheduler

**What it is**: Go runtime component that manages [[Goroutine|goroutines]]

## What It Does

The Go scheduler is **distributed** - not one central component, but code that runs on each [[OS Thread]]:

**Primary responsibilities:**
1. **Pick next goroutine** - which [[Goroutine]] runs on which [[OS Thread]]
2. **Switch between goroutines** - using [[Yield Points]]
3. **Track goroutine states** - running, ready, blocked
4. **Create new goroutines** - allocate stack, metadata when `go func()` called
5. **Handle M→N mapping** - global queue checks, [[Work Stealing]]
6. **Manage P detachment** - when M blocks, move P to different M
7. **Coordinate with [[Sysmon]]** - respond to preemption requests

**Part of [[Go Runtime]]** code - loaded into memory, executed on each M.

## The Hierarchy
> [!example]- Code Example
> ```text
> Go Scheduler manages: Goroutines
>     ↓ which run on
> OS Scheduler manages: OS Threads
>     ↓ which run on
> Hardware: CPU Cores
> ```

Two schedulers, two levels. They cooperate, don't conflict.

## Distributed Scheduling

**Not centralized:**
> [!example]- Code Example
> ```text
> ❌ [One Scheduler Boss]
>       ↓ commands
>    M1, M2, M3 (workers obey)
> ```

**But distributed:**
> [!example]- Code Example
> ```text
> ✅ M1 runs scheduler code → picks from P1
>    M2 runs scheduler code → picks from P2
>    M3 runs scheduler code → picks from P3
> ```

Each [[OS Thread]] independently runs scheduler code to manage its work. See [[M:N Threading]] for how this enables the M→N mapping.

**Where scheduler code lives:** Memory's Code Section (loaded from Go binary at startup). All Ms jump to same scheduler code addresses.

## How It Switches Goroutines

Go has **3 mechanisms** to prevent goroutine hangs:
1. **[[Yield Points]]** - compiler-inserted checks (cooperative)
2. **Function call hooks** - every function call checks
3. **[[Async Preemption]]** - forced after 10ms (backup)

See [[Yield Points]] and [[Goroutine Hang Prevention]] for details.

## How Switching Works at Instruction Level

**Memory Layout Example**:
> [!example]- Code Example
> ```text
> Address 1000-1500: Go scheduler code
> Address 2000-2100: Goroutine A code
> Address 3000-3100: Goroutine B code
> Address 4000-4100: Goroutine C code
> ```

All code coexists in memory from the start. Nothing gets "added" at runtime.

**Execution Flow**:
1. Program counter = 1000 (scheduler runs)
2. Scheduler decides: run Goroutine A
3. JUMP to 2000 (program counter now = 2000)
4. Execute Goroutine A's instructions
5. Hit yield point: JUMP to 1200 (back to scheduler)
6. Scheduler decides: run Goroutine B
7. JUMP to 3000 (program counter = 3000)
8. Execute Goroutine B's instructions

**Key insight**: Code doesn't change or get "added". CPU jumps between different addresses via [[Program Counter]]. All code coexists in memory.

## Why 3 Mechanisms Needed

**Problem 1: Infinite loop without function calls**
> [!example]- Code Example
> ```go
> for { x = x + 1 }  // No function calls!
> ```
→ Mechanism 1 catches it (loop back-edge check)

**Problem 2: Optimized code might skip checks**
→ Mechanism 3 forces it after 10ms

**Normal code with function calls**
→ Mechanism 2 handles it naturally

## Can Goroutine Hang OS Thread?

**In pure Go code**: Very very rarely
- 3 mechanisms prevent it
- Even rogue goroutine gets preempted after 10ms

**Edge cases that can hang**:
- Blocking [[Syscall|syscalls]] 🔵 (stuck in OS kernel) - see [[Blocking IO]]
- [[CGo]] 🔵 calls to C code with infinite loop
- Both outside Go's control

**Go's mitigation**: Creates new [[OS Thread]] to compensate

## Switching Goroutines: Two Types

### Type 1: Switch On Same OS Thread (Very Common)
- **Frequency**: Thousands of times per second (~every 10μs per thread)
- **What it is**: Pausing one goroutine, running another, all on same [[OS Thread]]
- **Why**:
  1. Keep all goroutines making progress (fairness)
  2. No goroutine starves - all get CPU time
  3. If goroutine blocks/waits, run different one instead
  4. Primary job of Go scheduler
- **Speed**: ~100,000 switches/second per OS thread possible

### Type 2: Move Goroutine To Different OS Thread (Less Common)
- **Frequency**: Much less often (dozens to hundreds/second)
- **What it is**: Physically moving goroutine from one OS thread to another
- **Why**:
  1. **OS Thread blocks** - [[Syscall]] 🔵/[[IO]] 🔵 blocks thread, move other goroutines to free thread
  2. **Work stealing** - load balancing when one thread too busy, idle thread steals work
  3. **Long [[Syscall]]** - move other goroutines off that thread
- **When**: Only when needed, not routine

### Key Distinction
- **Same-thread switching**: Constant, routine, fast
- **Cross-thread moving**: Rare, only when thread blocked or overloaded

## Work Stealing and Load Balancing

The Go scheduler actively balances work across OS threads:

**How it works**:
- Monitors load on each OS thread
- If one thread becomes too busy, moves goroutines to less busy threads
- If a thread blocks (e.g., on [[Syscall]] 🔵), moves its goroutines to active threads

**Benefits**:
- Maximizes [[CPU Core|CPU]] utilization
- Prevents goroutines from getting stuck on blocked threads
- All OS threads stay productive

**Key insight**: Goroutines are mobile - they can move between OS threads. They're not pinned to the thread where they started.

### Scheduling Priority Order (When Thread Needs Work)

When an OS thread finishes running a goroutine and needs new work, it checks in this order:

1. **Check local queue** (fastest - no [[Locks|locks]] 🔵, thread's own)
2. **Check global queue** (designed for multi-thread access)
3. **Steal from another thread** (last resort - requires [[Locks|locking]] 🔵)

**Why global before stealing:**
- Global queue designed for concurrent access
- Stealing requires [[Locks|locking]] 🔵 another thread's local queue (more disruptive)
- Global is "fair game" - goroutines not "owned" by any thread

**Note:** Global check every ~61 iterations is current Go runtime implementation (verified in Go 1.20+). See [[Scheduler Optimizations]] 🔵 for details and version history.

**Example:**
> [!example]- Code Example
> ```text
> Thread A local: [50 goroutines]
> Thread B local: [] (empty)
> Global: [100 goroutines]
> ```

Thread B checks:
1. My local → empty
2. Global → grab batch (no conflict)
3. Only if global empty → steal from Thread A

See [[Queue Population]] for how queues get filled initially.

## Creating New Goroutines

**When you write `go function()`:**

> [!example]- Code Example
> ```go
> go taskA()  // What happens?
> ```

**Scheduler's job:**
1. Allocate 2KB [[Stack]] in [[RAM]]
2. Create goroutine metadata (G structure):
   - [[Program Counter]] = first instruction of taskA
   - Stack pointer
   - Goroutine ID
   - State = runnable
3. Add to current P's local queue
   - If local queue full (256) → overflow half to global queue
4. Continue executing current goroutine (no immediate switch)

**Key:** Goroutine creation is cheap (~2KB allocation), happens constantly in Go programs.

## Handling M Blocking

**When M blocks on [[Syscall]]:**

**Problem:** M stuck in OS kernel, can't run other goroutines

**Scheduler's solution:**
1. Detach P from blocked M
2. Running goroutine stays with blocked M (it made the syscall)
3. P (with its queue of waiting goroutines) handed to different M
4. If no idle M available → create new M
5. Waiting goroutines keep running on new M

**When syscall completes:**
- M tries to reacquire a P
- If none available → goroutine goes to global queue
- M becomes idle (or parks)

This is how [[G-M-P Model]]'s P mobility enables continued execution despite M blocking. See [[Blocking IO]] for details.

## Why This Matters: Practical Concurrency

**The practical impact**:
- With just [[OS Thread|OS threads]]: Limited to ~1,000 concurrent tasks (each thread = 1MB+)
- With goroutines + Go scheduler: Can handle 10,000+ concurrent tasks easily

**Key realization**: Go scheduler + lightweight goroutines enable massive practical concurrency that would be impossible with OS threads alone.

## How the Scheduler Operates

The scheduler runs through compiler-inserted [[Yield Points]] that create opportunities for goroutine switching. The compiler inserts these yield points at every function call and loop back-edge, creating a cooperative system where each [[Goroutine]] effectively checks "should I yield?" at regular intervals. This cooperative approach allows for efficient, low-overhead scheduling in most cases.

Goroutines rarely hang [[OS Thread|OS threads]] due to three prevention mechanisms detailed in [[Goroutine Hang Prevention]]. Thread hanging only occurs with [[Syscall|syscalls]] or [[CGo]] operations, which execute outside Go's control. As a backup safety mechanism, [[Async Preemption]] forces a context switch after 10ms, ensuring fairness even in edge cases.

The scheduler uses a distributed architecture rather than a centralized one. Scheduler code runs independently on each M, with each M picking work from its own P's local queue. Coordination occurs through shared structures like Ps and the global queue, but the decision-making remains local to each M. This distributed design avoids bottlenecks and enables fast local scheduling decisions.

When creating new goroutines with `go func()`, the scheduler allocates a 2KB stack plus metadata and adds the goroutine to the current P's local queue (or the global queue if the local queue is full at 256 capacity). This lightweight operation enables programs to create millions of goroutines efficiently.

The scheduler also manages M blocking scenarios. When an M blocks on a syscall, the P detaches and moves to a different M, bringing its queue of waiting goroutines along. The blocked goroutine remains attached to the blocked M. This mechanism enables continued execution of queued work despite blocking operations, maintaining system responsiveness.

Understanding the Go scheduler connects to several key concepts: why [[Goroutine|goroutines]] are efficient through [[User Thread|user-space]] scheduling, how [[User Thread|user threads]] work in practice, the difference between cooperative and preemptive scheduling (see [[Cooperative vs Preemptive Scheduling]]), how [[Work Stealing]] balances load across [[OS Thread|OS threads]], how [[Queue Population]] distributes goroutines, how [[Sysmon]] monitors and assists the scheduler, and the underlying [[G-M-P Model]] architecture.
