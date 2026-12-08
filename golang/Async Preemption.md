# Async Preemption

**What it is**: Go's backup mechanism to forcibly preempt goroutines that run too long without yielding

**Added**: Go 1.14 (February 2020)

**Why needed**: Safety net for tight loops that bypass cooperative [[Yield Points]]

## The Problem It Solves

**Before Go 1.14**:
[[Go Scheduler]] relied entirely on [[Cooperative Scheduling]] - [[Goroutine|goroutines]] voluntarily yielded at [[Yield Points]].

**Edge case failure**:
> [!example]- Code Example
> ```go
> func tightLoop() {
>     for { sum = sum + 1 }  // No function calls = no yield points
> }
> // Would run forever, starving other goroutines in P's queue
> ```

**Impact**:
- Goroutine could hog [[OS Thread]] indefinitely
- Other goroutines in same P's queue would starve
- Cooperative scheduling failed for misbehaving goroutines
- Required programmer to add manual `runtime.Gosched()` calls

## The Solution: Forced Preemption

**Mechanism**: After 10ms continuous execution → force preemption

**Implementation**: Uses OS signals to interrupt goroutine

**Result**: Combines [[Cooperative Scheduling]] (primary) + [[Preemptive Scheduling]] (backup)

## How It Works

### The Five Steps

**1. [[Sysmon]] Detection**:
- Sysmon is background monitor thread (separate [[OS Thread]], outside G-M-P model)
- Runs every 10-20μs
- Checks: "Has any goroutine run > 10ms continuously?"
- Compares current time with last switch time for each P

**2. Trigger Decision**:
- If goroutine running > 10ms → mark for preemption
- Sysmon sets preempt flag in goroutine's G structure
- Prepares to send signal to M (OS thread) running that goroutine

**3. Signal Sending**:
- Sysmon sends `SIGURG` signal to M (OS thread)
- SIGURG = "urgent data" signal (originally for socket urgent data)
- Go repurposes it for preemption
- OS delivers signal to specific thread

**4. Signal Handling**:
- OS interrupts M's execution (CPU stops current instruction)
- CPU saves state (registers, [[Program Counter]])
- OS jumps to Go's registered signal handler
- Signal handler saves full goroutine state
- Calls [[Go Scheduler]] to reschedule

**5. Rescheduling**:
- Scheduler puts preempted goroutine back in queue (runnable state)
- Scheduler picks next goroutine from queue
- Restores new goroutine's state
- M resumes execution with new goroutine

### Timeline Example

> [!example]- Code Example
> ```text
> Time      What Happens
> ----      ------------
> 0-10ms    M running tightLoop() goroutine
> 10ms      Sysmon detects: "this goroutine ran 10ms!"
> 10.001ms  Sysmon sends SIGURG to M
> 10.002ms  OS delivers signal, interrupts CPU
> 10.003ms  Signal handler saves goroutine state
> 10.004ms  Signal handler calls scheduler
> 10.005ms  Scheduler queues tightLoop (still runnable)
> 10.006ms  Scheduler picks next goroutine
> 10.007ms  M now running next goroutine
> ```

**Total preemption time**: ~5-10μs

## Why 10ms Threshold

**The balance**:
- Too short (1ms): too much signal overhead (2% CPU wasted on signals)
- Too long (100ms): unfair, other goroutines wait too long
- 10ms: < 0.2% overhead, reasonable latency

**Why this number works**:
- **Fairness**: Other goroutines wait < 10ms maximum
- **Efficiency**: Overhead < 0.2% (rare to need preemption)
- **OS alignment**: Matches typical OS scheduler time slices (~10-20ms)
- **Tested**: Extensively benchmarked, works for 99% of use cases

**Not configurable**:
- Hardcoded in Go runtime
- Cannot adjust via environment variable or API
- Deliberately fixed for consistency

## Components

### [[Sysmon]] (System Monitor)
- Background thread monitoring goroutine run times
- Runs on dedicated [[OS Thread]] (outside G-M-P model)
- Not scheduled like normal goroutines
- Checks every 10-20μs for long-running goroutines
- Also handles other runtime tasks (timers, network polling, etc.)

### SIGURG Signal
- OS signal: "Urgent data available"
- Originally for socket urgent data (out-of-band data)
- Go repurposes for preemption (signal rarely used otherwise)
- Delivered by [[OS Scheduler|OS]] to specific [[OS Thread|thread]] (M)
- Interrupts [[CPU Core|CPU]] execution

