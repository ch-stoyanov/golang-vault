# Defer

**What it is:** Go keyword that schedules a function call to execute after the surrounding function returns (normal return, panic, or runtime error)

## Key Behaviors

### Execution Timing

Deferred calls execute when the **function exits** (not loop iteration, not block scope). This includes all exit paths:
- Normal return
- Panic
- Runtime error (nil pointer dereference, index out of bounds, etc.)

The defer statement activates at function boundaries, ensuring cleanup code runs regardless of how the function exits.

### LIFO Order

Last deferred call executes first (stack behavior):

> [!example]- LIFO Execution Order
> ```go
> func example() {
>     defer fmt.Println("1")
>     defer fmt.Println("2")
>     defer fmt.Println("3")
> }
> // Output: 3, 2, 1
> ```

Each defer statement pushes onto a stack, and when the function returns, the stack unwinds in reverse order.

### Arguments Evaluated Immediately

Arguments to deferred functions are captured at the moment the defer statement executes, not when the deferred function runs:

> [!example]- Immediate vs Closure Capture
> ```go
> func immediate() {
>     i := 0
>     defer fmt.Println(i)  // ❌ Prints 0 (captured now)
>     i = 5
> }
> 
> func closure() {
>     i := 0
>     defer func() { fmt.Println(i) }()  // ✅ Prints 5 (closure)
>     i = 5
> }
> ```

The immediate evaluation captures `i` as 0 when the defer statement executes. Using a closure captures the variable reference instead, allowing the deferred function to see the final value.

### Can Modify Named Return Values

Deferred functions can access and modify named return values because they execute after the return statement evaluates but before the function actually returns:

> [!example]- Modifying Named Returns
> ```go
> func example() (result int) {
>     defer func() { result++ }()
>     return 5
> }  // Returns 6, not 5
> ```

The return statement sets `result = 5`, then the deferred function increments it to 6 before the function returns.

## Common Use Cases

### 1. Resource Cleanup

Guarantee cleanup of files, database connections, and network resources regardless of return path:

> [!example]- File Cleanup Pattern
> ```go
> func processFile(path string) error {
>     f, err := os.Open(path)
>     if err != nil {
>         return err
>     }
>     defer f.Close()  // Runs on any return path
>     
>     // Multiple return paths - defer guarantees cleanup
>     if condition {
>         return earlyError
>     }
>     return processData(f)
> }
> ```

### 2. Mutex Unlocking

Guarantee [[Mutex]] release even if panic occurs. This prevents deadlock by ensuring the lock is always released:

> [!example]- Mutex Pattern
> ```go
> func (s *SafeCounter) Inc() {
>     s.mu.Lock()
>     defer s.mu.Unlock()
>     // If panic occurs here, unlock still runs
>     s.count++
> }
> ```

Without defer, a panic in the protected section would leave the mutex locked forever, causing all future Lock() calls to block indefinitely.

### 3. Channel Closing

Signal completion in [[Channels]] patterns by closing channels after work completes:

> [!example]- Channel Closing Pattern
> ```go
> func producer(ch chan int) {
>     defer close(ch)  // Signal "no more values"
>     for i := 0; i < 10; i++ {
>         ch <- i
>     }
> }
> ```

### 4. Panic Recovery

Prevent crash by recovering from panics. Recovery only works inside deferred functions:

> [!example]- Panic Recovery Pattern
> ```go
> func safeOperation() {
>     defer func() {
>         if r := recover(); r != nil {
>             log.Printf("Recovered from panic: %v", r)
>         }
>     }()
>     riskyOperation()  // If this panics, recover catches it
> }
> ```

### 5. Timing and Profiling

Measure function duration by capturing start time immediately and computing duration at function exit:

> [!example]- Timing Pattern
> ```go
> func slowOperation() {
>     start := time.Now()
>     defer func() {
>         log.Printf("Duration: %v", time.Since(start))
>     }()
>     // ... work ...
> }
> ```

## Gotchas

### 1. Defer in Loops (Most Common Bug)

The most frequent defer mistake: accumulating deferred calls in a loop. Defer executes at function exit, not loop iteration end, causing resource leaks:

