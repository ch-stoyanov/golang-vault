# sync.WaitGroup

**What it is:** Counter-based synchronization mechanism that blocks until a group of [[Goroutine|goroutines]] completes

**Type:** Counting semaphore

## Core Concepts

A WaitGroup tracks outstanding [[Goroutine|goroutines]] using an internal counter. Three operations control the counter:

- **Add(delta int)** - Increments counter by delta (can add multiple at once, e.g., `wg.Add(10)` to prepare for 10 goroutines). Can be negative if counter is non-zero.
- **Done()** - Decrements counter by exactly 1 (equivalent to `Add(-1)`). Always decrements by 1—not configurable.
- **Wait()** - Blocks current [[Goroutine]] until counter reaches zero. Go runtime suspends the goroutine efficiently—no CPU polling.

When counter hits zero, all goroutines blocked on `Wait()` are released simultaneously.

### Why Not Plain int + [[Mutex]]?

A manual counter using an integer and [[Mutex]] requires polling to check when the count reaches zero, wasting CPU in a busy-wait loop. WaitGroup blocks efficiently—the Go runtime puts the waiting [[Goroutine]] to sleep and wakes it when the counter hits 0. No busy-waiting, no wasted CPU cycles.

### Thread Safety

WaitGroup has internal synchronization built in. All three methods (`Add`, `Done`, `Wait`) are thread-safe and can be called from multiple [[Goroutine|goroutines]] concurrently without external locking. No need to wrap calls with a [[Mutex]].

## Basic Usage

> [!example]- Basic WaitGroup Pattern
> ```go
> var wg sync.WaitGroup
> 
> wg.Add(1)
> go func() {
>     defer wg.Done()
>     doWork()
> }()
> 
> wg.Wait()  // Blocks until Done() called
> ```

**Flow:**
1. `Add(1)` increments counter to 1
2. Goroutine spawned, runs `doWork()`
3. `defer wg.Done()` ensures counter decrements when goroutine exits
4. `Wait()` blocks main goroutine until counter reaches 0
5. When `Done()` executes, counter becomes 0, `Wait()` returns

## When to Use

WaitGroup is ideal for coordinating multiple parallel tasks:

- Waiting for multiple [[Goroutine|goroutines]] to complete
- Coordinating parallel work (e.g., processing URLs, files)
- Ensuring cleanup before program exit
- Worker pool completion (see [[Worker Pool Pattern]] 🔵)

**Alternative:** [[Channels]] can achieve similar coordination through different mechanisms (see [[Channels vs Mutex]]).

## Common Patterns

### Pattern 1: defer wg.Done()

> [!example]- Safe Decrement with defer
> ```go
> var wg sync.WaitGroup
> 
> wg.Add(1)
> go func() {
>     defer wg.Done()  // Runs even if panic occurs
>     riskyOperation()
> }()
> 
> wg.Wait()
> ```

**Why defer:** Ensures `Done()` executes even if goroutine panics, preventing [[Deadlock]]. Without `defer`, a panic would leave the counter non-zero forever, blocking `Wait()` indefinitely.

### Pattern 2: Add Before go Statement

> [!example]- Correct Timing of Add
> ```go
> var wg sync.WaitGroup
> 
> // CORRECT: Add before go
> for i := 0; i < 10; i++ {
>     wg.Add(1)  // Increment first
>     go func(id int) {
>         defer wg.Done()
>         process(id)
>     }(i)
> }
> 
> wg.Wait()
> ```

**Why before:** Calling `Add()` inside the [[Goroutine]] creates a [[Race Conditions|race condition]]. The spawning goroutine might reach `Wait()` before the worker goroutine increments the counter, causing `Wait()` to return immediately even though work is still starting.

> [!example]- WRONG: Add Inside Goroutine (Race Condition)
> ```go
> // WRONG: Race condition
> for i := 0; i < 5; i++ {
>     go func() {
>         wg.Add(1)  // ❌ Too late! Wait() might run first
>         defer wg.Done()
>         work()
>     }()
> }
> wg.Wait()  // Might return immediately - counter still 0!
> ```

### Pattern 3: Multiple Workers

> [!example]- Coordinating Multiple Workers
> ```go
> var wg sync.WaitGroup
> urls := []string{"http://golang.org", "http://google.com", "http://github.com"}
> 
> for _, url := range urls {
>     wg.Add(1)
>     go func(u string) {
>         defer wg.Done()
>         resp, err := http.Get(u)
>         if err == nil {
>             resp.Body.Close()
>         }
>     }(url)  // Pass as argument (see [[Loop Variable Capture]])
> }
> 
> wg.Wait()  // Blocks until all HTTP requests complete
> ```

**Key points:**
- One `Add(1)` per goroutine
- Pass loop variable as function argument (see [[Loop Variable Capture]] for why)
- `defer wg.Done()` guarantees decrement on all code paths
- `Wait()` in main goroutine blocks until all workers finish

### Pattern 4: Go() Method (Go 1.25+)

> [!example]- Using Go() Method
> ```go
> var wg sync.WaitGroup
> 
> wg.Go(func() {
>     doWork1()
> })
> 
> wg.Go(func() {
>     doWork2()
> })
> 
> wg.Wait()
> ```

