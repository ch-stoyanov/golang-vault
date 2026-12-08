# Context

**What it is:** Standardized package for cancellation, timeouts, and passing request-scoped values across API boundaries and between goroutines

## The Problem Context Solves

Before the `context` package, Go developers used manual done channel patterns for cancellation. The [[channels|done/cancellation pattern]] works but has significant limitations: no built-in timeout support, messy coordination of multiple cancellation signals, every codebase invents its own pattern, and difficulty chaining cancellation across function boundaries. The `context` package standardizes these patterns into a single, composable solution.

## Root Contexts

Every context must have a parent - Go doesn't allow orphan contexts. Two root contexts exist as the starting points for all context trees:

**`context.Background()`** is the canonical root context. Use it in `main()`, `init()`, and tests where you're establishing the known root of a request or operation tree.

**`context.TODO()`** is a placeholder for situations where you're unsure which context to use yet. It signals that the code needs a context but you haven't determined the correct one during development or refactoring.

Both are singleton instances, meaning all calls to `context.Background()` return the same underlying instance. The runtime maintains two separate trees: the Background tree and the TODO tree.

## Tree Structure and Cancellation

Contexts form parent-child trees. When a parent context is cancelled, all children in that subtree cancel automatically. Cancellation flows **down only** - cancelling a child has no effect on its parent or siblings.

This tree structure enables powerful coordination patterns. For example, when an HTTP request is cancelled, all spawned operations (database queries, downstream API calls, background processing) automatically cancel through the context tree without manual signal coordination.

## WithCancel

The `context.WithCancel(parent)` function creates a new cancellable context derived from a parent. It returns the child context and a `cancel` function. Always call `cancel` to release resources, typically via `defer`.

> [!example]- Basic WithCancel Usage
> ```go
> ctx, cancel := context.WithCancel(context.Background())
> defer cancel()  // Always call for cleanup
> 
> // Spawn workers that check cancellation
> go worker(ctx)
> go worker(ctx)
> 
> // Later: signal cancellation
> cancel()  // All workers see cancellation
> ```

Workers check for cancellation using the `Done()` method, which returns a channel that closes when the context is cancelled. This integrates naturally with [[Select Statement]] for coordinating channel operations and cancellation:

> [!example]- Checking Cancellation in Worker
> ```go
> func worker(ctx context.Context) {
>     for {
>         select {
>         case <-ctx.Done():  // Channel closes on cancel
>             return  // Graceful exit
>         case <-workQueue:
>             // Process work
>         }
>     }
> }
> ```

The pattern mirrors the manual [[channels|done/cancellation pattern]] but with standardized semantics and additional features like automatic tree propagation.

## WithoutCancel

Introduced in Go 1.21, `context.WithoutCancel(parent)` creates a child context that breaks the cancellation chain while preserving values from the parent. When the parent cancels, the child remains active.

The primary use case is cleanup and logging operations that should continue even after the parent request is cancelled:

> [!example]- WithoutCancel for Cleanup
> ```go
> func handleRequest(ctx context.Context) {
>     // Do main work with cancellable context
>     result, err := processRequest(ctx)
>     
>     // Cleanup must complete even if ctx cancelled
>     cleanupCtx := context.WithoutCancel(ctx)
>     logResult(cleanupCtx, result, err)
> }
> ```

The `Done()` method on a WithoutCancel context returns `nil` (not a channel), so `<-ctx.Done()` in a [[Select Statement]] will block forever as expected for a non-cancellable context.

## WithValue

The `context.WithValue(parent, key, value)` function attaches a key-value pair to a context, returning a new child context. Values inherit down the tree - children can access values set by any ancestor.

Keys should use **custom types** (typically empty structs) to prevent collisions between packages:

> [!example]- Custom Type Keys
> ```go
> // In auth package
> type userIDKey struct{}
> 
> func WithUserID(ctx context.Context, id int) context.Context {
>     return context.WithValue(ctx, userIDKey{}, id)
> }
> 
> func GetUserID(ctx context.Context) (int, bool) {
>     id, ok := ctx.Value(userIDKey{}).(int)
>     return id, ok
> }
> ```

Even if two packages define a type with the same name, the types are distinct at the type system level. Each package's `userIDKey` is a unique type, preventing collisions:

> [!example]- No Collision Between Packages
> ```go
> // Package auth
> type userIDKey struct{}
> ctx = context.WithValue(ctx, userIDKey{}, 12345)
> 
> // Package logging (different file/package)
> type userIDKey struct{}  // Different type, despite same name
> ctx = context.WithValue(ctx, userIDKey{}, 67890)
> 
> // Both values coexist - different keys
> ```

The `Value(key)` method returns `any` (interface{}), requiring a type assertion to recover the original type. If the key doesn't exist, it returns `nil`.

