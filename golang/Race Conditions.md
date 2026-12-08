# Race Conditions

**What it is**: Bug where multiple [[Goroutine|goroutines]] access shared data simultaneously, causing incorrect results

**Symptom**: Non-deterministic behavior - same program gives different results on different runs

## The Classic Example

Two [[Goroutine|goroutines]] incrementing shared counter:

> [!example]- Race Condition Example
> ```go
> var counter = 0
> 
> // Both goroutines do:
> counter++  // Looks like one operation, actually three!
> ```

**Why it breaks:**
`counter++` is NOT atomic - it's three steps:
1. **READ** - load counter value
2. **ADD** - increment in register
3. **WRITE** - store back to memory

## The Race Timeline

```
Time   G1 Action        G2 Action        counter value
----   ---------        ---------        -------------
0      READ (sees 0)                     0
1                       READ (sees 0)    0  ← RACE! Both read old value
2      ADD (0+1=1)                       0
3                       ADD (0+1=1)      0
4      WRITE 1                           1
5                       WRITE 1          1  ← Lost increment!
```

**Result**: counter = 1 (should be 2)

**Note**: Result is **1, not 0** - both writes complete, but both read the same old value first.

## Why It Happens

**Shared memory**: Counter lives in [[Heap]], accessible to all goroutines

**Non-atomic operations**: `counter++` is three separate CPU instructions

**Concurrent execution**: [[Go Scheduler]] can switch goroutines between any instruction

## Solutions

### 1. [[Mutex]] (Most Common)

> [!example]- Mutex Solution
> ```go
> var mu sync.Mutex
> mu.Lock()
> counter++
> mu.Unlock()
> ```

Forces sequential access - only one goroutine at a time.

### 2. [[Atomic Operations]]

> [!example]- Atomic Operation Solution
> ```go
> atomic.AddInt64(&counter, 1)
> ```

Single CPU instruction - no race possible.

### 3. [[Channels]] 🔵 (Go's Way)

> [!example]- Channel Solution
> ```go
> // Don't share memory - communicate instead
> ch <- 1  // Send increment to counter goroutine
> ```

## The Tradeoff

**Without protection:**
- Maximum parallelism
- Wrong results

**With protection:**
- Correct results
- Some serialization (goroutines wait)

**User insight**: "We will lose part of the parallelism" - but correctness matters more.

## Detection

**Go's race detector:**

> [!example]- Race Detector Usage
> ```bash
> go run -race program.go
> ```

Detects races at runtime, reports conflicting accesses.

## Detection with go test -race

**What it is**: Runtime tool that detects unsynchronized concurrent access during execution

**Usage:**

> [!example]- Race Detector Commands
> ```bash
> go run -race program.go
> go test -race
> ```

**Key characteristics:**
- Runtime detection only (not compile-time/static analysis)
- Not for production - significant overhead
- Only detects races that actually happen during execution

**Why runtime?** Race conditions depend on execution paths and timing - static analysis can't determine which code paths actually run concurrently.

## Understanding Race Detection

The race detector is a runtime tool, not a compile-time one. Race conditions depend on execution paths and timing, so static analysis cannot determine which branches or goroutines actually run concurrently. You must run the code to observe actual races.

The race detector is not suitable for production due to significant overhead. It causes 5-10x slower execution and 5-10x more memory usage. Use it only in development, testing, and CI/CD pipelines.

Race conditions occur when [[Goroutine|goroutines]] access shared data in [[Heap]] 🔵 without synchronization. Solutions include [[Mutex]] (most common), [[Atomic Operations]] (lock-free), or [[Channels]] 🔵 (Go's preferred pattern). [[Stack]] data is per-goroutine, so no races occur within a single goroutine's stack. [[Deadlock]] is a different problem (waiting forever vs wrong results). Detection happens at runtime because race conditions depend on [[Go Scheduler]]'s timing decisions.
