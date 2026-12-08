# Loop Variable Capture

> **Note:** Go 1.22+ fixes this automatically - loop variables are now per-iteration by default. This remains important for understanding older code and pre-1.22 Go versions.

**What it is:** Common bug where goroutines or closures capture loop variable reference instead of value, causing all to see the final value

## The Problem

In Go versions before 1.22, loop variables have function scope and are reused across iterations. When [[Goroutine|goroutines]] or closures capture these variables, they capture the reference to the shared variable, not a copy of its value.

> [!example]- Classic Bug with Goroutines
> ```go
> // Go <1.22: prints "5 5 5 5 5" (or unpredictable mix)
> // Go 1.22+: prints "0 1 2 3 4" (in some order)
> func main() {
>     var wg sync.WaitGroup
>     for i := 0; i < 5; i++ {
>         wg.Add(1)
>         go func() {
>             defer wg.Done()
>             fmt.Println(i)  // ❌ All goroutines share same i variable
>         }()
>     }
>     wg.Wait()
> }
> ```

**Why this happens:** All five [[Goroutine|goroutines]] hold a reference to the same `i` variable. The Go scheduler determines when each goroutine runs. By the time they execute, the loop has typically finished and `i` equals 5. Sometimes you'll see mixed values like "5 5 3 5 4" if some goroutines run during loop execution.

The loop variable `i` lives in a single memory location that gets updated each iteration. Every closure captures the address of that location, not the value stored there at the moment of capture.

## The Solutions

### Solution 1: Pass as Argument (Recommended)

Pass the loop variable as a function argument to create a per-goroutine copy:

> [!example]- Pass Loop Variable as Argument
> ```go
> func main() {
>     var wg sync.WaitGroup
>     for i := 0; i < 5; i++ {
>         wg.Add(1)
>         go func(id int) {  // ✅ id is a new variable
>             defer wg.Done()
>             fmt.Println(id)
>         }(i)  // Pass current value
>     }
>     wg.Wait()
> }
> ```

Function parameters create new variables in the function's scope. When you call `func(id int)` with argument `i`, Go copies the current value of `i` into parameter `id`. Each goroutine gets its own `id` variable with the correct value from that iteration.

**Why this is recommended:** Explicit data flow makes code easier to understand. The parameter clearly indicates the closure depends on external data. This pattern works for [[Goroutine|goroutines]], [[defer]], and any closure.

### Solution 2: Shadow Variable (Pre-1.22 Pattern)

Create a new variable inside the loop body to shadow the loop variable:

> [!example]- Shadow Variable Pattern
> ```go
> func main() {
>     var wg sync.WaitGroup
>     for i := 0; i < 5; i++ {
>         i := i  // ✅ Creates new i in loop body scope
>         wg.Add(1)
>         go func() {
>             defer wg.Done()
>             fmt.Println(i)  // Captures the inner i
>         }()
>     }
>     wg.Wait()
> }
> ```

The declaration `i := i` creates a new variable named `i` in the loop body's scope, separate from the loop variable. The right-hand `i` reads from the loop variable, and the left-hand `i` declares a new variable initialized with that value. Each iteration creates a fresh variable that gets captured by the closure.

**Historical note:** This pattern was standard practice before Go 1.22. Modern Go code can rely on automatic per-iteration semantics instead.

### Solution 3: Go 1.22+ Automatic Fix

Go 1.22 changed loop variable semantics. Each iteration now creates a new variable automatically:

> [!example]- Go 1.22+ Behavior
> ```go
> // Go 1.22+: works correctly without manual fixes
> func main() {
>     var wg sync.WaitGroup
>     for i := 0; i < 5; i++ {
>         wg.Add(1)
>         go func() {
>             defer wg.Done()
>             fmt.Println(i)  // ✅ Each iteration has its own i
>         }()
>     }
>     wg.Wait()
> }
> ```

**Breaking change with backward compatibility:** Go 1.22+ uses per-iteration semantics by default. Code targeting older Go versions via `go.mod` (e.g., `go 1.21`) maintains the old behavior for compatibility. This ensures existing codebases don't break when upgrading the Go toolchain.

**Best practice:** Still pass as argument for clarity, especially in codebases supporting pre-1.22 Go versions.

## Why This Happens

### Loop Variable Scope (Pre-1.22)

In Go versions before 1.22, the loop variable has function scope, not loop-body scope:

> [!example]- Single Variable Reused
> ```go
> for i := 0; i < 3; i++ {
>     // In Go <1.22: same i variable, value changes
>     // In Go 1.22+: new i variable each iteration
>     fmt.Printf("Address: %p, Value: %d\n", &i, i)
> }
> // Pre-1.22: three iterations, same address
> // 1.22+: three iterations, three different addresses
> ```

### Closures Capture by Reference

Closures capture variables by reference, not by value. When a closure references `i`, it captures a pointer to `i`'s memory location, not a snapshot of `i`'s current value.

