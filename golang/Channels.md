# Channels

**What it is:** Pipe/queue for transferring data between goroutines

## Internal Structure (Hidden)

A channel variable is a pointer to a runtime structure (called `hchan`) containing a circular buffer for data, sender and receiver wait queues, synchronization locks, a closed flag, and element type information. This structure is never exposed to users. See [[Channel Blocking]] for how these wait queues manage blocked goroutines.

**Why hidden:** Concurrency safety is critical - manual access to internal locks, wait queues, or the closed flag would break Go's channel synchronization guarantees and allow race conditions. The abstraction ensures that all channel operations (`ch <- v` for send, `<-ch` for receive, `close(ch)`, and `range`) maintain correct concurrent semantics. This pattern appears across Go's built-in types - [[Slices]], [[maps]], and strings all hide internal complexity behind clean, safe syntax.

Users interact with channels exclusively through channel operations, never directly accessing the underlying circular buffer or concurrency primitives.

## Core Concepts

### Unbuffered Channels (buffer size 0)
- Synchronous, direct handoff
- Both sender and receiver must meet (rendezvous)
- Sender blocks until receiver ready, receiver blocks until sender ready
- See [[Channel Blocking]] for how blocking and waking works internally

### Buffered Channels (buffer size N)
- Asynchronous up to capacity
- Channel with capacity N accepts N sends without blocking
- **(N+1)th send blocks** - only blocks when trying to exceed capacity
- Example: `make(chan int, 3)` accepts 3 sends, 4th send blocks

### Other Properties
- **FIFO ordering** - first sent, first received
- **Closing channels** - `close(ch)` signals "no more values", returns zero value when empty
- **Range over channels** - `for v := range ch` loops until channel closed
- **[[Select Statement]]** - wait on multiple channel operations, picks first ready (or random if multiple ready)

### Nil Channels

A nil channel is an uninitialized channel variable. Declaring `var ch chan int` creates a nil channel (not the same as `make(chan int)`).

**Behavior:**
- **Send to nil channel** - blocks forever (no panic)
- **Receive from nil channel** - blocks forever (no panic)
- **Close nil channel** - panic immediately

**Use case:** Dynamically disable [[Select Statement]] cases. Setting a channel to `nil` makes that case permanently ignored by select.

**Example pattern:**

> [!example]- Merge Pattern with Nil Channels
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

When a channel closes, setting it to `nil` prevents the select case from repeatedly receiving zero values. The nil case blocks forever, effectively removing it from consideration while other cases remain active.

## Deadlock

**All alive goroutines blocked = deadlock**

- Unbuffered: sender blocks until receiver ready, receiver blocks until sender ready
- Buffered: sender blocks when buffer full
- **Leftover data in buffer ≠ deadlock** (only blocked goroutines = deadlock)

## Closing Rules

- **Sender should close** (convention to prevent send-to-closed panic)
- Send to closed channel = panic
- Receive from closed channel = zero value, `ok` flag to detect
- Close closed channel = panic

**Detecting close:**

> [!example]- Detecting Closed Channel
> ```go
> value, ok := <-ch
> // ok = true: value was sent (channel open)
> // ok = false: channel closed (value is zero value)
> ```

## Goroutine Leaks

**Common mistake:** Forgetting to send or receive causes goroutines to block forever, leaking memory.

> [!warning]- Leak Example
> ```go
> func leak() {
>     ch := make(chan int)
>     
>     go func() {
>         val := <-ch  // Blocks forever - no sender ❌
>         process(val)
>     }()
>     
>     // Function returns, goroutine leaks!
> }
> ```

**Prevention:** Ensure every channel operation has a matching send/receive, or use [[context]] with [[Done Cancellation Pattern]] to provide exit conditions.

## Channel Patterns (Common Idioms)

### Timeout Pattern
Limit wait time with `time.After`:

> [!example]- Timeout Pattern
> ```go
> select {
> case v := <-ch:
>     process(v)
> case <-time.After(2 * time.Second):
>     handleTimeout()
> }
> ```

### Done/Cancellation Pattern
Broadcast stop signal:

> [!example]- Done/Cancellation Pattern
> ```go
> done := make(chan struct{})  // Signal-only channel (0 bytes)
> 
> // Workers check done in loop
> func worker(done chan struct{}) {
>     for {
>         select {
>         case <-done:
>             return  // Graceful exit
>         default:
>             doWork()
>         }
>     }
> }
> 
> // Signal all workers
> close(done)  // Broadcasts to all waiting goroutines
> ```

**See [[Channel Patterns]] for detailed exploration of these and other patterns (worker pools, pipelines, fan-out/fan-in, rate limiting, semaphores).**

## Understanding Channel Behavior

Channels function as pipes or queues rather than variables. Unlike variables that overwrite values, channels accumulate data in FIFO (first-in, first-out) order. The first value sent is the first value received.

Unbuffered channels have a buffer size of 0, requiring direct handoff where both sender and receiver must meet. Buffered channels with capacity N can accept N sends without blocking, only blocking on the (N+1)th send when the buffer is full. For example, `make(chan int, 3)` accepts 3 sends before the 4th send blocks.

When multiple receivers or senders wait on the same channel, the selection is non-deterministic. Go randomly picks which goroutine gets the value, with no ordering guarantees between different goroutines. See [[Channel Blocking]] for details on how multiple waiters interact with channel wait queues and the contrast between single-value wakeup versus broadcast on close.

The `time.After` function returns a channel for implementing timeout patterns. Combined with [[Select Statement]], it allows choosing whichever operation completes first - either receiving the desired value or hitting the timeout.

By convention, done/cancellation channels use `chan struct{}` because empty structs occupy zero bytes of memory. These signal-only channels never carry data; they're simply closed to broadcast signals. When a done channel closes, all [[Goroutine|goroutines]] blocked on `<-done` unblock simultaneously, enabling coordinated shutdown of multiple workers with a single `close(done)` call.

It's important to note that leftover data in a buffer doesn't constitute a [[Deadlock]]. Deadlock only occurs when alive goroutines are blocked and unable to progress. If goroutines finished normally and left data in the buffer, that's perfectly acceptable behavior.

When deciding between channels and mutexes for coordinating [[Goroutine|goroutines]], see [[Channels vs Mutex]] for a framework comparing ownership transfer (channels) versus shared memory protection (mutexes).

