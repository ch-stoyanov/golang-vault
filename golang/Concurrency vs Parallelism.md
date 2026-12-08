**What it is:** Concurrency is about program structure (dealing with multiple things), parallelism is about execution (doing multiple things simultaneously).

---

> **Go Proverb:** "Concurrency is not parallelism."

This distinction is fundamental to understanding Go's runtime and why 10,000 [[Goroutine|goroutines]] can run on 8 [[CPU Core|cores]].

## Definitions

**Concurrency** = dealing with multiple things at once
- Property of the **program structure**
- Design and composition of independent tasks
- Can exist on a single core through time-slicing/interleaving
- About decomposing a problem into independently executable pieces

**Parallelism** = doing multiple things at once
- Property of the **execution**
- Simultaneous execution on multiple cores
- Requires multiple [[CPU Core|cores]] for true simultaneity
- About performance and throughput

## Key Insight

- **Concurrency is a property of the program** - how you structure your code
- **Parallelism is a property of the execution** - how your code runs
- Concurrency **enables** parallelism but doesn't **require** it
- A concurrent program can run on 1 core or 100 cores - the structure doesn't change

## Concurrency WITHOUT Parallelism (Single Core)

When [[GOMAXPROCS]] is set to 1, you have concurrency but no parallelism:

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "time"
)

func main() {
    runtime.GOMAXPROCS(1) // Force single core
    
    var wg sync.WaitGroup
    wg.Add(1000)
    
    // Launch 1000 concurrent goroutines
    for i := 0; i < 1000; i++ {
        go func(id int) {
            defer wg.Done()
            // Simulate work
            time.Sleep(10 * time.Millisecond)
            fmt.Printf("Goroutine %d\n", id)
        }(i)
    }
    
    wg.Wait()
}
```

**Execution pattern:**
```
Single Core Timeline:
Time → [G1] [G2] [G3] [G1] [G4] [G5] [G2] [G6] ...
       ↑    ↑    ↑    ↑    ↑    ↑    ↑    ↑
       Interleaved execution - only one runs at any instant
```

All 1000 goroutines are **concurrent** (structured as independent tasks), but execution is **sequential** (time-sliced on one core). The [[Go Scheduler]] switches between them.

**Still useful without parallelism:**
- Better program structure - decompose complex logic into independent pieces
- Non-blocking I/O - goroutines park during I/O, others run
- Responsive programs - UI doesn't freeze while background work happens
- Easier reasoning - think in terms of communicating tasks, not callbacks

## Concurrency WITH Parallelism (Multi-Core)

When [[GOMAXPROCS]] matches available cores, concurrent goroutines execute in parallel:

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "sync/atomic"
)

func main() {
    runtime.GOMAXPROCS(8) // Use 8 cores
    
    var counter int64
    var wg sync.WaitGroup
    wg.Add(10000)
    
    // Launch 10,000 concurrent goroutines
    for i := 0; i < 10000; i++ {
        go func() {
            defer wg.Done()
            // CPU-bound work
            sum := 0
            for j := 0; j < 1_000_000; j++ {
                sum += j
            }
            atomic.AddInt64(&counter, 1)
        }()
    }
    
    wg.Wait()
    fmt.Printf("Completed %d goroutines\n", counter)
}
```

**Execution pattern:**
```
8 Cores executing in parallel:
Core 0: [G1  ] [G9  ] [G17 ] [G25 ] ...
Core 1: [G2  ] [G10 ] [G18 ] [G26 ] ...
Core 2: [G3  ] [G11 ] [G19 ] [G27 ] ...
Core 3: [G4  ] [G12 ] [G20 ] [G28 ] ...
Core 4: [G5  ] [G13 ] [G21 ] [G29 ] ...
Core 5: [G6  ] [G14 ] [G22 ] [G30 ] ...
Core 6: [G7  ] [G15 ] [G23 ] [G31 ] ...
Core 7: [G8  ] [G16 ] [G24 ] [G32 ] ...
        ↑      ↑      ↑      ↑
        8 goroutines execute simultaneously
        
Run queues hold remaining 9,992 goroutines
```

