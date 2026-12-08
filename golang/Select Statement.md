# Select Statement

**What it is:** Channel multiplexing primitive that blocks until one of multiple channel operations can proceed, then executes that case

## Core Concepts

The `select` statement in Go allows a [[Goroutine|goroutine]] to wait on multiple [[Channels|channel]] operations simultaneously. It looks like a `switch` statement but exclusively handles channel communication - sends and receives. When one or more operations become ready, `select` chooses one randomly and executes it.

### Basic Syntax

The `select` statement only works with channel operations, not general values or conditions like `switch`. Each case must be either a channel send or receive operation.

> [!example]- Basic Select Syntax
> ```go
> select {
> case v := <-ch1:
>     fmt.Println("Received from ch1:", v)
> case ch2 <- value:
>     fmt.Println("Sent to ch2")
> case x, ok := <-ch3:
>     if !ok {
>         fmt.Println("ch3 is closed")
>     }
> default:
>     fmt.Println("No channel ready")
> }
> ```

### Execution Order (Official Spec)

The Go specification defines precise execution semantics for `select`:

1. **Evaluate all operands:** Upon entering the `select`, channel operands and send values are evaluated exactly once in source order. Side effects occur regardless of which case is chosen.
2. **Choose ready case:** If one or more communications can proceed, choose one via uniform pseudo-random selection. If none ready and `default` exists, choose `default`. Otherwise, block.
3. **Execute operation:** Execute the selected channel communication (unless `default` was chosen).
4. **Assign results:** For receive operations with assignment, evaluate left-hand side and assign received values.
5. **Execute case body:** Run the statement list for the selected case.

### Case Selection - Random Choice

When multiple cases are ready simultaneously, `select` chooses one using **uniform pseudo-random selection**. This is non-deterministic - you cannot predict which case will be chosen. All ready cases have equal probability.

> [!example]- Random Selection Example
> ```go
> ch1 := make(chan int, 1)
> ch2 := make(chan int, 1)
> ch1 <- 1
> ch2 <- 2
> 
> select {
> case v := <-ch1:
>     fmt.Println("Got ch1:", v)  // Might execute
> case v := <-ch2:
>     fmt.Println("Got ch2:", v)  // Might execute
> }
> // Either case could be chosen - non-deterministic
> ```

### Blocking Behavior

Without a `default` case, `select` blocks until at least one channel operation can proceed. The [[Goroutine|goroutine]] enters a waiting state, allowing the [[Go Scheduler|scheduler]] to run other goroutines until a channel becomes ready.

With a `default` case, `select` never blocks. If no channel case is ready, the `default` case executes immediately, making the entire `select` non-blocking.

> [!example]- Blocking vs Non-blocking Select
> ```go
> // Blocking - waits until ch has data
> select {
> case v := <-ch:
>     process(v)
> }
> 
> // Non-blocking - default executes if ch not ready
> select {
> case v := <-ch:
>     process(v)
> default:
>     fmt.Println("Channel not ready")
> }
> ```

**Note:** Only one `default` case is allowed. Multiple `default` cases cause a compile error.

### Empty Select - Block Forever

An empty `select` statement with no cases blocks forever. This is used idiomatically to keep `main()` alive when other [[Goroutine|goroutines]] do the real work.

> [!example]- Empty Select
> ```go
> func main() {
>     go worker()
>     go worker()
>     
>     select {}  // Block forever, keeps program alive
> }
> ```

This is equivalent to blocking on a nil channel receive, but more explicit in intent.

## Channel State Behaviors (Critical Details)

Understanding how `select` behaves with different channel states is critical for correctness.

### Nil Channels in Select

A nil channel is an uninitialized channel variable (`var ch chan int`). **Outside select,** send/receive on nil channel blocks forever (no panic). **Inside select,** cases with nil channels are **ignored/skipped** - they can never be chosen.

This enables a powerful pattern: dynamically enable or disable select cases by setting channels to `nil`.

