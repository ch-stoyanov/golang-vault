# Mutex

**What it is**: Tiny piece of shared memory (flag) that enforces sequential access to shared data across [[Goroutine|goroutines]]

**Lives in**: [[Heap]] at specific memory address

**Structure**: Just a boolean flag (locked/unlocked) + atomic operations

## The Problem It Solves

See [[Race Conditions]] - when two [[Goroutine|goroutines]] access shared data simultaneously.

**Example without mutex:**

> [!example]- Race Condition Without Mutex
> ```go
> var counter = 0
> 
> // Goroutine 1 and 2 both do:
> counter++  // Three steps: READ, ADD, WRITE (NOT atomic!)
> ```

**What goes wrong:**
```
Time   G1 Action        G2 Action        counter value
----   ---------        ---------        -------------
0      READ (sees 0)                     0
1                       READ (sees 0)    0  ← Both read old value!
2      ADD (0+1=1)                       0
3                       ADD (0+1=1)      0
4      WRITE 1                           1
5                       WRITE 1          1  ← Lost increment! Should be 2
```

Result: **1 instead of 2** (NOT 0 - both goroutines completed their writes)

## How Mutex Works

> [!example]- Mutex Protecting Counter
> ```go
> var counter = 0
> var mu sync.Mutex
> 
> // Goroutine 1:
> mu.Lock()    // Get lock or WAIT if taken
> counter++    // Protected section
> mu.Unlock()  // Release lock, wake waiting goroutines
> 
> // Goroutine 2:
> mu.Lock()    // BLOCKS here if G1 has lock
> counter++
> mu.Unlock()
> ```

**Key behavior:**
- `mu.Lock()` - Try to get lock. If already taken, **goroutine blocks/sleeps** (waits)
- `mu.Unlock()` - Release lock, wake up waiting goroutines
- Forces sequential access to protected section

## Common Patterns

### Pattern 1: Protecting a Counter

> [!example]- SafeCounter with Mutex
> ```go
> type SafeCounter struct {
> 	mu    sync.Mutex
> 	count int
> }
> 
> func (c *SafeCounter) Inc() {
> 	c.mu.Lock()
> 	defer c.mu.Unlock()  // Runs at function exit
> 	c.count++
> }
> 
> func (c *SafeCounter) Value() int {
> 	c.mu.Lock()
> 	defer c.mu.Unlock()  // Even reads need locking!
> 	return c.count
> }
> ```

**Key points:**
- **Struct encapsulation**: `mu` and `count` kept together, clear ownership
- **`defer` for unlock**: Runs at function exit, even if function panics - prevents deadlock
- **Reads need locking too**: Prevent reading during writes (race condition)

### Pattern 2: Protecting a Map

> [!example]- SafeMap with Mutex
> ```go
> type SafeMap struct {
> 	mu   sync.Mutex
> 	data map[string]int
> }
> 
> func (m *SafeMap) Set(key string, value int) {
> 	m.mu.Lock()
> 	defer m.mu.Unlock()
> 	m.data[key] = value
> }
> 
> func (m *SafeMap) Get(key string) int {
> 	m.mu.Lock()
> 	defer m.mu.Unlock()
> 	return m.data[key]
> }
> ```

**Key points:**
- **Go maps are NOT thread-safe**: Crash on concurrent access (not just wrong results)
- **Both reads and writes need locking**: Prevent read-write overlap
- **Maps have complex internals**: Hash tables, resizing, pointer updates - concurrent access causes panic

### Pattern 3: Protecting Multiple Related Fields

> [!example]- BankAccount with Multiple Protected Fields
> ```go
> type BankAccount struct {
> 	mu               sync.Mutex
> 	balance          int
> 	transactionCount int
> }
> 
> func (a *BankAccount) Deposit(amount int) {
> 	a.mu.Lock()
> 	defer a.mu.Unlock()
> 	a.balance += amount
> 	a.transactionCount++
> }
> 
> func (a *BankAccount) Info() (int, int) {
> 	a.mu.Lock()
> 	defer a.mu.Unlock()
> 	return a.balance, a.transactionCount
> }
> ```

**Key points:**
- **Related fields use ONE mutex**: balance and transactionCount must stay in sync
- **Problem with separate mutexes**: fields can be read between updates (inconsistent state)
- **Atomic updates**: one lock ensures no reads in between

### Pattern 4: RWMutex (Read-Write Mutex)

> [!example]- Cache with RWMutex
> ```go
> type Cache struct {
> 	mu   sync.RWMutex
> 	data map[string]string
> }
> 
> func (c *Cache) Get(key string) string {
> 	c.mu.RLock()         // Multiple readers can hold this simultaneously
> 	defer c.mu.RUnlock()
> 	return c.data[key]
> }
> 
> func (c *Cache) Set(key, value string) {
> 	c.mu.Lock()          // Exclusive - blocks all readers and writers
> 	defer c.mu.Unlock()
> 	c.data[key] = value
> }
> ```

