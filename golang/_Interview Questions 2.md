# Hard Context Problems

#meta 

**Note:** This file is prefixed with `_` to signal it's private and should not be referenced in other vault files.

---

## Q1: Multiple Issues in Concurrent Handler

**What's wrong with this code? (Multiple issues)**

```go
type Handler struct {
    timeout time.Duration
}

func (h *Handler) Process(ctx context.Context, data []string) error {
    ctx, cancel := context.WithTimeout(ctx, h.timeout)
    
    var wg sync.WaitGroup
    for _, item := range data {
        wg.Add(1)
        go func(item string) {
            defer wg.Done()
            h.processItem(ctx, item)
        }(item)
    }
    
    wg.Wait()
    return ctx.Err()
}
```

**Issues:**
1. Missing `defer cancel()` - resource leak
2. `wg.Wait()` blocks forever if `processItem` doesn't respect ctx cancellation
3. No way to detect timeout while waiting - timeout fires but wait continues
4. `return ctx.Err()` is confusing - returns nil on success, error on timeout (works but unclear)
5. No error handling from individual `processItem` calls

**Fixed Version:**

```go
func (h *Handler) Process(ctx context.Context, data []string) error {
    ctx, cancel := context.WithTimeout(ctx, h.timeout)
    defer cancel()  // FIX 1: Always defer cancel
    
    errChan := make(chan error, len(data))  // FIX 2: Collect errors
    
    for _, item := range data {
        go func(item string) {
            if err := h.processItem(ctx, item); err != nil {
                errChan <- err
            } else {
                errChan <- nil
            }
        }(item)
    }
    
    // FIX 3: Timeout-aware collection with select
    for i := 0; i < len(data); i++ {
        select {
        case err := <-errChan:
            if err != nil {
                return err  // FIX 4: Return actual error
            }
        case <-ctx.Done():
            return ctx.Err()  // Timeout or parent cancel
        }
    }
    
    return nil  // All succeeded
}
```

**Key insight:** WaitGroup doesn't respect context cancellation. Use channels + select for timeout-aware coordination.

---

## Q2: Counter Increment - Three Approaches

**Scenario:** You have a global counter that multiple goroutines need to increment. You're considering three approaches:

1. Protect it with a sync.Mutex
2. Use atomic.AddInt64
3. Use a single goroutine that owns the counter, and other goroutines send increment requests via a channel

**Question:** When would you pick each approach, and what are the tradeoffs?

**Answer:**

**1. sync.Mutex**
```go
var (
    counter int64
    mu      sync.Mutex
)

mu.Lock()
counter++
mu.Unlock()
```
- **When:** Need to protect multiple operations atomically (read + write + other state)
- **Pros:** Simple, can protect complex operations, composable with other locks
- **Cons:** Slower than atomics (~50-100ns vs ~10ns), lock contention under high load
- **Use case:** Counter + other state changes must happen together

**2. atomic.AddInt64**
```go
var counter int64
atomic.AddInt64(&counter, 1)
```
- **When:** Simple numeric operations (increment, add, swap, compare-and-swap)
- **Pros:** Fastest (~10ns), lock-free, no goroutine blocking
- **Cons:** Only works for primitive types, can't protect multiple operations
- **Use case:** High-frequency simple counter (metrics, request counting)

**3. Channel + Owner Goroutine**
```go
var counter int64
increments := make(chan struct{})

go func() {
    for range increments {
        counter++
    }
}()

// Other goroutines:
increments <- struct{}{}
```
- **When:** Need coordination beyond increment (read consistency, snapshots, complex logic)
- **Pros:** No explicit locking, serial access guarantees, can add complex logic easily
- **Cons:** Slowest (~1000ns), channel overhead, requires owner goroutine lifecycle
- **Use case:** Counter with periodic snapshots, rate limiting, complex state machine

**Decision matrix:**
- **Just counting?** → Atomics
- **Counting + reading + other state?** → Mutex
- **Counting + complex coordination/logic?** → Channel

**Performance hierarchy:** atomics (10ns) > mutex (50-100ns) > channel (1000ns)

**Real-world rule:** Start with atomics for simple counters. Upgrade to mutex when you need to protect multiple operations. Use channels when the coordination logic justifies the overhead.

