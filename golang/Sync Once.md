# sync.Once

**What it is:** Synchronization primitive from the [[Sync Package]] that guarantees a function runs exactly once, even when called from multiple [[Goroutine|goroutines]] concurrently

## The API

Single method: `Do(func())`

The first [[Goroutine]] to reach it wins and runs the function. Other goroutines block until the function completes, then skip execution. Thread-safe by design.

> [!example]- Basic Usage - Lazy Initialization
> ```go
> var (
>     db   *Database
>     once sync.Once
> )
> 
> func getDB() *Database {
>     once.Do(func() {
>         db = connectToDatabase() // Expensive operation, runs exactly once
>     })
>     return db
> }
> ```
> 
> Even with 1000 concurrent calls to `getDB()`, `connectToDatabase()` runs exactly once. All other [[Goroutine|goroutines]] wait for the first one to complete, then return immediately without executing the function.

## Critical Gotchas

### Panic Behavior - Once Stays "Done"

If the function panics, `sync.Once` STILL considers it "done" - the function will never run again:

> [!example]- Panic Marks Once as Complete
> ```go
> var once sync.Once
> 
> once.Do(func() {
>     panic("oops!")  // First call panics
> })
> 
> // Later in recovery code...
> once.Do(func() {
>     fmt.Println("Recovery attempt") // NEVER runs - once is already "done"
> })
> ```

No retry mechanism exists. If initialization might fail, handle errors explicitly rather than relying on panics.

### Cannot Reset

Once it's done, it's done forever. No way to "reset" a `sync.Once`. If you need to reinitialize, you must track state manually with a [[Mutex]] or use a fresh `sync.Once` instance.

### Same Once, Different Functions

Only the first function ever runs:

> [!example]- First Function Wins
> ```go
> var once sync.Once
> 
> once.Do(func() { fmt.Println("First") })   // Runs: prints "First"
> once.Do(func() { fmt.Println("Second") })  // Skipped (once already "done")
> 
> // Output: "First"
> // "Second" never prints
> ```

The `Once` doesn't care what function you pass - it only tracks "has Do() been called before?" not "which function was called."

### Naming Antipattern

Function names should reflect once-only semantics:

> [!example]- Good vs Bad Naming
> ```go
> // ❌ BAD - name implies it can run multiple times
> func resetConfig() {
>     once.Do(func() {
>         config = loadConfig()
>     })
> }
> 
> // ✅ GOOD - name reflects once-only behavior
> func initConfig() {
>     once.Do(func() {
>         config = loadConfig()
>     })
> }
> ```

Names like `reset`, `update`, or `refresh` mislead readers. Use `init`, `setup`, or `initialize` to communicate one-time execution.

### Error Handling Gotcha - CRITICAL

Most dangerous mistake: using local error variables that get reset on subsequent calls.

> [!example]- Error Handling - Wrong vs Right
> ```go
> // ❌ BAD - local err variable
> var once sync.Once
> 
> func initDB() error {
>     var err error  // Local variable - reset to nil every call!
>     once.Do(func() {
>         db, err = connectToDB()
>     })
>     return err
> }
> 
> // First call fails: returns "connection failed" error
> // Second call: err starts as nil, Do() skips, returns nil!
> // Caller thinks success but db is still nil → PANIC on use
> ```
>
> ```go
> // ✅ GOOD - package-level err storage
> var (
>     once sync.Once
>     db   *DB
>     err  error  // Package-level - persists across calls
> )
> 
> func initDB() error {
>     once.Do(func() {
>         db, err = connectToDB()
>     })
>     return err  // Returns stored error from first call
> }
> 
> // If first call fails, ALL subsequent calls return that same error
> ```

Store the error at package-level alongside the `sync.Once` so it persists. This ensures callers see the actual initialization result rather than a misleading nil.

## Zero Value Usability

`sync.Once` follows the [[Zero Value Pattern]] - it's usable immediately without initialization:

> [!example]- Zero Value Ready to Use
> ```go
> var once sync.Once  // Ready to use immediately, no make() needed
> once.Do(func() { 
>     fmt.Println("Works!") 
> })
> ```

No constructor or `make()` call required. Like other [[Sync Package]] primitives ([[Mutex]], [[sync.WaitGroup]]), the zero value is ready to use.

## Common Use Cases

**Lazy initialization** - Defer expensive setup until first use (database connections, config loading, cache initialization). Avoids startup cost if feature never used.

**Singleton pattern** - Ensure only one instance exists across entire program. Common for loggers, connection pools, or configuration objects.

**One-time setup** - Register handlers, initialize global state, start background workers exactly once. Prevents duplicate registration errors.

**Start background workers** - Launch monitoring [[Goroutine|goroutines]] or cleanup workers exactly once, even if multiple components request initialization.

## How It Works

Internally uses atomic operations and a [[Mutex]]. The implementation maintains a flag indicating whether `Do()` has completed. The first caller atomically sets the flag, acquires the lock, runs the function, then releases the lock. Subsequent callers see the flag is already set and return immediately without acquiring the lock. This makes subsequent calls very fast (just an atomic read) while guaranteeing exactly-once execution even under heavy concurrent access.

Part of the [[Sync Package]] alongside [[Mutex]], [[RWMutex]], and [[sync.WaitGroup]].

## When NOT to Use

**Need to run multiple times** → Use a regular function. `sync.Once` is specifically for one-time operations.

**Need to reset/reinitialize** → Track state manually with a [[Mutex]] instead. `sync.Once` provides no reset mechanism.

**Different initialization per call** → Wrong tool. `sync.Once` runs one function once, period.

**Simple non-concurrent setup** → Just call the function directly in `main()` or `init()`. No concurrency means no need for `sync.Once`.