**New in Go 1.25:** The `Go(f func())` method spawns a goroutine and automatically manages `Add()`/`Done()`. Preferred over manual `Add()`/`Done()` pattern when spawning new goroutines.

**Limitation:** Function `f` must not panic (undefined behavior if it does).

## Critical Rules

### Rule 1: Must Not Copy

> [!example]- Copying WaitGroup is Forbidden
> ```go
> var wg1 sync.WaitGroup
> wg1.Add(1)
> 
> wg2 := wg1  // WRONG: Copying after first use
> // Counter state gets duplicated - leads to incorrect behavior
> ```

**Why:** WaitGroup contains internal state (counter, waiting goroutines). Copying duplicates state incorrectly. Always pass by pointer: `func process(wg *sync.WaitGroup)`.

### Rule 2: Negative Counter Panics

Every `Done()` call must match an `Add(1)` call. Calling `Done()` too many times decrements the counter below zero, which triggers a panic.

> [!example]- Negative Counter Causes Panic
> ```go
> var wg sync.WaitGroup
> wg.Done()  // PANIC! Counter goes 0 → -1
> 
> // Another example:
> var wg2 sync.WaitGroup
> wg2.Add(2)
> wg2.Done()
> wg2.Done()
> wg2.Done()  // PANIC: negative WaitGroup counter
> ```

**Why:** Counter going negative indicates more `Done()` calls than `Add()` calls—programmer error. Better to panic immediately than silently corrupt state. Similarly, calling `Add(-5)` when counter is only 3 will panic.

### Rule 3: Add Before Wait (for empty counter)

When counter is zero, `Add()` with positive delta must precede `Wait()`:

> [!example]- Add Timing Rules
> ```go
> var wg sync.WaitGroup
> 
> // CORRECT: Add before Wait
> wg.Add(1)
> go func() { defer wg.Done(); work() }()
> wg.Wait()
> 
> // WRONG: Wait before Add (race condition)
> go func() {
>     wg.Add(1)  // Might run after Wait() returns
>     defer wg.Done()
>     work()
> }()
> wg.Wait()
> ```

**Exception:** If counter is already non-zero, `Add()` can happen anytime (e.g., adding tasks from within a running goroutine).

### Rule 4: Reuse After Full Completion

To reuse a WaitGroup, ensure all previous `Wait()` calls have returned:

> [!example]- Reusing WaitGroup
> ```go
> var wg sync.WaitGroup
> 
> // First batch
> wg.Add(3)
> go func() { defer wg.Done(); task1() }()
> go func() { defer wg.Done(); task2() }()
> go func() { defer wg.Done(); task3() }()
> wg.Wait()  // Must complete before reuse
> 
> // Second batch - safe now
> wg.Add(2)
> go func() { defer wg.Done(); task4() }()
> go func() { defer wg.Done(); task5() }()
> wg.Wait()
> ```

## Understanding WaitGroup Mechanics

WaitGroup is a counting semaphore that tracks active tasks. The internal counter starts at zero. Each `Add(n)` increases the counter by n (can add multiple at once like `wg.Add(10)`), each `Done()` decreases by exactly 1. When the counter transitions from non-zero to zero, all goroutines blocked on `Wait()` are released.

**Efficiency over polling:** Unlike a manual counter with [[Mutex]], WaitGroup doesn't require polling. The Go runtime suspends goroutines calling `Wait()` and wakes them when the counter hits zero. This avoids wasting CPU cycles checking "is it zero yet?" in a loop.

The `defer wg.Done()` pattern is crucial for preventing [[Deadlock]]. If a goroutine panics without calling `Done()`, the counter never reaches zero and `Wait()` blocks forever. Using `defer` ensures `Done()` executes on all code paths including panics.

WaitGroup lives in memory (typically [[Heap]] 🔵 when shared across [[Goroutine|goroutines]]) and can be embedded in structs or passed by pointer. Never pass by value after first use, as copying duplicates internal state incorrectly.

The `Add()` must precede the `go` statement to avoid [[Race Conditions]]. If `Add()` happens inside the goroutine, `Wait()` might execute before `Add()`, causing premature return. Always increment the counter in the parent goroutine before spawning.

Memory synchronization is guaranteed: a `Done()` call "synchronizes before" the return of any `Wait()` call it unblocks. This ensures any memory writes before `Done()` are visible to code after `Wait()` returns (part of Go's [[Memory Model]] 🔵).

## Comparison with Other Primitives

| Primitive | Use Case | Coordination Style |
|-----------|----------|-------------------|
| WaitGroup | Wait for N goroutines to complete | Counter-based, blocks until zero |
| [[Mutex]] | Protect shared data from concurrent access | Lock-based, enforces sequential access |
| [[Channels]] | Transfer data between goroutines | Message passing, ownership transfer |
| [[Context]] 🔵 | Cancellation and timeout propagation | Hierarchical cancellation signals |

**When to choose WaitGroup:**
- Need to wait for completion (not data transfer)
- Multiple goroutines with no interdependency
- Simple barrier synchronization
- Known number of tasks (or can track dynamically with `Add()`)

**When NOT to choose WaitGroup:**
- Need cancellation/timeout → use [[Context]] 🔵
- Need to transfer results → use [[Channels]]
- Need mutual exclusion → use [[Mutex]]