- **10,000 goroutines** = concurrency (program structure)
- **8 executing simultaneously** = parallelism (hardware capability)
- Only 8 run at any instant, the rest wait in [[G-M-P Model|P local queues]] or the global queue
- The [[Go Scheduler]] uses [[Work Stealing]] to distribute work across all cores

## Real-World Scenarios

### I/O-Bound: Web Server (Concurrency Dominates)

```go
// 1000 concurrent HTTP requests on 8 cores
// Feels fast because goroutines park during network I/O
for i := 0; i < 1000; i++ {
    go handleRequest(req)
}
```

**Why it's fast:**
- Goroutine receives request → runs on core
- Goroutine calls `db.Query()` → parks (no longer needs core)
- Scheduler runs a different goroutine on that core
- DB response arrives → original goroutine resumes

**Result:** 8 cores stay busy even with 1000 requests because most goroutines are parked (waiting for I/O), not running.

### CPU-Bound: Image Processing (Parallelism Dominates)

```go
// 100 images to process on 8 cores
// Speedup limited to ~8x because work is CPU-bound
for _, img := range images {
    go processImage(img) // Pure computation, no I/O
}
```

**Why speedup is limited:**
- Each goroutine does continuous CPU work (no parking)
- Only 8 can execute simultaneously (hardware limit)
- Maximum speedup: ~8x compared to sequential
- More than 100 goroutines doesn't help - still bottlenecked by 8 cores

### Mixed: Database Connection Pool

```go
// 100 concurrent goroutines
// 10 database connections (middleware bottleneck)
// 8 cores (hardware bottleneck)
for i := 0; i < 100; i++ {
    go func() {
        conn := pool.Get() // May block if all 10 connections busy
        defer pool.Put(conn)
        result := conn.Query() // I/O - goroutine parks
        process(result)        // CPU work
    }()
}
```

**Multiple bottlenecks:**
- 100 goroutines (concurrency)
- 10 can hold DB connections (middleware limit)
- 8 can execute on cores (hardware limit)

**Pattern:** Having more concurrent tasks (goroutines) than parallel execution slots (cores) is normal and useful.

## Common Misconceptions

### Misconception 1: "More goroutines = faster"

**Wrong for CPU-bound work:**

```go
// Processing 1000 CPU-bound tasks
func processData(data []int) {
    var wg sync.WaitGroup
    
    // BAD: Launching 1000 goroutines doesn't help
    for _, item := range data {
        wg.Add(1)
        go func(x int) {
            defer wg.Done()
            // Pure CPU work, no I/O
            result := expensiveComputation(x)
            results <- result
        }(item)
    }
    wg.Wait()
}
```

**Why it doesn't help:** On 8 cores, only 8 goroutines execute simultaneously. Launching 1000 just adds scheduling overhead. Better to use a worker pool matching [[GOMAXPROCS]].

**Right approach for CPU-bound work:**

```go
// Launch one worker per core
numWorkers := runtime.GOMAXPROCS(0)
jobs := make(chan int, len(data))
results := make(chan int, len(data))

for i := 0; i < numWorkers; i++ {
    go worker(jobs, results)
}
```

### Misconception 2: "Concurrency requires multiple cores"

**Wrong:** Concurrency works fine on a single core through time-slicing.

```go
// This program is concurrent even with GOMAXPROCS=1
func main() {
    runtime.GOMAXPROCS(1)
    
    go downloadFile("url1") // Concurrent task 1
    go downloadFile("url2") // Concurrent task 2
    go downloadFile("url3") // Concurrent task 3
    
    time.Sleep(5 * time.Second)
}
```

