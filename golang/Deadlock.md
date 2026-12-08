# Deadlock

**What it is**: When all alive [[Goroutine|goroutines]] are blocked and cannot make progress

**Go's detection**: Runtime detects when all goroutines are stuck → `fatal error: all goroutines are asleep - deadlock!`

## Two Types of Deadlock

### 1. Lock-Based Deadlock
Circular wait on [[Locks|locks]] - G1 needs G2's lock, G2 needs G1's lock

### 2. Channel-Based Deadlock
All goroutines blocked on [[Channels]] with no sender/receiver to unblock them

## Channel Deadlock Examples

### Example 1: Single Goroutine Stuck

> [!example]- Single Goroutine Deadlock
> ```go
> func main() {
>     ch := make(chan int)
>     ch <- 42  // BLOCKS forever - no receiver exists
> }
> // Fatal error: all goroutines are asleep - deadlock!
> ```

**Why deadlock:** Only one goroutine (main), it's blocked sending, no one can receive.

### Example 2: All Goroutines Blocked

> [!example]- Multiple Goroutines Deadlock
> ```go
> func main() {
>     ch := make(chan int)
>     
>     go func() {
>         ch <- 42   // Blocks - no receiver
>     }()
>     
>     go func() {
>         ch <- 100  // Blocks - no receiver
>     }()
>     
>     // Main exits, both goroutines stuck - deadlock!
> }
> ```

**Why deadlock:** All alive goroutines are blocked on send, none can receive.

### Example 3: Goroutine Abandoned

> [!example]- Abandoned Goroutine Deadlock
> ```go
> func main() {
>     ch := make(chan int)
>     
>     go func() {
>         ch <- 42   // Sends successfully
>         ch <- 100  // BLOCKS - no receiver
>     }()
>     
>     value := <-ch  // Receives 42
>     fmt.Println(value)
>     // Main exits, goroutine stuck at second send - deadlock!
> }
> ```

**Why deadlock:** Main finishes, only spawned goroutine remains, it's blocked sending.

**Key insight:** "All goroutines" means all **alive/remaining** goroutines. If main exits and only blocked goroutines remain → deadlock.

## Lock-Based Deadlock Examples

### Classic Example (Two Mutexes)

> [!example]- Two Mutex Deadlock
> ```go
> var mu1, mu2 sync.Mutex
> 
> // Goroutine 1:
> mu1.Lock()
> mu2.Lock()  // BLOCKS if G2 has mu2
> // ... work ...
> mu2.Unlock()
> mu1.Unlock()
> 
> // Goroutine 2:
> mu2.Lock()
> mu1.Lock()  // BLOCKS if G1 has mu1
> // ... work ...
> mu1.Unlock()
> mu2.Unlock()
> ```

**Different lock order = potential deadlock**

## Self-Deadlock

> [!example]- Self-Deadlock Example
> ```go
> var mu sync.Mutex
> 
> func doWork() {
>     mu.Lock()
>     defer mu.Unlock()
>     helper()  // DEADLOCK: helper tries to lock again
> }
> 
> func helper() {
>     mu.Lock()    // Same goroutine, same mutex - BLOCKS FOREVER
>     defer mu.Unlock()
>     // ... work ...
> }
> ```

**Problem**: Go's `sync.Mutex` is NOT reentrant - same goroutine can't lock twice

