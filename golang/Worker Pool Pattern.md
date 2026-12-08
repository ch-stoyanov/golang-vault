# Worker Pool Pattern

**What it is:** Pattern for processing many tasks with a fixed number of workers, limiting concurrency using [[Channels]]

## Purpose

Control concurrency—instead of spawning one [[Goroutine]] per task (which could be thousands), use N workers pulling from a shared task queue.

**Why unbounded goroutines are problematic:**
- Goroutines are lightweight (~2KB stack) but not free
- 100,000 goroutines = ~200MB memory minimum
- Can be created faster than [[Garbage Collector]] can clean up finished ones
- Each goroutine adds scheduler overhead (even if just waiting)
- External resources may have hard limits (file descriptors, database connections)

**Worker pool solution:**
- Fixed number of goroutines (e.g., 10-100)
- Predictable memory footprint
- Bounded concurrency matches system capacity
- Tasks queue up in channel buffer instead of spawning unlimited goroutines

## Basic Pattern

> [!example]- Basic Worker Pool
> ```go
> tasks := make(chan Task, 100)  // Buffered channel = task queue
> results := make(chan Result, 100)
> 
> const MAX_WORKERS = 10
> 
> for i := 0; i < MAX_WORKERS; i++ {
>     go worker(tasks, results)
> }
> 
> func worker(tasks <-chan Task, results chan<- Result) {
>     for task := range tasks {  // Blocks waiting for tasks
>         result := process(task)
>         results <- result
>     }
>     // Exits when tasks closed and drained
> }
> 
> // Send tasks
> for _, task := range allTasks {
>     tasks <- task
> }
> close(tasks)  // Signal no more tasks
> ```

**Key mechanisms:**
- **Buffered channel as task queue** - holds pending work
- **`for task := range tasks`** - workers block waiting for work, automatically exit when channel closed and empty
- **Multiple workers compete** - Go runtime ensures only one worker receives each task
- **Backpressure** - if buffer full, sender blocks until space available

**Directional channels:** Workers use `<-chan Task` (receive-only) and `chan<- Result` (send-only) for type safety. See [[Directional Channels]] for details.

## Safe Cleanup with WaitGroup

**Problem:** Can't safely close `results` channel until all workers finished. Sending to a closed channel causes panic.

**Solution:** Use [[sync.WaitGroup]] to track worker completion, then close results in a separate goroutine.

> [!example]- WaitGroup for Safe Cleanup
> ```go
> var wg sync.WaitGroup
> 
> for i := 0; i < 10; i++ {
>     wg.Add(1)
>     go func() {
>         defer wg.Done()
>         worker(tasks, results)
>     }()
> }
> 
> // Close input channel to signal no more tasks
> close(tasks)
> 
> // Wait for all workers, then close results
> wg.Wait()      // Block until all workers call Done()
> close(results) // NOW safe - all workers finished
> ```

**Critical rule from Go blog:** *"Sends on a closed channel panic, so it's important to ensure all sends are done before calling close."* [[sync.WaitGroup]] provides this guarantee.

## Graceful Shutdown with Done Channel

**Problem:** Need to stop workers before all tasks processed (timeout, cancellation, error).

**Solution:** Add [[Done Cancellation Pattern]] channel. Workers check both `done` and `tasks` using [[Select Statement]].

> [!example]- Graceful Shutdown with Done
> ```go
> done := make(chan struct{})
> 
> func worker(tasks <-chan Task, results chan<- Result, done <-chan struct{}) {
>     defer wg.Done()
>     
>     for {
>         select {
>         case <-done:
>             return  // Exit immediately
>         case task, ok := <-tasks:
>             if !ok {
>                 return  // tasks closed
>             }
>             result := process(task)
>             
>             // Must check done when sending results too
>             select {
>             case results <- result:
>             case <-done:
>                 return
>             }
>         }
>     }
> }
> 
> // Two shutdown options:
> 
> // Option 1: Normal - wait for all tasks
> close(tasks)
> wg.Wait()
> 
> // Option 2: Early cancellation
> close(done)  // Stop workers immediately
> wg.Wait()
> ```

