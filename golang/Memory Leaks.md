# Memory Leaks

**What it is:** Logical memory leaks where memory remains reachable to the [[Garbage Collector]] but unused by the program, preventing collection.

## Classic vs Logical Leaks

Traditional languages (C/C++) have classic leaks: allocated memory with no pointer reference, never freed. Go's [[Garbage Collector]] prevents classic leaks by automatically freeing unreachable memory. Go's leaks are logical: memory is reachable from GC roots (goroutines, global variables, stack frames) but no longer needed by program logic. The GC cannot distinguish "reachable but unused" from "reachable and active," so these allocations persist indefinitely.

## Core Leak Patterns

### 1. Goroutine Leaks (Most Common)

Goroutine leaks occur when a goroutine blocks forever and never exits. Each goroutine consumes approximately 2KB for its stack plus any heap memory it references. Blocked goroutines remain reachable GC roots, preventing collection of all memory they reference.

**Root cause:** Goroutine waits on operation that never completes (channel with no sender/receiver, missing [[context]] cancellation, lock never released).

**Common patterns:**

Blocked channel receive with no sender:
```go
func leaky() {
    ch := make(chan int)
    go func() {
        val := <-ch  // blocks forever, no sender exists
        fmt.Println(val)
    }()
    // goroutine never exits, leaks 2KB + stack refs
}
```

Missing context cancellation in [[Select Statement]]:
```go
func worker(taskCh <-chan Task) {
    for {
        select {
        case task := <-taskCh:
            process(task)
        // no ctx.Done() case - goroutine can never exit
        }
    }
}
```

**Solution:** Always provide exit path via [[context]] cancellation:
```go
func worker(ctx context.Context, taskCh <-chan Task) {
    for {
        select {
        case task := <-taskCh:
            process(task)
        case <-ctx.Done():
            return  // goroutine exits, freed by GC
        }
    }
}
```

**Detection:** Monitor `runtime.NumGoroutine()` over time. Sustained growth indicates leak:
```go
func trackGoroutines() {
    ticker := time.NewTicker(10 * time.Second)
    defer ticker.Stop()
    
    for range ticker.C {
        count := runtime.NumGoroutine()
        log.Printf("Active goroutines: %d", count)
    }
}
```

### 2. time.After Leaks

The [[Timeout Pattern]] using `time.After` creates a new timer on each call. Each timer allocates a goroutine and channel that persist until the timer expires, even if the result is never read. In loops or high-frequency operations, thousands of abandoned timers accumulate.

**Root cause:** Each `time.After(d)` creates resources that survive for duration `d`, regardless of whether the timeout is still needed.

**Leaky pattern:**
```go
func pollWithLeak(url string) {
    for {
        select {
        case <-time.After(1 * time.Second):  // new timer every iteration
            resp, _ := http.Get(url)
            process(resp)
        }
        // previous timer still running for 1 second
        // accumulates thousands of timers
    }
}
```

Each iteration creates a new timer. If loop runs 1000 times per second with 1-second timeout, 1000 active timers exist simultaneously, each consuming a few KB.

**Solution:** Create timer once, reuse with `Reset()`:
```go
func pollCorrectly(ctx context.Context, url string) {
    timer := time.NewTimer(1 * time.Second)
    defer timer.Stop()
    
    for {
        select {
        case <-timer.C:
            resp, _ := http.Get(url)
            process(resp)
            timer.Reset(1 * time.Second)  // reuse same timer
        case <-ctx.Done():
            return
        }
    }
}
```

### 3. Unbounded Data Structures

Data structures that grow without limit become memory leaks when reachable from GC roots (global variables, long-lived objects). The [[Garbage Collector]] cannot collect reachable objects, even if they're no longer used.

**Root cause:** Global variables are permanent GC roots. All objects reachable from globals remain allocated indefinitely.

**Leaky pattern - global cache without eviction:**
```go
var globalCache = make(map[string]*LargeObject)  // GC root

func cacheObject(key string, obj *LargeObject) {
    globalCache[key] = obj  // added but never removed
}

func process(key string, data []byte) {
    obj := &LargeObject{Data: data}
    cacheObject(key, obj)
    // obj stays in map forever, never GC'd
}
```

