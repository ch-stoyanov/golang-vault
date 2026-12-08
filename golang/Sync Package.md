# sync Package

**What it is:** Go's standard library package providing synchronization primitives for coordinating concurrent access to shared memory

## Purpose and Philosophy

> **Go Proverb:** "Don't communicate by sharing memory, share memory by communicating."

The sync package implements "communicate by sharing memory" primitives, contrasting with [[Channels]]' approach demonstrated in the proverb above. These are low-level tools for protecting shared state when multiple [[Goroutine|goroutines]] need to access the same data.

Go's official documentation recommends [[Channels]] for higher-level synchronization and communication. Most sync primitives are intended for low-level library code, with [[sync.WaitGroup]] and [[sync.Once]] being the exceptions suitable for general application code.

## Critical Rule: Never Copy

All sync types contain internal state that breaks when copied. **Always pass by pointer** after first use. This applies universally to [[Mutex]], [[RWMutex]], [[sync.WaitGroup]], [[sync.Once]], and all other sync types. See [[pointers]] for why passing by value breaks synchronization.

> [!example]- Why Copying Breaks Sync Types
> ```go
> var wg1 sync.WaitGroup
> wg1.Add(1)
> 
> wg2 := wg1  // ❌ BAD - copies internal counter state
> // Now wg1 and wg2 have separate counters - coordination broken
> 
> // ✅ GOOD - pass pointer
> func worker(wg *sync.WaitGroup) {
>     defer wg.Done()
> }
> ```

## Core Primitives

### Essential Tools (Link to Deep Dives)

**[[Mutex]]** - Mutual exclusion lock ensuring only one [[Goroutine]] accesses data at a time. Use for protecting shared state like counters, caches, or maps. Simple on/off lock with `Lock()` and `Unlock()`. The most fundamental synchronization primitive in the package.

**[[RWMutex]]** - Read/write lock allowing multiple concurrent readers OR one exclusive writer. Useful for read-heavy workloads (90%+ reads) where many [[Goroutine|goroutines]] need read access but writes are rare. More complex than [[Mutex]] due to tracking reader count and writer queue, so use only when the read parallelism justifies the overhead.

**[[sync.WaitGroup]]** - Counter-based coordination for waiting until multiple [[Goroutine|goroutines]] complete. Use in worker patterns where you spawn N goroutines and need to block until all finish. More efficient than manual counter + [[Mutex]] because it blocks without CPU polling - the [[Go Runtime]] suspends the waiting goroutine and wakes it when counter hits zero.

**[[sync.Once]]** - Ensures a function runs exactly once, even under concurrent calls from multiple [[Goroutine|goroutines]]. Common for lazy initialization and singleton patterns. Thread-safe by design. If the function panics, `Once` still considers it "done" and won't retry on subsequent calls.

### Niche Tools (Brief Descriptions)

**Pool** - Temporary object pooling for performance optimization, reducing allocations and [[Garbage Collector]] pressure. Used internally by Go's `fmt` package for output buffers. Items can be evicted automatically without notice, so only suitable for objects that can be recreated cheaply. Not appropriate for per-object free lists with short lifespans.

**Map** - Concurrent-safe map for specific use cases: write-once/read-many caches or disjoint concurrent access patterns. Most code should use regular `map` with [[Mutex]] protection for better type safety (sync.Map uses `interface{}` requiring type assertions). Specialized optimizations make it faster only in narrow scenarios.

**Cond** - Condition variables for wait/signal patterns where [[Goroutine|goroutines]] wait until a condition becomes true. Rarely needed in modern Go code - [[Channels]] usually provide cleaner solutions. Documentation explicitly recommends channels instead: closing a channel broadcasts to all waiting goroutines, sending signals one waiting goroutine.

## Decision Tree: Which Primitive?

**Protecting shared state** (counter, cache, map)?
- Read-heavy (>90% reads)? → [[RWMutex]]
- Mixed read/write? → [[Mutex]]

**Coordinating [[Goroutine|goroutines]]**?
- Wait for N goroutines to finish? → [[sync.WaitGroup]]
- One-time initialization? → [[sync.Once]]

**Passing data between [[Goroutine|goroutines]]**?
- Use [[Channels]] instead (ownership transfer, not shared memory)

For comprehensive comparison of when to use sync primitives versus [[Channels]], see [[Channels vs Mutex]].

## Sync vs Channels

The fundamental choice in Go concurrency: shared memory with locks ([[Mutex]], [[RWMutex]]) versus message passing ([[Channels]]).

**Use sync primitives** when multiple [[Goroutine|goroutines]] access the same data structure. Small, localized protection like a SafeCounter struct field or protecting a shared cache. Generally faster than [[Channels]] due to lower overhead.

**Use [[Channels]]** when passing ownership of data between [[Goroutine|goroutines]]. Streams of data, producer/consumer patterns, pipelines, or bigger coordination tasks. Better for communicating between [[Goroutine|goroutines]] rather than just protecting shared state.

The [[Channels vs Mutex]] page provides detailed guidance and examples for choosing between these approaches.

## Common Gotcha: The Copy Problem

> [!example]- Copying Breaks All Sync Types
> ```go
> // ❌ BAD - copies WaitGroup
> func worker(wg sync.WaitGroup) {
>     defer wg.Done()  // Modifies COPY, not shared state
> }
> 
> // ✅ GOOD - passes pointer
> func worker(wg *sync.WaitGroup) {
>     defer wg.Done()  // Modifies SHARED state
> }
> ```

This applies to all sync types: [[Mutex]], [[RWMutex]], [[sync.WaitGroup]], [[sync.Once]], Pool, Map, and Cond. The reason is that these types contain internal state (counters, queues, flags) that must be shared across [[Goroutine|goroutines]]. Copying creates separate state, breaking synchronization. This is why [[pointers]] are essential when passing sync types to functions or embedding them in structs.

## Zero Values Are Ready

All sync types are usable immediately after declaration:

> [!example]- Zero Value Usage
> ```go
> var mu sync.Mutex      // Ready to use
> var wg sync.WaitGroup  // Ready to use
> var once sync.Once     // Ready to use
> 
> mu.Lock()   // Works immediately
> ```

No initialization needed. Contrast with [[Channels]] which require `make()` before use.
