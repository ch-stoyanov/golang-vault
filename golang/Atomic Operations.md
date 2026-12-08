# Atomic Operations

**What they are:** Special CPU hardware instructions that perform operations in an all-or-nothing way, guaranteed indivisible and immediately visible to all [[CPU Core|cores]].

**Purpose:** Safe synchronization without traditional [[Locks]] - lock-free.

## Key Difference from Locks

| Aspect | Traditional [[Locks]] | Atomic Operations |
|--------|---------------------|-------------------|
| **Waiting** | Thread waits if lock held by another → slow | CPU hardware handles coordination → no waiting → fast |
| **Complexity** | Can protect complex multi-step operations | Only simple operations |
| **Use case** | Complex logic requiring multiple steps | Simple read/write/increment operations |

## Common Operations

- **Read** - Read value (guarantee you see latest)
- **Write** - Write value (guarantee others see it immediately)
- **Increment/Add** - Read + modify + write, all atomic
- **Compare-and-swap** - If value is X, change to Y, atomically

## Where Go Scheduler Uses Them

**Local queues:** Atomic operations (fast, simple operations) for [[Work Stealing]]
**Global queue:** Traditional [[Locks|locks]] (complex operations)

See [[Go Scheduler]] for queue mechanics and how [[Goroutine|goroutines]] are distributed.

## Trade-off

- **Atomics:** Fast but only for simple operations (increment, read, write)
- **Locks:** Slower but can protect complex multi-step operations

Understanding when to use atomics versus locks is critical for performance optimization. Both solve [[Race Conditions]] when [[Goroutine|goroutines]] access shared data on [[CPU Core|cores]]. The [[Go Scheduler]] uses this distinction: atomic operations for simple [[Work Stealing]] from local queues, and traditional [[Locks|locks]] for the more complex global queue. For practical patterns, see [[Scheduler Synchronization Mechanisms]] 🔵 which details how the scheduler chooses between these mechanisms.

