# Timeout Pattern

**What it is:** Channel pattern that limits wait time for operations using [[Select Statement]] and timers

**Purpose:** Prevent operations from blocking too long. Better to fail fast than wait indefinitely—even if operation will eventually complete, users shouldn't wait 10+ seconds.

## Basic Pattern

> [!example]- Basic Timeout
> ```go
> select {
> case v := <-ch:
>     process(v)
> case <-time.After(2 * time.Second):
>     handleTimeout()
> }
> ```

**How it works:** `time.After(duration)` returns channel that fires after duration. [[Select Statement]] picks whichever happens first. See [[time Package]] 🔵 for details on `time.After`, `time.NewTimer`, and related functions.

## Example Use Case: API Timeout

> [!example]- API Timeout Example
> ```go
> resultCh := make(chan Response)
> 
> go func() {
>     resultCh <- callAPI()  // Might take 100ms or 10 seconds
> }()
> 
> select {
> case resp := <-resultCh:
>     fmt.Println("Got response:", resp)
> case <-time.After(5 * time.Second):
>     fmt.Println("API too slow, giving up")
> }
> ```

## Gotcha 1: Memory Leak in Loops

Using `time.After` inside a loop creates a new timer on every iteration. Each timer starts an internal [[Goroutine]] that stays in memory until the timer fires. In tight loops or long-running iterations, thousands of timers can pile up, causing a memory leak even though timers eventually expire.

> [!example]- BAD: time.After in Loop
> ```go
> // Memory leak - creates new timer every iteration
> for {
>     select {
>     case msg := <-messages:
>         process(msg)
>     case <-time.After(1 * time.Minute):  // New timer EVERY loop!
>         log.Println("no messages for a minute")
>     }
> }
> ```

**Solution:** Use `time.NewTimer` once before the loop, then reuse it with `Reset()` after each iteration. This keeps only one timer goroutine alive.

> [!example]- GOOD: Reuse Timer with Reset
> ```go
> // Correct - single timer reused
> timer := time.NewTimer(1 * time.Minute)
> defer timer.Stop()
> 
> for {
>     select {
>     case msg := <-messages:
>         process(msg)
>         if !timer.Stop() {
>             <-timer.C  // Drain channel if already fired
>         }
>         timer.Reset(1 * time.Minute)
>     case <-timer.C:
>         log.Println("no messages for a minute")
>         timer.Reset(1 * time.Minute)
>     }
> }
> ```

## Gotcha 2: Long Timeouts Can't Be Cancelled

`time.After` creates a timer that runs for the full duration even if you no longer need it. If data arrives early and you exit the [[Select Statement]], the timer goroutine still runs until expiration. For short timeouts (seconds) this is negligible, but for long timeouts (minutes or hours) it wastes resources.

**Solution:** Use `time.NewTimer` with `defer timer.Stop()` so the timer can be cancelled when you're done with it.

> [!example]- Cancellable Long Timeout
> ```go
> func waitForData(ch chan Data) (Data, error) {
>     timer := time.NewTimer(10 * time.Minute)
>     defer timer.Stop()  // Cancel timer if data arrives early
>     
>     select {
>     case data := <-ch:
>         return data, nil  // Timer stopped via defer
>     case <-timer.C:
>         return Data{}, errors.New("timeout waiting for data")
>     }
> }
> ```

## Rule of Thumb

**Use `time.After`:** One-shot timeouts outside loops (simple, convenient)

**Use `time.NewTimer`:** Inside loops or when timeouts are long (efficient, cancellable)
