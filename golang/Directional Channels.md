# Directional Channels

**What it is:** Type restrictions on [[Channels]] that enforce compile-time safety for send-only and receive-only operations

## Three Channel Types

Go provides three channel type variants that control what operations are allowed:
- `chan T` - bidirectional (can send and receive)
- `chan<- T` - send-only (can only send)
- `<-chan T` - receive-only (can only receive)

**Arrow mnemonic:** The arrow shows data flow direction. `chan<- T` has the arrow pointing into the channel (send), while `<-chan T` has the arrow pointing out of the channel (receive).

## How It Works

Directional channels are purely a compile-time type system feature with zero runtime overhead. The same channel exists in memory regardless of type. When you create a bidirectional channel with `make(chan T)`, you can pass it to functions that expect directional types. Go implicitly converts the type during assignment or function calls, and the compiler enforces the restriction—attempting to violate it produces a compile error before the program even runs.

> [!example]- Basic Conversion Example
> ```go
> tasks := make(chan Task)  // Bidirectional
> 
> tasks <- Task{}  // ✅ OK - bidirectional here
> 
> go worker(tasks)
> 
> func worker(tasks <-chan Task) {
>     task := <-tasks     // ✅ OK - can receive
>     tasks <- Task{}     // ❌ COMPILE ERROR - receive-only
> }
> ```

**Key insight:** You always create bidirectional channels with `make()`, then restrict via type signatures. The restriction is enforced by the compiler and disappears after compilation. There is no way to convert a directional channel back to bidirectional within a given scope—the conversion is one-way.

## Why Use Them

Directional channels provide three main benefits beyond preventing accidental mistakes:

**Compile-time safety:** The compiler catches incorrect sends or receives before the code runs, turning potential runtime bugs into compilation errors that must be fixed.

**Self-documenting code:** Function signatures immediately communicate data flow direction. Readers know whether a function produces data, consumes data, or both, without examining the implementation.

**API clarity:** When designing concurrent systems, directional channels make [[Goroutine]] responsibilities explicit. A worker receiving `<-chan Task` can only consume tasks, never produce them.

> [!example]- Clear Function Signature
> ```go
> func worker(tasks <-chan Task, results chan<- Result) {
>     // Signature immediately tells you:
>     // - Function consumes tasks
>     // - Function produces results
> }
> ```

## Where to Use

**Function parameters** represent the most common use case. The [[Worker Pool Pattern]] demonstrates this pattern where workers receive tasks via `<-chan Task` and send results via `chan<- Result` for type safety:

> [!example]- Function Parameters
> ```go
> func producer(out chan<- int) {
>     for i := 0; i < 10; i++ {
>         out <- i
>     }
>     close(out)
> }
> 
> func consumer(in <-chan int) {
>     for val := range in {
>         process(val)
>     }
> }
> ```

**Function return values** prevent callers from sending to [[Channels]] they don't own. This pattern ensures the producer maintains exclusive control over when to close the channel, avoiding send-to-closed panics:

> [!example]- Return Value Restriction
> ```go
> func subscribe() <-chan Event {
>     ch := make(chan Event)
>     go func() {
>         for i := 0; i < 10; i++ {
>             ch <- Event{ID: i}
>         }
>         close(ch)
>     }()
>     return ch  // Caller can only receive, not send
> }
> 
> // Usage:
> stream := subscribe()
> event := <-stream       // ✅ OK
> stream <- Event{ID: 99} // ❌ COMPILE ERROR
> ```

**Struct fields** document how the struct interacts with [[Channels]], making ownership and data flow clear:

> [!example]- Struct Fields
> ```go
> type Worker struct {
>     tasks   <-chan Task   // This worker receives tasks
>     results chan<- Result // This worker sends results
> }
> ```

**Interface definitions** create explicit contracts about channel usage, ensuring implementations respect data flow constraints:

> [!example]- Interface Contracts
> ```go
> type TaskProcessor interface {
>     Process(tasks <-chan Task, results chan<- Result)
> }
> ```

## Gotchas

**Cannot close receive-only channels:** The Go spec explicitly states closing a receive-only channel is a compile error. This is intentional design—only the sender should close a channel to prevent send-to-closed panics:

> [!example]- Close Restriction
> ```go
> func worker(tasks <-chan Task) {
>     close(tasks)  // ❌ COMPILE ERROR
> }
> ```

By convention, the [[Goroutine]] that created the channel is responsible for closing it. Directional types enforce this convention at compile time.

**Cannot convert back to bidirectional:** Once a channel is restricted in a function scope via parameter type or assignment, you cannot unrestrict it. The conversion is one-way: bidirectional → directional only. This is enforced by Go's type system—there is no syntax to convert a directional channel back to bidirectional.

**Nil directional channels still block forever:** Receiving from or sending to `nil` blocks forever regardless of channel directionality. This behavior is identical to nil [[Channels]] and is useful for dynamically disabling cases in [[Select Statement]] operations:

> [!example]- Nil Channel Behavior
> ```go
> var ch <-chan int  // nil receive-only channel
> <-ch               // Blocks forever, just like regular nil channel
> ```

**Arrow direction confusion:** When unsure about arrow direction, follow the arrow visually. `<-chan T` has the arrow pointing away from `chan`, indicating data flows out (receive). `chan<- T` has the arrow pointing into `chan`, indicating data flows in (send).

## Optional vs Required

Directional channels are not required—you can use bidirectional `chan T` everywhere without any runtime cost. They're optional features that trade slightly more verbose function signatures for compile-time guarantees and self-documenting code. Many Go programs use bidirectional channels throughout and work perfectly fine. The decision to use directional channels depends on whether the additional type safety and API clarity justify the added verbosity in your specific context.

## Runtime Behavior

All three channel types—bidirectional, receive-only, and send-only—have identical memory layout and performance characteristics. The same channel structure exists in the [[Go Runtime]] regardless of type. The directional restriction exists purely in Go's type system and disappears during compilation. There is zero runtime overhead for using directional channels; the restriction is enforced before the program even runs, making it a compile-time feature with no impact on execution speed or memory usage.