**Good uses for context values:**
- Request ID / Trace ID for distributed tracing
- Authentication tokens
- Request-scoped metadata (user agent, locale)

**Bad uses (but technically allowed):**
- Function parameters that should be explicit
- Configuration that belongs in structs
- Feature flags
- Large data structures

## WithTimeout and WithDeadline

Contexts can automatically cancel after a duration or at a specific time, enabling timeout-based operations without manual timer coordination.

**`context.WithTimeout(parent, duration)`** creates a context that automatically cancels after the specified duration. It returns both a child context and a `cancel` function:

> [!example]- Basic WithTimeout Usage
> ```go
> ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
> defer cancel()  // Always defer, even with timeout
> 
> // Operation will auto-cancel in 5 seconds
> result, err := makeAPICall(ctx)
> if err == context.DeadlineExceeded {
>     log.Println("Operation timed out")
> }
> ```

**Always call `defer cancel()`** even with timeout contexts. If your operation completes in 2 seconds but the timeout is 5 seconds, calling `cancel()` releases resources immediately instead of waiting for the timeout timer to fire. Deferring `cancel()` ensures cleanup happens as soon as the function exits.

**`context.WithDeadline(parent, time.Time)`** cancels at an absolute time instead of after a duration. `WithTimeout` is syntactic sugar for `WithDeadline`:

> [!example]- WithTimeout as WithDeadline Sugar
> ```go
> // These are equivalent:
> ctx, cancel := context.WithTimeout(parent, 5*time.Second)
> ctx, cancel := context.WithDeadline(parent, time.Now().Add(5*time.Second))
> ```

Use `WithTimeout` when thinking in durations (5 seconds from now), and `WithDeadline` when you have a specific absolute time (must finish by 3:00 PM).

Both functions provide manual cancellation alongside the automatic timeout. You don't need to wrap `WithCancel` around `WithTimeout` - the cancel function is already included:

> [!example]- Manual Cancellation with Timeout
> ```go
> ctx, cancel := context.WithTimeout(parent, 30*time.Second)
> defer cancel()
> 
> // Can manually cancel before timeout fires
> if quickCheckFails() {
>     cancel()  // Immediate cancellation
>     return
> }
> 
> // Otherwise, auto-cancels at 30s
> doWork(ctx)
> ```

It's safe to call `cancel()` multiple times - subsequent calls have no effect.

## Timeout Inheritance

When contexts form a tree, a child's effective timeout is the **minimum of all ancestor timeouts**. The context that reaches its deadline first cancels the entire subtree:

> [!example]- Parent Timeout Overrides Longer Child Timeout
> ```go
> parent, pCancel := context.WithTimeout(context.Background(), 10*time.Second)
> defer pCancel()
> 
> // Child timeout is 30s, but parent only gives 10s
> child, cCancel := context.WithTimeout(parent, 30*time.Second)
> defer cCancel()
> 
> // child cancels at 10s (parent's deadline), not 30s
> ```

This ensures that when a parent operation (like an HTTP request) times out, all child operations (database queries, API calls) respect that deadline even if they individually requested longer timeouts.

## The Context Interface

All contexts implement four methods that provide access to cancellation, deadlines, and values:

> [!example]- Complete Context Interface
> ```go
> type Context interface {
>     Done() <-chan struct{}              // Returns channel, closes on cancel
>     Err() error                         // Why cancelled (nil if not cancelled)
>     Deadline() (time.Time, bool)        // Deadline if set, bool indicates presence
>     Value(key any) any                  // Retrieve values from tree
> }
> ```

**`Done()`** returns a receive-only channel that closes when the context is cancelled. It returns a channel (rather than a boolean) specifically for use in [[select-statement|select statements]] - select only works with channels. The channel pattern also enables efficient blocking until cancellation rather than polling:

> [!example]- Done() in Select Statement
> ```go
> select {
> case <-ctx.Done():
>     return ctx.Err()  // Cancelled
> case result := <-workChan:
>     return process(result)
> }
> ```

**`Err()`** returns `nil` if the context is still active, or an error explaining why it was cancelled. Use it to distinguish between timeout and manual cancellation:

> [!example]- Distinguishing Cancellation Reasons
> ```go
> <-ctx.Done()
> 
> if ctx.Err() == context.DeadlineExceeded {
>     log.Println("Operation timed out")
> } else if ctx.Err() == context.Canceled {
>     log.Println("Manually cancelled")
> }
> ```

`context.DeadlineExceeded` indicates a timeout fired. `context.Canceled` indicates manual `cancel()` was called. Both are sentinel errors suitable for `==` comparison.

**`Deadline()`** returns the absolute deadline time and a boolean indicating whether a deadline is set. Use it to check remaining time and make decisions:

> [!example]- Checking Time Remaining
> ```go
> deadline, ok := ctx.Deadline()
> if ok {
>     remaining := time.Until(deadline)
>     if remaining < 1*time.Second {
>         return errors.New("insufficient time remaining")
>     }
> }
> 
> // Proceed with operation
> startLongTask(ctx)
> ```

If no deadline is set, `Deadline()` returns `(zero-time, false)`. The zero-time is the zero value of `time.Time`, which can be checked with `t.IsZero()`.

**`Value(key)`** searches up the context tree for the given key, returning the value or `nil` if not found. Covered in the WithValue section above.

## How Methods Map to Context Types

All contexts implement all four interface methods, but the behavior varies by context type:

- **`WithValue` context**: `Done()`, `Err()`, and `Deadline()` delegate to the parent. `Value(key)` returns the stored value if key matches, otherwise delegates to parent.
- **`WithTimeout/WithDeadline` context**: `Done()` returns a new channel that closes at the deadline. `Err()` returns `context.DeadlineExceeded` after timeout. `Deadline()` returns the configured time and `true`. `Value(key)` delegates to parent.
- **`WithCancel` context**: `Done()` returns a new channel that closes on `cancel()`. `Err()` returns `context.Canceled` after cancellation. `Deadline()` delegates to parent. `Value(key)` delegates to parent.
- **Root contexts** (`Background()`, `TODO()`): All methods return "nothing set" values - `Done()` returns `nil` channel, `Err()` returns `nil`, `Deadline()` returns `(zero-time, false)`, `Value(key)` returns `nil`.

This design allows each context type to add its specific behavior while delegating other concerns up the tree.

## Resource Leaks with Missing cancel()

Forgetting to call `cancel()` on timeout and cancellation contexts causes resource leaks. The context package maintains internal timers and goroutines for timeout contexts:

> [!example]- Resource Leak Example
> ```go
> func leakyFunction() {
>     ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
>     // Missing: defer cancel()
>     
>     doWork(ctx)
>     return  // Timer stays active for 5 seconds even if doWork finishes instantly
> }
> ```

Without `defer cancel()`, the timeout timer runs for the full duration even if the work completes early. In a high-throughput system, this accumulates timers and goroutines, eventually exhausting resources. Always defer cancel immediately after creation.

## Idiomatic Patterns

The most idiomatic pattern is **multi-step derivation** where you build up a context by chaining multiple derivations:

> [!example]- Multi-step Derivation (Most Idiomatic)
> ```go
> ctx := context.Background()
> ctx = context.WithValue(ctx, traceIDKey{}, generateTraceID())
> ctx = context.WithValue(ctx, userIDKey{}, userID)
> ctx, cancel := context.WithCancel(ctx)
> defer cancel()
> 
> processRequest(ctx)
> ```

For single derivations, inline creation is acceptable:

> [!example]- Inline Single Derivation
> ```go
> ctx, cancel := context.WithCancel(context.Background())
> defer cancel()
> ```

Both patterns are idiomatic. Multi-step derivation is clearer when building complex contexts with multiple values and cancellation, while inline is concise for simple cases.

## Value Inheritance

Values inherit down the context tree. A child can access any value set by its parent, grandparent, or any ancestor. When you call `ctx.Value(key)`, the context searches up the tree until it finds the key or reaches the root:

> [!example]- Value Inheritance Example
> ```go
> type traceIDKey struct{}
> 
> ctx := context.Background()
> ctx = context.WithValue(ctx, traceIDKey{}, "trace-123")
> 
> // Create child with cancellation
> ctx, cancel := context.WithCancel(ctx)
> defer cancel()
> 
> // Child inherits parent's values
> traceID := ctx.Value(traceIDKey{}).(string)  // "trace-123"
> ```

Children cannot modify parent values - `WithValue` always creates a new child context. This immutability ensures values flow down the tree without surprising mutations affecting other branches.

## Best Practices and Anti-patterns

**Context as first parameter** is a Go convention (not enforced by the compiler) where functions accepting context should always place it as the first parameter in the signature. For example: `func DoWork(ctx context.Context, userID int) error`. This consistency across Go codebases makes cancellation-aware functions easy to spot at a glance.

**Don't store context in structs.** Storing a context as a struct field is an anti-pattern because contexts are request-scoped (short-lived) while structs are often long-lived. Storing the context ties all methods of that struct to one request's lifetime and cancellation. The correct pattern is passing context as a parameter to each method that needs it:

> [!example]- Context Storage Anti-pattern
> ```go
> // ❌ Bad: storing context in struct
> type Server struct {
>     ctx context.Context
> }
> 
> func (s *Server) HandleRequest() {
>     // All methods tied to one context
> }
> 
> // ✅ Good: passing context as parameter
> type Server struct {
>     // No context field
> }
> 
> func (s *Server) HandleRequest(ctx context.Context) {
>     // Each request gets its own context
> }
> ```