On a single core:
- The three downloads are **concurrent** (structured as independent tasks)
- Execution is **sequential** but interleaved (time-sliced)
- Still faster than synchronous downloads because goroutines park during network I/O

### Misconception 3: "Go makes everything parallel"

**Wrong:** Go provides **concurrency primitives** ([[Goroutine|goroutines]], [[Channels]]), but parallelism depends on:
- Number of [[CPU Core|cores]] available
- [[GOMAXPROCS]] setting (controls parallel execution)
- Nature of work (CPU-bound vs I/O-bound)

Go gives you the tools to write concurrent programs that **can take advantage** of parallelism when cores are available, but doesn't guarantee parallel execution.

## How 10,000 Goroutines Work on 8 Cores

This answers the original question from [[Goroutine]]:

```
10,000 goroutines = CONCURRENCY (program structure)
↓
Scheduler maps to M (OS threads) via G-M-P Model
↓
GOMAXPROCS=8 limits to 8 P (processors)
↓
8 P execute on 8 cores = PARALLELISM (simultaneous execution)
↓
Only 8 goroutines run simultaneously, rest wait in queues
```

**Why this works:**

1. **Concurrency (structure):** 10,000 goroutines represent 10,000 independent tasks. They don't need to run simultaneously - they just need to be independently schedulable.

2. **Parallelism (execution):** The [[Go Scheduler]] maps goroutines to [[G-M-P Model|P (processors)]], limited by [[GOMAXPROCS]]. With 8 cores, only 8 execute simultaneously.

3. **Scheduling:** When a running goroutine:
   - Completes → scheduler picks next from queue
   - Blocks on I/O → parks, scheduler runs different goroutine
   - Runs too long → preempted, scheduler switches to another

4. **Distribution:** [[Work Stealing]] keeps all 8 cores busy by moving goroutines from busy Ps to idle Ps.

**Execution timeline:**
```
Time slice 1: Cores run G1-G8 (8 parallel)
Time slice 2: Cores run G9-G16 (8 parallel)
Time slice 3: Cores run G17-G24 (8 parallel)
...
Time slice 1250: Cores run G9993-G10000 (8 parallel)

Total: 10,000 goroutines (concurrent)
Simultaneously: 8 goroutines (parallel)
```

## Go's Role in Concurrency and Parallelism

**Go provides concurrency:**
- [[Goroutine|Goroutines]] - lightweight concurrent tasks
- [[Channels]] - communication between concurrent tasks
- [[Go Scheduler]] - manages concurrent goroutines efficiently
- Select statement for multiplexing [[Channels]]

**Hardware provides parallelism:**
- Multiple [[CPU Core|cores]] - simultaneous execution
- [[GOMAXPROCS]] controls how many cores Go uses
- OS threads (M in [[G-M-P Model]]) bridge goroutines to cores

**Go's advantage:** Write concurrent programs naturally (with goroutines and [[Channels]]), and they automatically scale to use available parallelism:
- 1 core → sequential execution, concurrent structure
- 8 cores → 8-way parallel execution, same concurrent structure
- 128 cores → 128-way parallel execution, same concurrent structure

The **program doesn't change** - only the parallelism scales with hardware.

## Summary

| Aspect | Concurrency | Parallelism |
|--------|-------------|-------------|
| **Definition** | Dealing with multiple things at once | Doing multiple things at once |
| **Property of** | Program structure | Execution |
| **Requires** | Independent tasks ([[Goroutine|goroutines]]) | Multiple [[CPU Core|cores]] |
| **Example** | 10,000 goroutines | 8 cores |
| **Controlled by** | Program design | [[GOMAXPROCS]], hardware |
| **Can exist alone?** | Yes (single core) | No (requires concurrent tasks) |

**The key takeaway:** Go gives you powerful concurrency primitives. Whether your concurrent program executes in parallel depends on the hardware and [[GOMAXPROCS]]. Structure your program with concurrency (goroutines, [[Channels]]), and parallelism comes naturally when cores are available.
