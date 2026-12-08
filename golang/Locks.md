# Locks

**What it is**: Mutual exclusion mechanism (Mutex) - only one thread can hold it at a time

**Purpose**: Prevent multiple workers (threads) from modifying shared data simultaneously (prevents corruption/race conditions)

**Important:** Go scheduler uses different synchronization for different queues:
- **Local queues**: Lock-free ([[Atomic Operations]]) - no traditional locks
- **Global queue**: Traditional lock (mutex)

## How Go Scheduler Uses Locks

### Where Traditional Locks Are Used

**Global queue ONLY** - not local queues

**Why:**
- Global accessed by ALL threads (high contention)
- Complex operations (batch add/remove)
- Traditional lock simpler to implement correctly
- Performance hit acceptable (global checked infrequently, ~every 61 iterations)

### Where Locks Are Stored

**For traditional locks (global queue):**
- Lock stored with the data structure in memory (heap)
- A few bytes tracking: "locked" or "unlocked" + "who owns it"

**For local queues:**
- No traditional locks stored
- Uses [[Atomic Operations]] instead (lock-free design)

### Local Queue Stealing (Lock-Free)

**Note:** Local queues use [[Atomic Operations]] (lock-free), NOT traditional locks.

**Why lock-free for local queues:**
- Usually accessed by owning thread only (no contention)
- Occasionally stolen from (rare contention)
- Atomic operations fast for this access pattern
- No waiting needed most of the time

> [!example]- Code Example
> ```text
> Thread B's scheduler: My local queue is empty, need work
> 
> 1. Pick random victim (Thread A)
> 
> 2. Read Thread A's queue atomically: [G1, G2, G3, G4]
>    Calculate half: 2 goroutines
> 
> 3. Copy [G3, G4] from Thread A's queue (atomic operation)
>    Remove [G3, G4] from Thread A's queue (atomic operation)
> 
> 4. Add [G3, G4] to Thread B's own queue (atomic operation)
> 
> 5. Thread B's queue now: [G3, G4]
>    Thread B pops G3 from its own queue
>    Starts executing G3
> 
> Critical sequence for avoiding deadlock:
> - Finish all operations on victim's queue FIRST
> - THEN add to own queue
> - This prevents circular wait if two threads steal from each other simultaneously
> ```

**Why stealing is expensive (even without traditional locks):**
Even with atomic operations (no traditional lock waiting), stealing is slower than local access because:
- Atomic operations have overhead (memory barriers, cache synchronization)
- Must coordinate with victim thread's concurrent operations
- Cache coherency protocols ensure consistency across [[CPU Core|cores]]

### Global Queue (Traditional Lock)

Global queue uses traditional locks (mutex), unlike local queues:

> [!example]- Code Example
> ```text
> Global queue: [G10, G11, G12]
> Global lock: shared by all threads
> 
> Any thread accessing global:
> 1. Lock global lock (wait if another thread has it)
> 2. Read/write queue
> 3. Unlock
> 
> Why traditional lock needed:
> - ALL threads access it (high contention)
> - Complex batch operations
> - Simpler to implement correctly with traditional lock
> - Performance hit acceptable (checked infrequently, ~every 61 iterations)
> ```

**Can't deadlock:** Only ONE lock (the global lock). Deadlock requires holding multiple locks simultaneously. Thread either has global lock or waits for it - no circular dependency possible.

## Deadlock: Possible in Go, But Not During Stealing

**Deadlock** = threads wait forever for each other

### Why Stealing Doesn't Deadlock

Even if two threads steal from each other simultaneously:

> [!example]- Code Example
> ```text
> Thread 1: Stealing from Thread 2's queue
> Thread 2: Stealing from Thread 1's queue (simultaneously!)
> 
> Thread 1:
> 1. Read from Thread 2's queue (atomic)
> 2. Remove from Thread 2's queue (atomic)
> 3. Add to own queue (atomic) ← Doesn't need Thread 1's queue locked
> 
> Thread 2:
> 1. Read from Thread 1's queue (atomic)
> 2. Remove from Thread 1's queue (atomic)
> 3. Add to own queue (atomic) ← Doesn't need Thread 2's queue locked
> 
> No circular wait → no deadlock
> ```

**Key:** Operations on victim complete BEFORE adding to own queue.

### Where Deadlock CAN Happen in Go

In your own code with multiple locks:

> [!example]- Code Example
> ```go
> var mu1, mu2 sync.Mutex
> 
> // Goroutine 1:
> mu1.Lock()
> mu2.Lock()  // Blocks if G2 has mu2
> mu2.Unlock()
> mu1.Unlock()
> 
> // Goroutine 2:
> mu2.Lock()
> mu1.Lock()  // Blocks if G1 has mu1
> mu1.Unlock()
> mu2.Unlock()
> 
> // DEADLOCK: G1 waits for mu2, G2 waits for mu1
> ```

**Prevention:** Always acquire locks in same order.

## Key Concept

**The lock doesn't belong to threads.** It's a separate object that threads fight over:
- Thread gets lock → can access protected data
- Thread releases lock → others can get it
- Thread tries to get locked lock → waits

Locks are used throughout concurrent systems: [[Go Scheduler]] uses them for global queue, [[Work Stealing]] coordinates with them, and [[Mutex]] is Go's user-level implementation. [[Deadlock]] happens when locks create circular wait, while [[Atomic Operations]] provide lock-free alternatives. [[Race Conditions]] are the problem both locks and [[Mutex]] solve. [[OS Thread|OS threads]] and [[Goroutine|goroutines]] both use locks when accessing shared data.