**Never pass nil context.** Passing `nil` where a context is expected will cause a panic if the function calls `ctx.Done()` or other methods. If you don't yet have a proper context, use `context.TODO()` or `context.Background()` instead. The `TODO()` function returns a valid context that signals "this needs a real context later" while preventing panics.

> [!example]- Nil Context Anti-pattern
> ```go
> // ❌ Bad: nil will panic
> DoWork(nil, data)
> 
> // ✅ Good: TODO signals incomplete implementation
> DoWork(context.TODO(), data)
> 
> // ✅ Good: Background for actual root contexts
> DoWork(context.Background(), data)
> ```

**What belongs in WithValue** is a common source of confusion. Context values should contain request-scoped metadata for cross-cutting concerns like logging, tracing, and authorization. Good uses include trace IDs, request IDs, authentication tokens, and user IDs. These values typically flow through many layers without every function needing explicit parameters for them.

Bad uses include application data like database connections (pass as struct field or parameter), feature flags (use configuration struct), and optional function parameters (use explicit parameters). The rule: if it's about the request's identity or lifecycle, use context; if it's application logic, use explicit parameters.

> [!example]- Context Value Guidelines
> ```go
> // ✅ Good - request-scoped metadata
> ctx = context.WithValue(ctx, traceIDKey{}, "trace-abc-123")
> ctx = context.WithValue(ctx, requestIDKey{}, "req-456")
> ctx = context.WithValue(ctx, authTokenKey{}, token)
> 
> // ❌ Bad - application data belongs in parameters
> func ProcessUser(ctx context.Context, userID int, db *sql.DB) {
>     // NOT: db from context.WithValue
> }
> 
> // ❌ Bad - feature flags belong in config
> type Config struct {
>     EnableNewFeature bool
> }
> // NOT: context.WithValue(ctx, "feature-flag", true)
> ```

## Context vs Channels

The `context` package and [[channels]] solve overlapping but distinct coordination problems. Understanding when to use each leads to cleaner, more idiomatic Go code.

**Use Context when** cancellation needs to propagate across API boundaries with standard interfaces that libraries expect. HTTP handlers receive `r.Context()`, gRPC services expect context as the first parameter, and database packages use `db.QueryContext(ctx, ...)`. Context also provides built-in timeout and deadline support through `WithTimeout` and `WithDeadline`, and enables request-scoped values like trace IDs and auth tokens to flow through call stacks.

**Use Channels when** communicating actual data (not just cancellation signals). Channels like `results := make(chan Result)` enable receiving data, not just signaling done. They're essential for worker pool and pipeline patterns where multiple workers pull from the same job channel. Channels also enable custom coordination logic for complex multi-stage synchronization that goes beyond simple cancellation.

**Combining Context and Channels** is a very common Go pattern where context handles cancellation while channels handle data flow:

> [!example]- Context + Channels Pattern
> ```go
> func worker(ctx context.Context, jobs <-chan Job, results chan<- Result) {
>     for {
>         select {
>         case job := <-jobs:
>             result := process(job)
>             results <- result
>         case <-ctx.Done():
>             return  // Context cancels worker
>         }
>     }
> }
> ```

The worker uses a [[Select Statement]] to multiplex between receiving jobs from the channel and checking for cancellation via the context. This pattern appears throughout idiomatic Go code: channels for data, context for cancellation.

**Mental model:** Context is high-level (API boundaries, cross-service cancellation, standard interfaces), while channels are low-level (internal goroutine coordination, data flow). The [[Done Cancellation Pattern]] using manual done channels predates the `context` package and demonstrates the underlying mechanics, but modern Go code standardizes on context for cancellation.

## Understanding Context's Role

The `context` package unifies three orthogonal concerns - cancellation, deadlines, and request-scoped values - into a single interface that passes cleanly across API boundaries. Rather than each function inventing its own cancellation mechanism or passing ad-hoc parameters, `context.Context` provides a standard first parameter convention.

The tree structure enables compositional patterns. You can build up a context with values at the top level, then branch into multiple cancellable subtrees for parallel operations. Each subtree can be cancelled independently while sharing the parent's values.

The requirement that contexts must have parents (no orphans) enforces proper lifecycle management. Every context traces back to either `Background()` or `TODO()`, making the cancellation hierarchy explicit and debuggable.

While context values are controversial (some consider them too "magical" for passing data), they serve a specific purpose: request-scoped metadata that crosses package boundaries where adding explicit parameters would be invasive. The key is discipline - use them for cross-cutting concerns like trace IDs, not as a general-purpose dependency injection mechanism.

The standardization around `context` enables ecosystem interoperability. HTTP handlers, gRPC services, database drivers, and AWS SDKs all accept `context.Context`, allowing cancellation and deadlines to flow seamlessly through the entire call stack.
