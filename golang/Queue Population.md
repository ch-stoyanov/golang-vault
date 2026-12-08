# Queue Population

**What it is**: How goroutine queues get filled and distributed across [[OS Thread|threads]]

## What Queues Contain

**NOT** instructions or code. Queues contain **pointers to goroutine metadata**:
- [[Stack]] pointer
- [[Program Counter]]
- State (runnable/running/blocked)
- Goroutine ID

All code exists in memory from program start. Queue just tracks which goroutines need CPU time.

## How Goroutine Metadata Is Created

When `go taskA()` runs:
1. [[Go Runtime]] allocates 2KB [[Stack]] in RAM
2. Creates metadata struct with PC = first instruction of taskA
3. Adds pointer to this metadata to a queue

The goroutine itself = stack + metadata. Queue stores pointer to metadata.

## Queue Assignment Rules

**Key rule**: Creating thread adds goroutine to **its own** local queue

Example:
> [!example]- Code Example
> ```go
> func main() {
>     go taskA()  // Thread A creates → goes to Thread A's local queue
>     go taskB()  // Thread A creates → goes to Thread A's local queue
> }
> ```

Both goroutines created by code running on Thread A → both added to Thread A's queue.

## Your Confusion → Clarity

**Initial thought**: "Thread B would have its own goroutines from the start"

**Reality**: No. Initially **only Thread A has work**. All goroutines created by `go` statements in main() go to Thread A's queue (Thread A is executing main).

**Key insight you discovered**: Thread B's queue populates when:
1. Thread B steals work from Thread A ([[Work Stealing]])
2. **Thread B runs goroutines that create MORE goroutines** → those new ones go to Thread B's queue

## Initial Distribution Problem

**Scenario:**
> [!example]- Code Example
> ```text
> Thread A queue: [50 goroutines]
> Thread B queue: [] (empty)
> ```

Thread A created all goroutines via main() → Thread A gets them all.

**How Thread B gets work:**
1. **Work stealing**: Thread B steals half from Thread A
2. **Natural distribution**: When Thread B runs stolen goroutine that does `go newTask()` → newTask goes to Thread B's queue

## Natural Distribution Example

> [!example]- Code Example
> ```go
> func taskA() {
>     go subTaskA1()  // Created by Thread B → Thread B's queue
>     go subTaskA2()  // Created by Thread B → Thread B's queue
> }
> ```

If Thread B steals taskA from Thread A:
- Thread B runs taskA
- taskA creates subTaskA1 and subTaskA2
- **Both go to Thread B's queue** (Thread B is executing)
- Thread B's queue now populated naturally

## Why Threads Don't Load Same Goroutine

**Your question**: "Can Thread A and Thread B load same goroutine simultaneously?"

**Answer**: No, prevented by:
1. **Different queues**: Thread A and Thread B have separate local queues
2. **Atomic operations**: Dequeueing uses atomic CPU instructions
3. **[[Locks]] 🔵**: Global queue and work stealing use locks

When Thread A takes goroutine from its queue → immediately removed, Thread B can't see it.

Queue population mechanics are managed by [[Go Scheduler]], which uses [[Go Runtime]] to create [[Goroutine]] metadata. [[Work Stealing]] distributes goroutines across [[OS Thread|threads]], and the [[G-M-P Model]] explains P's local queue ownership. [[Stack]] and [[Program Counter]] are stored in the metadata that queues point to.
