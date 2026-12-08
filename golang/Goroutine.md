# Goroutine

**What it is**: Go's implementation of [[User Thread]]

## Properties
- Lightweight: ~2KB initial [[Stack]] (grows dynamically as needed)
- Managed by [[Go Scheduler]], not [[OS Scheduler]]
- Must run on [[OS Thread]]
- **Mobile**: Can move between OS threads as needed

**Note:** 2KB is initial allocation. See [[Stack Growth]] for dynamic growing mechanism.

## Typical Setup
> [!example]- Code Example
> ```text
> Program creates 10,000 goroutines
> Go runtime starts with:
>   - 1 M (m0, main thread)
>   - 1 sysmon M (system monitor)
>   - Optionally 1 CGo extra M (if using CGo or on Windows)
> Creates more Ms as needed (blocking, work overflow)
> Eventually ~10 Ms when program is busy with I/O or blocking
> Go scheduler maps goroutines onto these Ms
> ```

Result: 10,000 goroutines eventually share ~10 OS threads share 8 [[CPU Core|cores]]

**Key:** Ms created lazily, not at startup (except m0, sysmon, and conditional CGo extra). Pure CPU-bound code with 100 goroutines might stay on 1 M. See [[G-M-P Model]] for M creation triggers.

## How To Create
> [!example]- Code Example
> ```go
> go doSomething()  // Creates new goroutine
> ```

**What happens when you write `go func()`:**

1. **Allocate stack** - ~2KB allocated in [[Heap]] 🔵 (separate from other goroutines)
2. **Create G structure** - metadata containing:
   - [[Program Counter]] (set to function's first instruction)
   - Stack pointer (points to allocated stack)
   - Goroutine ID
   - State (runnable)
3. **Add to queue** - placed in current P's local queue (or global if full at 256)
4. **Continue execution** - current goroutine keeps running (no immediate switch)

**Key insight:** Creation is synchronous (happens immediately), execution is asynchronous (runs later when [[Go Scheduler]] picks it from queue).

Cheap to create - just two [[Heap]] 🔵 allocations plus queue insertion (no syscall, no OS involvement).

## Switching Between Goroutines
See [[Go Scheduler]] and [[Yield Points]].

Brief: Compiler inserts checks, goroutine yields voluntarily.

## Why They're Efficient
- **Small**: 2KB initial vs 1MB [[OS Thread]]
- **User-space switching**: No [[OS Scheduler]] involvement
- **Cooperative**: Switch at [[Yield Points]], not timer interrupts
- **Can have thousands**: Limited by memory, not OS thread limits
- **Dynamic growth**: Stack grows only when needed

## Goroutine Mobility

Goroutines are **not tied to a single OS thread**. Key facts:

- Go scheduler moves goroutines between OS threads as needed
- All OS threads belong to the Go process
- Enables work stealing and load balancing

### Why Mobility Matters

**Prevents blocking**: If an OS thread blocks (e.g., [[Syscall]] 🔵), goroutines can move to another thread instead of getting stuck waiting.

### How It Works

1. Thread becomes too busy → Go moves some goroutines to less busy thread
2. Thread blocks on [[Syscall]] 🔵 → Go moves waiting goroutines elsewhere
3. Maximizes efficiency across all available threads

See [[Go Scheduler]] for work stealing details and how [[Yield Points]] enable switching. [[Async Preemption]] provides a backup mechanism, while [[Sysmon]] monitors the system. [[Deadlock]] and [[Race Conditions]] are concurrency problems that can affect goroutines using [[Mutex]]. The [[User Thread]] concept explains the general pattern that goroutines implement. [[Goroutine Hang Prevention]] describes three mechanisms preventing hangs, and [[OS Thread|OS threads]] provide the foundation goroutines run on.

## Understanding Goroutine Mechanics

Go runs 10,000 goroutines on 8 cores by implementing them as [[User Thread|user threads]] with a 2KB initial stack each. The system starts with m0 (main), sysmon, and an optional CGo extra M (created on Windows or when using [[CGo]] - see Go issue #6751). Eventually, busy goroutines get multiplexed onto approximately 10 [[OS Thread|OS threads]], which the OS scheduler then schedules onto the 8 [[CPU Core|cores]]. M creation follows a lazy strategy, triggered by blocking operations or work overflow rather than by goroutine count.

Goroutines rarely hang OS threads due to three prevention mechanisms: [[Yield Points]], function call hooks, and [[Async Preemption]]. These mechanisms are detailed in [[Go Scheduler]] and [[Goroutine Hang Prevention]].

Goroutine creation is both cheap and synchronous. When you write `go function()`, the system allocates a stack (approximately 2KB) and a G structure in the [[Heap]] 🔵, then adds the goroutine to the current P's local queue (or to the global queue if the local queue is full). The current goroutine continues executing immediately without switching - the new goroutine runs later when the scheduler picks it. This process involves no syscalls and no OS involvement, just [[Heap]] 🔵 allocations.