> [!example]- Nil Channel Pattern - Dynamic Case Control
> ```go
> func merge(ch1, ch2 chan int) {
>     for ch1 != nil || ch2 != nil {
>         select {
>         case v, ok := <-ch1:
>             if !ok {
>                 ch1 = nil  // Disable this case
>                 continue
>             }
>             process(v)
>         case v, ok := <-ch2:
>             if !ok {
>                 ch2 = nil  // Disable this case
>                 continue
>             }
>             process(v)
>         }
>     }
> }
> ```

When a channel closes, setting it to `nil` prevents the select case from being repeatedly chosen (closed channels are always ready for receive). The nil case is ignored, allowing other cases to proceed.

**Nil channel with default:** If all channel cases are nil and a `default` exists, the `default` executes immediately since no channel case can proceed.

### Closed Channels in Select

Closed [[Channels|channels]] have asymmetric behavior in `select`:

**Receive from closed channel:** Always ready. Returns zero value for channel's element type, plus `ok=false` on the second return value if using two-value receive. Can be selected by `select` and executes normally.

**Send to closed channel:** Per the Go specification, a send to closed channel "proceeds by causing a run-time panic." This means `select` **considers the send case ready** and may choose it randomly - but when the send executes, it **panics immediately**.

> [!example]- Send to Closed Channel Panic
> ```go
> ch := make(chan int, 1)
> close(ch)
> 
> select {
> case v := <-ch:
>     // This case is ready - receive works fine
>     fmt.Println("Received:", v)  // Prints zero value
> case ch <- 42:
>     // This case is also "ready" according to spec
>     // If chosen, PANICS when send executes
>     fmt.Println("Sent")
> }
> ```

This is a critical gotcha. If you have a send case for a channel that might be closed, both the send and receive cases become "ready" simultaneously. Random selection may pick the send case, causing a panic.

**Prevention:** Ensure sending [[Goroutine|goroutines]] know when channels close, or use [[directional-channels|directional channels]] to restrict send operations to appropriate owners.

### Ready Channels

A channel operation is "ready" when it can proceed immediately without blocking:

- **Unbuffered channel receive:** Ready when sender waiting
- **Unbuffered channel send:** Ready when receiver waiting  
- **Buffered channel receive:** Ready when buffer has data (or channel closed)
- **Buffered channel send:** Ready when buffer has space (or channel closed - causes panic)

## Common Patterns

### Non-blocking Send/Receive

Use `default` to attempt an operation without blocking.

> [!example]- Non-blocking Operations
> ```go
> // Non-blocking send
> select {
> case ch <- value:
>     fmt.Println("Sent successfully")
> default:
>     fmt.Println("Channel full, send would block")
> }
> 
> // Non-blocking receive
> select {
> case v := <-ch:
>     fmt.Println("Received:", v)
> default:
>     fmt.Println("No data available")
> }
> ```

### Timeout Pattern with time.After

The [[Timeout Pattern]] uses `time.After` to limit wait time on channel operations. However, there's a **critical memory leak gotcha** when used in loops.

> [!example]- WRONG: time.After Memory Leak in Loop
> ```go
> // ❌ BAD - creates new timer every iteration, leaks memory
> for {
>     select {
>     case msg := <-ch:
>         process(msg)
>     case <-time.After(1 * time.Second):  // NEW timer each loop!
>         fmt.Println("timeout")
>     }
> }
> ```

**The problem:** `time.After(duration)` creates a new timer that allocates a channel and starts a [[Goroutine|goroutine]]. When used inside a loop's `select`, every iteration creates a new timer. If the other case (receiving from `ch`) executes, the timeout timer is not garbage collected immediately - it continues until its duration expires. In a fast loop, this creates thousands of abandoned timers, leaking memory.

> [!example]- CORRECT: Reuse Timer
> ```go
> // ✅ GOOD - reuse timer
> timer := time.NewTimer(1 * time.Second)
> defer timer.Stop()
> 
> for {
>     select {
>     case msg := <-ch:
>         process(msg)
>         timer.Reset(1 * time.Second)  // Reuse existing timer
>     case <-timer.C:
>         fmt.Println("timeout")
>         timer.Reset(1 * time.Second)
>     }
> }
> ```