> [!example]- Closure Capture Semantics
> ```go
> func captureByReference() {
>     x := 1
>     f := func() { fmt.Println(x) }  // Captures &x, not value
>     x = 2
>     f()  // Prints 2, not 1
> }
> ```

### Goroutines Execute Later

[[Goroutine|Goroutines]] created with `go func()` don't execute immediately. The Go scheduler determines when they run based on [[Go Scheduler]] state, [[GOMAXPROCS]] settings, and available [[OS Thread|OS threads]].

> [!example]- Delayed Execution
> ```go
> for i := 0; i < 3; i++ {
>     go func() { fmt.Println(i) }()
>     // Loop continues before goroutine executes
> }
> // Main goroutine finishes loop (i == 3)
> // Then scheduler runs the three goroutines
> ```

This creates a [[Race Conditions|race condition]]: the loop races against goroutine execution. Depending on when the [[Go Scheduler]] activates each goroutine, they might see various values of `i` during loop execution, or they might all see the final value after loop completion.

**Most common outcome:** All goroutines execute after the loop finishes, so they all see the final value. Sometimes a few execute during the loop and print intermediate values.

## Not Just Goroutines

Loop variable capture affects any closure or delayed execution, not just [[Goroutine|goroutines]].

### Defer in Loops

Using [[defer]] inside loops creates the same problem because deferred functions execute at function exit, not loop iteration:

> [!example]- Defer Loop Capture Bug
> ```go
> func deferLoop() {
>     for i := 0; i < 3; i++ {
>         defer func() {
>             fmt.Println(i)  // ❌ All defers see final value
>         }()
>     }
> }  // Prints: 3, 3, 3 (LIFO order)
> 
> func deferLoopFixed() {
>     for i := 0; i < 3; i++ {
>         i := i  // ✅ Shadow variable
>         defer func() {
>             fmt.Println(i)
>         }()
>     }
> }  // Prints: 2, 1, 0 (LIFO order, correct values)
> ```

Each [[defer]] statement schedules a closure for function exit. By the time the function returns and defers execute, the loop has completed and all closures reference the same `i` variable with its final value. The [[defer]] documentation notes this as a common gotcha.

### Event Handlers and Callbacks

Any callback system can trigger this bug:

> [!example]- Event Handler Bug
> ```go
> buttons := []Button{{ID: 1}, {ID: 2}, {ID: 3}}
> 
> // ❌ All buttons print ID 3
> for _, btn := range buttons {
>     btn.OnClick(func() {
>         fmt.Println(btn.ID)  // Captures &btn reference
>     })
> }
> 
> // ✅ Each button prints correct ID
> for _, btn := range buttons {
>     btn := btn  // Shadow variable
>     btn.OnClick(func() {
>         fmt.Println(btn.ID)
>     })
> }
> ```

### Time.AfterFunc

Scheduling delayed function execution with timers suffers from the same issue:

> [!example]- Timer Callback Bug
> ```go
> for i := 0; i < 3; i++ {
>     time.AfterFunc(1*time.Second, func() {
>         fmt.Println(i)  // ❌ All print 3
>     })
> }
> ```

The timer callbacks execute one second later, long after the loop completes. All three callbacks share the same `i` variable.

## Practical Context

This bug commonly appears when using [[sync.WaitGroup]] for parallel work coordination. The combination of a loop spawning [[Goroutine|goroutines]] with WaitGroup synchronization creates the perfect conditions for loop variable capture.

> [!example]- Real-World Scenario
> ```go
> // Processing multiple URLs concurrently
> func fetchAll(urls []string) []Result {
>     var wg sync.WaitGroup
>     results := make([]Result, len(urls))
>     
>     for i, url := range urls {
>         wg.Add(1)
>         go func(index int, u string) {  // ✅ Pass both as arguments
>             defer wg.Done()
>             results[index] = fetch(u)
>         }(i, url)  // Avoid capturing i and url
>     }
>     
>     wg.Wait()
>     return results
> }
> ```

**Both loop variables affected:** In a `for i, url := range urls` loop, both `i` and `url` are loop variables subject to capture. Pass both as function arguments to avoid the bug.

## Detection and Prevention

**Go vet detection:** The `go vet` tool detects some loop variable capture bugs in Go versions before 1.22. Run `go vet ./...` to catch obvious cases.

**Compiler warnings:** Go 1.22+ warns about potentially problematic code when building with old `go.mod` version directives.

**Best practices:**
1. Pass loop variables as function arguments (works across all Go versions)
2. Upgrade to Go 1.22+ for automatic per-iteration semantics
3. Use `go vet` to catch bugs in pre-1.22 code
4. Test concurrent code thoroughly - race detector (`go test -race`) helps catch timing issues but won't directly identify this bug

**Testing limitation:** The [[Race Conditions|race detector]] (`go test -race`) detects concurrent memory access but won't catch loop variable capture itself. The bug doesn't involve concurrent writes to the same memory - it involves multiple readers seeing unexpected values due to timing.
