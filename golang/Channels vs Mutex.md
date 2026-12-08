# Channels vs Mutex

**What it is:** Comparison of Go's two primary synchronization mechanisms - when to use each

## Core Difference

> **Go Proverb:** "Channels orchestrate; mutexes serialize."

**[[Mutex]]:** Protects shared memory (multiple [[Goroutine|goroutines]] access same data)

**[[Channels]]:** Passes data between [[Goroutine|goroutines]] (ownership transfer, no sharing)

## Decision Framework

### Use Mutex When:
- Multiple [[Goroutine|goroutines]] need to read/write **same data structure**
- Short critical sections (quick lock/unlock)
- Protecting state (counters, caches, maps)
- Performance-critical ([[Mutex]] is faster than [[Channels]])

**Pattern:** Shared state with controlled access

> [!example]- Mutex Pattern
> ```go
> var counter int
> var mu sync.Mutex
> 
> mu.Lock()
> counter++  // Shared access
> mu.Unlock()
> ```

### Use Channels When:
- **Passing ownership** of data between [[Goroutine|goroutines]]
- **Coordinating** [[Goroutine|goroutines]] (signaling, synchronization)
- **Pipeline/streaming** patterns (stages of processing)
- Distributing work to workers

**Pattern:** Data flows from sender to receiver

> [!example]- Channel Pattern
> ```go
> ch := make(chan int)
> ch <- data  // Ownership transfers
> ```

## Go's Philosophy

> **Go Proverb:** "Don't communicate by sharing memory, share memory by communicating."

**Prefer [[Channels]] for [[Goroutine]] coordination**, but [[Mutex]] is perfectly fine (and often simpler/faster) for protecting shared data structures.

## Comparison: Counter Example

### Mutex Approach

> [!example]- Counter with Mutex
> ```go
> type Counter struct {
>     mu    sync.Mutex
>     value int
> }
> 
> func (c *Counter) Inc() {
>     c.mu.Lock()
>     c.value++
>     c.mu.Unlock()
> }
> ```

**Pros:** Simple, fast, direct
**Cons:** Shared state, must remember to lock everywhere

### Channel Approach

> [!example]- Counter with Channel
> ```go
> type Counter struct {
>     ops chan func(int) int
> }
> 
> func (c *Counter) Inc() {
>     c.ops <- func(v int) int { return v + 1 }
> }
> ```

**Pros:** No shared state, no lock forgetting, serialized by design
**Cons:** More complex, slower (channel overhead), overkill for simple counter

## When Each Shines

**[[Mutex]] shines:**
- Simple shared data (counter, cache lookup, map update)
- High-frequency operations (channel overhead matters)
- Local/contained state

**[[Channels]] shine:**
- Worker pools (distributing tasks) - see [[Channel Patterns]]
- Pipelines (data flows through stages) - see [[Channel Patterns]]
- Event broadcasting (done signal via `close()`) - see [[Channel Patterns]]
- [[Goroutine]] coordination (timeout, cancellation)

## Red Flags

**[[Mutex]] problems:**
- Holding lock too long (blocks other [[Goroutine|goroutines]])
- [[Deadlock]] from wrong lock order
- Forgetting to unlock (use `defer`)

**[[Channels]] problems:**
- Complex channel juggling (passing channels everywhere)
- Overuse for simple state protection
- "Channel spaghetti" (too many channels, hard to follow flow)

## Interview Answer

**"When should you use channels vs mutexes?"**

**Short answer:**
- **[[Channels]]** - [[Goroutine|goroutines]] **communicate** (pass data, coordinate)
- **[[Mutex]]** - [[Goroutine|goroutines]] **share state** (access same variable)

**Nuanced answer:** Go's philosophy prefers [[Channels]], but [[Mutex]] is often simpler and faster for protecting shared data structures. Use whichever is clearer for your use case.

## Understanding the Tradeoffs

[[Mutex]] provides shared memory protection, allowing multiple [[Goroutine|goroutines]] to safely access the same variable by serializing access through locks. In contrast, [[Channels]] implement ownership transfer - data moves from sender to receiver with no shared state, as only one goroutine owns the data at any given time.

While Go's philosophy emphasizes "share memory by communicating" and prefers [[Channels]], [[Mutex]] remains perfectly acceptable and often simpler for protecting shared data structures. For a straightforward counter, [[Mutex]] provides simple lock/unlock operations, whereas a channel-based solution requires function passing and a [[Goroutine]] loop, adding unnecessary complexity. The simpler solution is typically better unless you specifically need goroutine coordination.

Both mechanisms prevent [[Race Conditions]], though through different approaches. [[Mutex]] serializes access to shared memory, while [[Channels]] eliminate concurrent access entirely through ownership transfer. Both can lead to [[Deadlock]] if misused, requiring careful design regardless of which approach you choose.