**Key points:**
- **Multiple readers simultaneously**: RLock() allows concurrent reads
- **Lock() is exclusive**: Blocks all RLock() and Lock() calls
- **When to use**: Read-heavy workloads (many reads, few writes)
- **When NOT to use**: Frequent writes or very short critical sections (overhead not worth it)

## What Mutex Is NOT

**Not compiler-generated** - programmer writes explicitly:

> [!example]- Manual Mutex Declaration
> ```go
> var mu sync.Mutex  // ← You declare it
> mu.Lock()          // ← You call it
> ```

Compiler doesn't auto-insert locks. You must protect shared data yourself.

## The Tradeoff

| Without Mutex | With Mutex |
|---------------|------------|
| Max parallelism | Forced sequential access |
| Wrong results ([[Race Conditions]]) | Correct results |
| Both goroutines run simultaneously | One runs, other waits |

**User realization**: "If we could force G1 to finish, then it will be okay but we will lose part of the parallelism"

**In practice**: Correctness > tiny parallelism loss. Better to wait microseconds than get wrong results.

## Why Two Goroutines Can Access Same Counter

**Question**: "How can 2 goroutines increase the same counter?"

**Answer**: Counter lives in [[Heap]] (shared memory), not [[Stack]] (per-goroutine private memory).

Both goroutines can read/write the same memory address.

## Understanding Mutex Mechanics and Behavior

The counter lives in [[Heap]] (shared memory) rather than [[Stack]] (per-goroutine private memory), which allows both goroutines to access the same memory location. In a race condition, the result can be 1 (lost increment), not 0, because both writes complete but both goroutines read the old value first.

The mutex itself is a tiny piece of shared memory (a flag indicating locked or unlocked) that lives in [[Heap]] 🔵 at a specific address. It's essentially a boolean with atomic operations. Programmers write `mu.Lock()` explicitly - the compiler doesn't auto-insert locks. You must protect shared data yourself.

A mutex can be inside a struct (best practice), a global variable (works), or a local variable (doesn't work). Local creates a new mutex each call, providing no shared protection. Struct encapsulation offers clear ownership and enables multiple instances.

Forgetting `Unlock()` causes deadlock because the mutex stays locked forever and the next Lock() call blocks forever. Use `defer` to prevent this. The `defer` statement schedules unlock at function exit, running after the return statement and even if the function panics, providing cleaner and safer code than manual unlock.

Go maps crash on concurrent access rather than producing wrong results. Maps have complex internals (hash tables, resizing, pointer updates), and Go's philosophy is to fail fast and obviously rather than allowing silent corruption. It's better to crash during development than corrupt data in production.

Reads need locking too, not just writes. Reading during a write causes "concurrent map read and write" panic, preventing overlapping access to map internals during resize or updates. The tradeoff between sync.Map and custom SafeMap is that sync.Map provides built-in safety but uses interface{} requiring type assertions, while custom SafeMap offers type safety and can lock multiple operations atomically. Use sync.Map for simple cases and custom implementations for type safety or complex operations.

One mutex can protect two maps, but this causes unnecessary blocking. Locking on map1 also blocks map2 even though they're independent data. Separate mutexes for independent data provide more parallelism. In contrast, related fields that update together need one shared mutex. For example, balance and transactionCount must stay in sync, so one mutex ensures atomic updates with no reads in between.

Immutable data doesn't need mutex protection. Data set once and never changed is safe for concurrent reads. For example, accountCreationTime set at creation needs no mutex because there are no concurrent writes and therefore no race condition.

Overhead refers to the extra cost or work to use something. RWMutex tracks reader count, writer queue, and coordinates between them, making it more complex than regular Mutex (which is a simple on/off flag). This makes it slower per operation, but provides better parallelism for concurrent reads.

RWMutex gives writers priority, which is not a Go scheduler decision. When readers finish and a writer is waiting, the writer gets the lock next. This prevents writer starvation (where new readers keep arriving forever). The Go scheduler decides which goroutine runs, while RWMutex decides who gets the lock.

Use read lock for read-only operations. RLock() is for read-only operations, while Lock() is for any modification, even if the operation also reads data.

Parallelism without correctness is useless. Mutex trades tiny performance for correct results - better to wait microseconds than get wrong results.

For guidance on choosing between mutexes and channels for concurrency coordination, see [[Channels vs Mutex]] which provides a decision framework comparing shared memory protection (mutex) versus ownership transfer (channels).