**Solution**: Helper assumes lock held by caller (don't lock again)

> [!example]- Self-Deadlock Solution
> ```go
> func helper() {
>     // No Lock() - caller already holds mu
>     // ... work ...
> }
> ```

## The Deadlock Timeline

```
Time   G1 Action        G2 Action        State
----   ---------        ---------        -----
T1     mu1.Lock() ✓                      G1 has mu1
T2                      mu2.Lock() ✓     G2 has mu2
T3     mu2.Lock() ⏸️                      G1 blocks (G2 has mu2)
T4                      mu1.Lock() ⏸️     G2 blocks (G1 has mu1)
T5+    WAITING...       WAITING...       DEADLOCK!
```

**Result**: Neither goroutine can progress - circular dependency

## NOT Deadlock: Goroutine Sleeping/Computing

> [!example]- Sleeping Goroutine (Not Deadlock)
> ```go
> go func() {
>     time.Sleep(1 * time.Hour)  // Long sleep
> }()
> 
> fmt.Println("Main done")
> // Main exits, goroutine still sleeping - NOT a deadlock
> ```

**Why NOT deadlock:** Goroutine is sleeping (doing work), not blocked waiting for impossible event. Go only detects deadlock when **all** goroutines are blocked on synchronization primitives (channels, mutexes), not when they're computing or sleeping.

## The Solution: Consistent Lock Ordering

**Always acquire locks in the SAME order across all goroutines**

> [!example]- Consistent Lock Ordering Solution
> ```go
> // Both goroutines do this:
> mu1.Lock()  // Always lock mu1 first
> mu2.Lock()  // Then lock mu2
> // ... work ...
> mu2.Unlock()
> mu1.Unlock()
> ```

**Why it works**: No circular wait possible. If G1 gets mu1, G2 waits for mu1 (not the other way around).

**Tradeoff**: Requires programmer discipline - not enforced by compiler

## What defer Does NOT Fix

**Common misconception**: Using `defer` prevents deadlock

> [!example]- What Defer Does NOT Fix
> ```go
> mu1.Lock()
> defer mu1.Unlock()  // Schedules unlock at function exit
> mu2.Lock()          // DEADLOCK happens HERE (before unlock runs)
> defer mu2.Unlock()
> ```

**Reality**: 
- `defer` prevents forgetting to unlock (good!)
- `defer` does NOT change lock acquisition order
- Deadlock happens BEFORE reaching unlock

**What defer fixes**: Mutex left locked forever (different problem)

## Understanding Deadlock Detection and Prevention

Go's runtime detects deadlock by checking whether all alive (remaining) goroutines are stuck. This includes goroutines stuck on channels without a sender/receiver, or stuck on locks in a circular wait. However, goroutines that are sleeping or computing are not considered deadlocked because they're actively doing work, not blocked waiting for an impossible event.

The classic deadlock scenario involves a circular wait: Goroutine 1 needs Goroutine 2's resource, while Goroutine 2 needs Goroutine 1's resource. The timeline typically unfolds as follows: T1 sees G1 lock mu1, T2 sees G2 lock mu2, T3 sees G1 attempt mu2 but block (G2 holds it), and T4 sees G2 attempt mu1 but block (G1 holds it). Neither goroutine can progress, resulting in permanent blocking.

The solution requires consistent lock ordering across all goroutines. Always acquiring locks in the same order (for example, both goroutines doing mu1 → mu2) eliminates the possibility of circular waits. This discipline is the programmer's responsibility and not enforced by the compiler, making it easy to err in large codebases.

A common misconception is that `defer` fixes deadlock. While `defer` prevents forgetting to unlock (by executing at function exit even on panic), it doesn't prevent deadlock because the deadlock occurs during lock acquisition, before the unlock is reached. The `defer` statement doesn't change lock acquisition order.

Go's mutexes are non-reentrant, meaning the same goroutine cannot lock a mutex it already holds. This design choice maintains simplicity - a non-reentrant mutex uses a simple boolean flag, whereas reentrant mutexes require complex tracking of ownership and lock counts. Go's philosophy favors simplicity and explicitness, encouraging code restructuring over complex locking mechanisms.

## Limitations of Go's Deadlock Detection

Go's runtime performs a **simple check**: are all goroutines blocked? This is fast but limited.

**What Go detects:**
- All goroutines blocked → panic with deadlock error

**What Go CANNOT detect:**
- Partial deadlock (2 goroutines deadlocked out of 100 running)
- Only triggers when **every** goroutine is blocked

**Why this limitation exists:**
Detecting arbitrary deadlock cycles is equivalent to the halting problem - undecidable in general. Checking if any subset of goroutines forms a circular dependency is computationally intractable (NP-complete or harder).

**Example Go misses:**
```
100 goroutines running normally
+ 2 goroutines: G1 holds mu1, waits for mu2
                G2 holds mu2, waits for mu1
→ No panic! System has running goroutines
```

**Practical implication:** Go catches "complete system freeze" but not partial deadlocks. Use timeouts and monitoring.

## Prevention Strategies

### 1. Consistent Lock Ordering (Primary)
Always acquire locks in same order everywhere.

### 2. Lock Hierarchies
Assign levels to locks: always acquire lower-level locks first.

### 3. Avoid Multiple Locks
Use one [[Mutex]] for related data instead of multiple locks.

### 4. Use [[Channels]] Instead
Go's preferred approach for some patterns - but channels can also deadlock if misused (see channel deadlock examples above).

Deadlock can occur in any system with [[Locks]], including [[Go Scheduler]]'s global queue access, though Go's design minimizes this risk. [[Sysmon]] detects global deadlock situations in [[Goroutine]] systems. Deadlock differs from [[Race Conditions]] - the latter produces wrong results, while deadlock causes the system to freeze completely.

