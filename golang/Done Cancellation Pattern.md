# Done Cancellation Pattern

**What it is:** Channel pattern that signals multiple [[Goroutine|goroutines]] to stop gracefully using a closed channel

**Purpose:** Coordinate shutdown of long-running or infinite loop goroutines. Allows graceful cleanup (close connections, finish current work, etc.)

## Basic Pattern

> [!example]- Done/Cancellation Pattern
> ```go
> done := make(chan struct{})  // Signal-only channel (0 bytes)
> 
> // Workers receive read-only channel (can't accidentally close)
> func worker(done <-chan struct{}) {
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
> // Coordinator keeps bidirectional reference and closes
> go worker(done)
> close(done)  // Broadcasts to all waiting goroutines
> ```

**Key insight:** Closing channel unblocks **ALL** goroutines waiting on it simultaneously (broadcast). A single `close(done)` call can stop multiple workers at once.

**Convention:** Use `chan struct{}` for signal-only channels because empty structs occupy zero bytes of memory. This signals intent: the channel carries no data, just a signal.

**Safety tip:** Pass `<-chan struct{}` (receive-only) to workers so they can't accidentally close the done channel. Only the coordinator should close it.

## Example: Multiple Workers

> [!example]- Multiple Workers with Done Signal
> ```go
> func main() {
>     done := make(chan struct{})
>     
>     go worker(1, done)  // Implicitly converts to <-chan struct{}
>     go worker(2, done)
>     go worker(3, done)
>     
>     time.Sleep(2 * time.Second)  // Let them work
>     close(done)                   // Stop all at once
>     time.Sleep(100 * time.Millisecond)  // Give time to cleanup
> }
> 
> func worker(id int, done <-chan struct{}) {
>     for {
>         select {
>         case <-done:
>             fmt.Printf("Worker %d stopping\n", id)
>             return
>         default:
>             fmt.Printf("Worker %d working\n", id)
>             time.Sleep(500 * time.Millisecond)
>         }
>     }
> }
> ```

## When to Use

**Good fit:**
- Long-running or infinite loop goroutines
- Multiple workers that need coordinated shutdown
- Cleanup on exit is important

**Not needed:**
- Fire-and-forget tasks
- Goroutines with natural termination points

## Gotchas

### Gotcha 1: Closing Already-Closed Channel

Closing a channel twice causes a panic. Only one goroutine should be responsible for closing `done`.

> [!example]- Double Close Panic
> ```go
> done := make(chan struct{})
> close(done)  // OK
> close(done)  // PANIC!
> ```

### Gotcha 2: Sending to Closed Channel

Sending to a closed channel also panics. The done pattern should only use `close(done)`, never send values.

> [!example]- Send to Closed Panic
> ```go
> done := make(chan struct{})
> close(done)
> done <- struct{}{}  // PANIC!
> ```

## Alternative: Boolean Flag with [[Mutex]]

A boolean flag protected by a mutex can achieve similar coordination but requires locking on every check:

> [!example]- Boolean Flag Approach
> ```go
> stop := false
> var mutex sync.Mutex
> 
> go func() {
>     for {
>         mutex.Lock()
>         shouldStop := stop
>         mutex.Unlock()
>         
>         if shouldStop {
>             return
>         }
>         doWork()
>     }
> }()
> 
> // Signal stop
> mutex.Lock()
> stop = true
> mutex.Unlock()
> ```

**Why done channel is more idiomatic:** 

> **Go Proverb:** "Don't communicate by sharing memory, share memory by communicating."

The boolean approach shares memory (the `stop` variable), while the done channel communicates through a channel. Channels are higher-level and less error-prone than manual lock coordination.