### Signal Handler
- Go code registered with OS for SIGURG
- Executed when OS delivers signal
- Saves [[Goroutine]] state ([[CPU Registers|registers]], [[Stack]], [[Program Counter]])
- Calls [[Go Scheduler]] to reschedule
- Handles transition from interrupted goroutine to next

### The 10ms Threshold
- Balance between fairness and efficiency
- Prevents starvation while minimizing overhead
- Not arbitrary - extensively benchmarked
- Matches OS scheduler expectations

## Go's Hybrid Scheduling

**Primary mechanism: [[Cooperative Scheduling]]**
- Fast, efficient, clean stopping points
- [[Yield Points]] at function calls, loop back-edges
- Handles 99% of cases

**Backup mechanism: Async Preemption**
- Guarantees fairness even with tight loops
- Forces yield after 10ms
- Handles 1% edge cases

**Result**: Best of both worlds
- Performance of cooperative (fast, efficient)
- Safety of preemptive (guaranteed fairness)

## Impact on Different Code

### Normal Code (Cooperative Works)
> [!example]- Code Example
> ```go
> func normal() {
>     for i := 0; i < 1000000; i++ {
>         doWork()  // Function call = yield point
>     }
> }
> // Yields naturally, async preemption never needed
> ```

### Tight Loop (Async Preemption Needed)
> [!example]- Code Example
> ```go
> func tight() {
>     for { sum = sum + 1 }  // No function calls
> }
> // Cooperative fails, async preemption kicks in after 10ms
> ```

### Blocking Operations (Different Mechanism)
> [!example]- Code Example
> ```go
> func blocking() {
>     time.Sleep(1 * time.Second)  // Goroutine blocks, yields immediately
> }
> // Not async preemption - blocking operation yields voluntarily
> // See [[Blocking IO]], [[Syscall]] 🔵 for how blocking works with [[G-M-P Model]]
> ```

## Not "Hangs" But "Runs Too Long"

**Important distinction**:
- Goroutine is actively executing (not blocked)
- Just not yielding voluntarily
- CPU is doing work (not stuck/hung)
- Other goroutines in queue are starved (not getting CPU time)

**Terminology**:
- "Runs too long" (correct) - exceeds 10ms without yielding
- "Hangs" (incorrect) - implies stopped/blocked

## Before vs After Go 1.14

**Before Go 1.14**:
> [!example]- Code Example
> ```go
> func tightLoop() {
>     for { sum = sum + 1 }
> }
> // Starves other goroutines forever
> // Workaround: add runtime.Gosched() manually
> ```

**After Go 1.14**:
> [!example]- Code Example
> ```go
> func tightLoop() {
>     for { sum = sum + 1 }
> }
> // Preempted after 10ms automatically
> // No manual intervention needed
> ```

**Impact**: More reliable scheduling, fewer edge cases, better fairness guarantees

## Why Go's Hybrid Approach Works

Go doesn't choose [[Cooperative Scheduling]] OR [[Preemptive Scheduling]] - it uses both strategically. The primary mechanism is cooperative scheduling through [[Yield Points]], which handles 99% of cases efficiently. For the remaining 1% (tight loops without function calls), async preemption provides a safety net after 10ms.

Before Go 1.14, tight loops with no function calls had no yield points, allowing goroutines to run forever and starve others in the P's queue. This required manual `runtime.Gosched()` workarounds. The introduction of async preemption solved this reliability issue.

The 10ms threshold is carefully balanced for fairness versus efficiency. It's fast enough to guarantee fairness with less than 10ms latency for waiting goroutines, yet slow enough to maintain low overhead (less than 0.2% CPU spent on signals). This threshold aligns with typical OS scheduler time slices (10-20ms) and has been extensively benchmarked and tested across use cases.

[[Sysmon]] continuously monitors Ms, checking every 10-20μs for goroutines that have run longer than 10ms. When detected, it sends a SIGURG signal to the M (OS thread) running that goroutine. The OS delivers the signal, interrupts execution, and invokes Go's signal handler, which saves the goroutine state and calls the [[Go Scheduler]] to reschedule. This entire process takes approximately 5-10μs.

It's important to note that preemption addresses goroutines that "run too long" rather than "hang." The goroutine is actively executing and consuming CPU cycles - not blocked or stuck. The issue is that it's not yielding voluntarily, causing other goroutines in the queue to be starved of CPU time.

Together with [[Sysmon]], [[Yield Points]], and [[Go Scheduler]], async preemption creates Go's reliable hybrid scheduling system for [[Goroutine|goroutines]] running on [[OS Thread|OS threads]], combining the performance benefits of cooperative scheduling with the fairness guarantees of preemptive scheduling.