> [!example]- Loop Defer Bug
> ```go
> // ❌ BAD - leaks file handles until function returns
> func processFiles(paths []string) {
>     for _, path := range paths {
>         f, _ := os.Open(path)
>         defer f.Close()  // All files stay open until HERE
>     }
> }  // All f.Close() execute at function exit
> 
> // ✅ GOOD - use helper function
> func processFiles(paths []string) {
>     for _, path := range paths {
>         processFile(path)  // Each iteration closes its file
>     }
> }
> 
> func processFile(path string) {
>     f, _ := os.Open(path)
>     defer f.Close()  // Closes when processFile returns
>     // ... process file ...
> }
> ```

**Why it happens:** Each defer statement pushes onto the function's defer stack. In the bad example, processing 1000 files means 1000 open file handles accumulating until processFiles returns, potentially exhausting system resources.

### 2. Arguments Evaluated Immediately

A common source of confusion when variables are captured by value instead of by reference:

> [!example]- Immediate Evaluation Confusion
> ```go
> func logAtExit(x int) {
>     defer log.Println("Value:", x)  // ❌ Captures x NOW
>     x = 99
> }  // Prints "Value: 0" if x started at 0
> 
> func logAtExitClosure(x int) {
>     defer func() { log.Println("Value:", x) }()  // ✅ Captures at return
>     x = 99
> }  // Prints "Value: 99"
> ```

### 3. Nil Function Panics at Execution Time

Deferring a nil function doesn't panic immediately - it panics when the function tries to return:

> [!example]- Nil Function Defer
> ```go
> var cleanup func()
> defer cleanup()  // ✅ No error here
> // ... function body ...
> return  // ❌ PANIC: "nil function call"
> ```

The defer statement succeeds, but when the function returns and tries to execute the deferred call, it discovers the function is nil.

### 4. Defer Runs Even on Panic

Deferred functions execute during stack unwinding, guaranteeing cleanup even when panics occur:

> [!example]- Defer During Panic
> ```go
> func example() {
>     defer fmt.Println("cleanup")  // ✅ Runs despite panic
>     panic("boom")
> }
> // Output: cleanup, then panic propagates
> ```

This behavior makes defer essential for resource cleanup - files close and [[Mutex|mutexes]] unlock even during abnormal termination.

### 5. Named Return Value Modification

Deferred functions can wrap or modify errors in named return values, a powerful pattern for adding context:

> [!example]- Error Wrapping Pattern
> ```go
> func operation() (err error) {
>     defer func() {
>         if err != nil {
>             err = fmt.Errorf("operation failed: %w", err)
>         }
>     }()
>     return riskyCall()
> }
> ```

### 6. Return Value Evaluation Order

Understanding when return values are set versus when defer executes prevents confusion:

> [!example]- Return Evaluation Order
> ```go
> func unnamed() int {
>     x := 5
>     defer func() { x++ }()
>     return x  // Returns 5 - return value computed before defer
> }
> 
> func named() (x int) {
>     x = 5
>     defer func() { x++ }()
>     return  // Returns 6 - defer modifies named return
> }
> ```

In the unnamed case, `return x` evaluates to 5 and stores it as the return value before defer runs. In the named case, `return` uses the current value of the named variable `x` at function exit, which is 6 after the defer increments it.

## Performance

Defer has small overhead (approximately 50ns per defer call).

**When it matters:**
- Hot path code (inner loops, high-frequency functions called millions of times per second)
- Proven bottleneck via profiling

**When it doesn't matter:**
- 99% of code - negligible compared to I/O, network, business logic
- Use defer for readability and safety unless profiling proves it's a bottleneck

> [!example]- Performance Considerations
> ```go
> // Hot path - inline if profiling shows defer is bottleneck
> func fastPath() int {
>     mu.Lock()
>     result := criticalOperation()
>     mu.Unlock()
>     return result
> }
> 
> // Normal code - use defer for safety
> func normalPath() error {
>     mu.Lock()
>     defer mu.Unlock()
>     // ... complex logic with multiple return paths ...
> }
> ```

**Interview tip:** "I'd profile first - defer improves safety and readability. Premature optimization causes bugs."

## Most Important Concepts

The three most critical defer concepts for interviews and production code:

1. **Defer in loops** - The most common bug. Each defer accumulates on the function's stack, not the loop iteration. Extract loop bodies into helper functions to ensure timely resource cleanup.

2. **Arguments evaluated immediately** - Arguments capture at defer statement execution, not at deferred function execution. Use closures to capture variables by reference when you need the final value.

3. **LIFO order** - Last defer executes first. Understanding stack behavior prevents confusion when multiple defers interact, such as opening multiple resources that must close in reverse order.