**Key insight:** The nested `select` when sending results prevents workers from blocking forever if the result receiver has also been cancelled via `done`.

## When to Use

**Good fit:**
- Processing batches of independent tasks
- API request handling with concurrency limits
- Job queue processing
- Any scenario where unbounded concurrency would exhaust resources (memory, file descriptors, database connections)

**Task duration consideration:**
- Best for short-lived tasks (ms to seconds) where goroutine overhead matters
- Long-running tasks: spawning all goroutines may be faster despite memory cost (10k × 100s tasks: worker pool = 27hrs, all goroutines = 100s for ~20MB)

**Not needed:**
- Small, bounded number of tasks (just spawn goroutines directly)
- Tasks that must run serially

## Gotcha: Task Dependencies Can Deadlock

**Critical assumption:** Worker pools require **independent tasks** - tasks that don't wait for other tasks' results.

**Deadlock scenario:**
If tasks depend on each other, all workers can become blocked waiting, with no free worker to process the tasks they need.

> [!warning]- Task Dependency Deadlock
> ```go
> // BAD: Tasks wait for each other's results
> taskResults := make(map[int]chan Result)
> 
> // Task A waits for Task B's result
> func processTaskA() {
>     result := <-taskResults[taskB]  // Worker 1 blocks here
>     // ... use result
> }
> 
> // Task B waits for Task A's result
> func processTaskB() {
>     result := <-taskResults[taskA]  // Worker 2 blocks here
>     // ... use result
> }
> 
> // With 10 workers and 10 interdependent tasks:
> // All workers block waiting for results
> // No free worker to produce those results
> // DEADLOCK
> ```

**Prevention:**
- Ensure tasks are truly independent (no inter-task communication)
- Use dependency graph resolution instead (topological sort, execute in order)
- Ensure workers > maximum dependency depth (if 5 tasks coordinate, need >5 workers)
- Add timeouts to detect stalls

## Complete Example

> [!example]- Full Worker Pool Implementation
> ```go
> package main
> 
> import (
>     "fmt"
>     "sync"
> )
> 
> type Task struct {
>     ID int
> }
> 
> type Result struct {
>     TaskID int
>     Value  int
> }
> 
> func main() {
>     // Channels can be buffered or unbuffered - both work
>     tasks := make(chan Task)
>     results := make(chan Result)
>     done := make(chan struct{})
>     
>     var wg sync.WaitGroup
>     
>     const MAX_WORKERS = 10
>     
>     // Start workers
>     for i := 0; i < MAX_WORKERS; i++ {
>         wg.Add(1)
>         go work(tasks, results, done, &wg)
>     }
>     
>     // Send tasks in separate goroutine
>     go func() {
>         for i := 0; i < 100; i++ {
>             tasks <- Task{ID: i}
>         }
>         close(tasks)  // Signal no more tasks
>     }()
>     
>     // Collect results
>     go func() {
>         wg.Wait()
>         close(results)  // Safe to close after all workers done
>     }()
>     
>     // Process results
>     for result := range results {
>         fmt.Printf("Task %d completed with value %d\n", result.TaskID, result.Value)
>     }
>     
>     fmt.Println("All workers done")
> }
> 
> func work(tasks <-chan Task, results chan<- Result, done <-chan struct{}, wg *sync.WaitGroup) {
>     defer wg.Done()
>     
>     for {
>         select {
>         case <-done:
>             return
>         case task, ok := <-tasks:
>             if !ok {
>                 return  // tasks channel closed
>             }
>             res := solve(task)
>             
>             select {
>             case results <- res:
>             case <-done:
>                 return
>             }
>         }
>     }
> }
> 
> func solve(task Task) Result {
>     // Simulate work
>     return Result{TaskID: task.ID, Value: task.ID * 2}
> }
> ```