After processing millions of keys, `globalCache` holds millions of entries. All are reachable from global root, none can be collected.

**Other patterns:**
- [[Maps]] that only insert, never delete
- [[Slices]] that append without bounds
- Buffered [[Channels]] with slow consumer (faster producer fills buffer indefinitely)

**Solution:** Implement eviction policy (LRU, TTL, size limit):
```go
type LRUCache struct {
    maxSize int
    cache   map[string]*entry
    list    *list.List  // doubly-linked list for LRU
}

func (c *LRUCache) Put(key string, value *LargeObject) {
    if len(c.cache) >= c.maxSize {
        oldest := c.list.Back()
        c.list.Remove(oldest)
        delete(c.cache, oldest.Value.(*entry).key)  // evict oldest
    }
    // add new entry
    elem := c.list.PushFront(&entry{key: key, value: value})
    c.cache[key] = elem.Value.(*entry)
}
```

Bounded cache ensures memory usage stays within limits. Evicted entries become unreachable, collected by GC.

### 4. Defer and Closure Accumulation

The [[defer]] statement is function-scoped, not block-scoped. In loops, deferred calls accumulate until the function exits. For resource-holding operations (file handles, connections), this causes resource exhaustion before memory pressure.

**Root cause:** `defer` executes at function return, not loop iteration end. Loop body defers accumulate in LIFO stack.

**Leaky pattern - defer in loop:**
```go
func processFiles(paths []string) error {
    for _, path := range paths {
        file, err := os.Open(path)
        if err != nil {
            return err
        }
        defer file.Close()  // deferred until processFiles returns
        
        process(file)
    }
    // all file handles still open here
    // OS limit: 1024-4096 open files
    return nil
}
```

Processing 10,000 files keeps all 10,000 handles open until function exits. Hits OS file descriptor limit (typically 1024-4096), causing `open` failures.

**Solution:** Extract loop body to helper function:
```go
func processFiles(paths []string) error {
    for _, path := range paths {
        if err := processFile(path); err != nil {
            return err
        }
    }
    return nil
}

func processFile(path string) error {
    file, err := os.Open(path)
    if err != nil {
        return err
    }
    defer file.Close()  // executes when processFile returns (each iteration)
    
    return process(file)
}
```

Each `processFile` call executes `defer` at its return, closing file handle immediately.

**Closure captures:** Closures capturing variables can retain memory longer than expected (see [[Loop Variable Capture]]), but this is typically short-lived, not a true leak unless closure itself leaks.

### 5. Context Leaks

Functions like `context.WithTimeout` and `context.WithCancel` allocate internal resources (timer goroutines, cancellation channels). Failing to call the returned `cancel()` function prevents cleanup, leaking these resources for the full timeout duration.

**Root cause:** `WithTimeout` starts internal timer goroutine. Without `cancel()`, timer runs full duration even if context no longer needed.

**Leaky pattern - missing defer cancel:**
```go
func makeRequest(url string) error {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    // missing defer cancel() - timer runs full 5 seconds
    
    req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return err  // timer still running
    }
    resp.Body.Close()
    return nil  // timer still running
}
```

If request completes in 100ms, timer goroutine still runs for remaining 4.9 seconds. High-frequency calls accumulate thousands of timer goroutines.

**Solution:** Always `defer cancel()` immediately:
```go
func makeRequest(url string) error {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()  // cleanup resources immediately when function exits
    
    req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()
    return nil
}
```

Calling `cancel()` stops timer goroutine immediately, preventing resource accumulation. Always defer `cancel()` even if you think timeout will expire naturally—it's for resource cleanup, not just cancellation logic.

## Detection Tools

### Runtime Metrics

Monitor goroutine and memory growth in production:

```go
func monitorRuntime() {
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()
    
    var m runtime.MemStats
    for range ticker.C {
        goroutines := runtime.NumGoroutine()
        runtime.ReadMemStats(&m)
        
        log.Printf("Goroutines: %d, Heap: %d MB, Sys: %d MB",
            goroutines,
            m.HeapAlloc/1024/1024,
            m.Sys/1024/1024)
    }
}
```