Use `time.NewTimer` once, then reuse with `Reset()`. This pattern is safe and memory-efficient. For one-shot timeout (not in loop), `time.After` is fine.

### Done Cancellation Pattern

The [[Done Cancellation Pattern]] uses `select` to check for cancellation signals while performing work.

> [!example]- Done Pattern with Select
> ```go
> func worker(done chan struct{}) {
>     for {
>         select {
>         case <-done:
>             cleanup()
>             return  // Graceful exit
>         default:
>             doWork()
>         }
>     }
> }
> 
> // Coordinator
> done := make(chan struct{})
> go worker(done)
> close(done)  // Signal cancellation
> ```

### Keeping Program Alive

Empty `select` blocks forever, commonly used in `main()` to keep program running while other [[Goroutine|goroutines]] work.

> [!example]- Block Forever Pattern
> ```go
> func main() {
>     go server1()
>     go server2()
>     
>     select {}  // Keep main alive
> }
> ```

## Critical Gotchas

### Gotcha 1: time.After Memory Leak

**Already covered above.** Using `time.After` inside a `select` within a loop creates new timers every iteration, leaking memory. Use `time.NewTimer` and `Reset()` instead.

### Gotcha 2: Send to Closed Channel Races

When a channel might be closed and you have both send and receive cases on it, the send case can be randomly selected even if the channel is closed, causing a panic.

> [!example]- Closed Channel Race
> ```go
> ch := make(chan int, 1)
> close(ch)
> 
> // Both cases are "ready" - random selection
> select {
> case v := <-ch:
>     fmt.Println("Receive OK:", v)  // Works fine
> case ch <- 99:
>     fmt.Println("Send OK")  // PANICS if chosen
> }
> ```

**Prevention:** Use [[directional-channels|directional channels]] (`chan<-` for send-only, `<-chan` for receive-only) to enforce channel ownership. Only the owning goroutine should close channels.

### Gotcha 3: Multiple Default Cases

Only one `default` case is allowed in a `select` statement. Multiple defaults cause a compile error.

> [!example]- Multiple Default Compile Error
> ```go
> select {
> case v := <-ch:
>     process(v)
> default:
>     fmt.Println("First default")
> default:  // ❌ Compile error: multiple defaults
>     fmt.Println("Second default")
> }
> ```

### Gotcha 4: Nil Channel with Default

If all channel cases are nil and a `default` exists, the `default` executes immediately. This might be surprising if you expect the select to wait.

> [!example]- Nil Channels with Default
> ```go
> var ch1, ch2 chan int  // Both nil
> 
> select {
> case <-ch1:
>     fmt.Println("ch1")  // Never chosen (nil)
> case <-ch2:
>     fmt.Println("ch2")  // Never chosen (nil)
> default:
>     fmt.Println("default")  // Always executes
> }
> ```

## Understanding Select's Role

The `select` statement is Go's fundamental concurrency multiplexer. It enables a single [[Goroutine|goroutine]] to coordinate multiple channel operations without spawning additional goroutines or using explicit locking. Combined with [[Channels|channels]], it implements patterns like timeouts, cancellation, and non-blocking I/O that would require complex polling or callback mechanisms in other languages.

The random selection when multiple cases are ready prevents starvation - no case is permanently favored. This fairness ensures long-running programs don't inadvertently prioritize certain channels.

Understanding nil channel behavior unlocks dynamic case management. By setting channels to nil, you can enable/disable select cases at runtime without restructuring code, elegantly handling scenarios like merging multiple input channels or coordinating shutdown sequences.

The interaction with closed channels requires care. While receives from closed channels work predictably (zero value + false flag), sends panic. This asymmetry reflects Go's principle that closing a channel is a sender's responsibility - receivers detect closure through the `ok` flag, but senders must coordinate to avoid send-after-close panics.