Sustained growth in `NumGoroutine()` or `HeapAlloc` indicates leak.

### pprof Profiling

**Goroutine profile** shows all active goroutines and their stacks:
```bash
curl http://localhost:6060/debug/pprof/goroutine > goroutine.prof
go tool pprof goroutine.prof
```

In pprof, use `top` command to see which functions have most goroutines, `list` to see source code.

**Heap profile** shows memory allocations:
```bash
curl http://localhost:6060/debug/pprof/heap > heap.prof
go tool pprof heap.prof
```

Use `top` to see functions allocating most memory, `list` for source. Compare profiles over time to identify growth.

### goleak Package

`goleak` verifies no goroutines leaked during test execution:

```go
import "go.uber.org/goleak"

func TestWorker(t *testing.T) {
    defer goleak.VerifyNone(t)  // fails if goroutines leaked
    
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    
    ch := make(chan int)
    go worker(ctx, ch)
    
    ch <- 42
    cancel()  // ensure goroutine exits
    time.Sleep(10 * time.Millisecond)  // give time to exit
}
```

If `worker` goroutine doesn't exit, test fails with leak details.

### Production Monitoring

Expose metrics for alerting:

```go
import "github.com/prometheus/client_golang/prometheus"

var goroutineGauge = prometheus.NewGauge(prometheus.GaugeOpts{
    Name: "app_goroutines_total",
    Help: "Number of active goroutines",
})

func init() {
    prometheus.MustRegister(goroutineGauge)
    
    go func() {
        ticker := time.NewTicker(15 * time.Second)
        defer ticker.Stop()
        for range ticker.C {
            goroutineGauge.Set(float64(runtime.NumGoroutine()))
        }
    }()
}
```

Alert on sustained growth (e.g., >20% increase over 10 minutes).

## Prevention Best Practices

**Goroutine management:**
- Always provide exit path via [[context]] cancellation
- Use `ctx.Done()` in [[Select Statement]] loops
- Test with `goleak.VerifyNone(t)` to catch leaks early
- Prefer structured concurrency (wait for spawned goroutines)

**Timer usage:**
- Never use `time.After` in loops—use `time.NewTimer` with `Reset()`
- Always `defer timer.Stop()` when done
- For [[Select Statement]] timeouts in loops, reuse single timer

**Data structure bounds:**
- Implement eviction policies for caches (LRU, TTL, size limit)
- Prefer local variables over global state when possible
- Use periodic cleanup goroutines for long-lived maps
- Monitor size metrics for unbounded structures

**Resource cleanup:**
- `defer` cleanup calls immediately after acquisition
- Extract loop bodies to functions when using `defer` in loops
- Always `defer cancel()` on [[context]] creation (even for timeouts)
- Close [[Channels]] when no more sends to prevent goroutine leaks

**Testing and monitoring:**
- Use `goleak` in all goroutine tests
- Run load tests with memory profiling
- Monitor `runtime.NumGoroutine()` and heap size in production
- Profile with pprof regularly to catch growth early

## Interview Focus

These patterns appear frequently in technical interviews:

1. **Goroutine leaks** - Most common production issue. Know how blocked [[Channels]] cause leaks, how [[context]] prevents them. Understand that blocked goroutines are GC roots.

2. **time.After in loops** - Classic interview question. Explain why it leaks (new timer per call), how to fix (NewTimer + Reset).

3. **Global state permanence** - Understand global variables are GC roots. All reachable objects stay allocated forever. Know eviction strategies.

4. **Defer accumulation** - Recognize `defer` is function-scoped, not loop-scoped. Know resource exhaustion happens before memory pressure. Extract helper functions.

5. **Always defer cancel()** - Not obvious to juniors. Explain it's for resource cleanup (timer goroutines), not just cancellation logic.

Emphasize detection tools (NumGoroutine, pprof, goleak) and prevention patterns ([[context]] everywhere, bounded caches, timer reuse).