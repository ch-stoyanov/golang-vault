# Channel Blocking

**What it is:** The runtime mechanism by which [[Goroutine|goroutines]] suspend and resume execution when channel operations cannot immediately proceed

## Goroutine States

A [[Goroutine]] exists in one of three states:

- **Running** - currently executing on an M
- **Runnable** - ready to run, sitting in a run queue waiting for [[Go Scheduler]] to pick it
- **Waiting** - parked outside all scheduler queues, stored in a wait structure (channel, timer, etc.)

When a goroutine blocks on a [[Channels|channel]] operation, it transitions to the waiting state and becomes completely invisible to the scheduler.

## Parking Process (Blocking)

When a goroutine attempts an operation that cannot proceed (receive from empty channel, send to full channel), the following sequence occurs:

**1. Recognize blocking condition** - The goroutine realizes it cannot proceed. For example, `<-ch` when the channel is empty and no sender is ready, or `ch <- v` when the channel is full and no receiver is ready.

**2. Create wait node** - The runtime constructs a wait structure (sudog) containing a pointer to the goroutine's G structure and information about the operation.

**3. Enqueue in channel** - The goroutine adds itself to the channel's `recvq` (for receives) or `sendq` (for sends). [[Channels]] own these wait queues as linked lists stored in the hchan structure.

**4. State transition** - The goroutine changes its state from running to waiting.

**5. Yield the M** - The goroutine calls `gopark()`, which saves its context and yields the [[OS Thread]] (M). The scheduler immediately picks a different runnable goroutine from a run queue, keeping the M productive.

**Key insight:** Waiting goroutines are completely removed from all scheduler queues. The [[Go Scheduler]] never encounters them during scheduling decisions - only the channel knows they exist.

## Waking Process (Unblocking)

When a channel operation completes that can unblock a waiting goroutine, the following occurs:

**1. Operation arrives** - Another goroutine performs the complementary operation. For example, `ch <- 42` when someone is waiting on `<-ch`, or `<-ch` when someone is blocked trying to send to a full channel.

**2. Check wait queues** - The channel examines its `recvq` or `sendq` to see if any goroutines are waiting.

**3. Direct handoff optimization** - If a receiver is waiting when a sender arrives (or vice versa), the runtime performs a direct data copy. The sender copies data directly to the waiting goroutine's stack variable, completely bypassing the channel's buffer. This optimization is more efficient than writing to the buffer and then reading from it.

**4. Dequeue goroutine** - The runtime removes the waiting goroutine from the channel's wait queue.

**5. State transition** - The goroutine's state changes from waiting to runnable.

**6. Add to run queue** - The woken goroutine is added to a run queue. The runtime prefers the current P's local queue for cache locality (the data was just written by this goroutine). If the local queue is full, the goroutine goes to the global run queue.

**7. Resume execution** - Eventually, the [[Go Scheduler]] picks up the goroutine from the run queue and resumes its execution. The blocked channel operation completes successfully.

**Important:** The sending goroutine executes all the wakeup logic as part of its send operation. Waking a blocked goroutine is not a separate background process - it happens inline during the channel operation that unblocks it.

## Direct Handoff Optimization

When a receiver is already waiting and a sender arrives, the runtime skips the channel's buffer entirely. The sender writes directly to the receiver's stack variable, avoiding two copies (sender to buffer, buffer to receiver). This optimization explains why unbuffered channels are not slower than buffered channels - they get the same direct handoff when goroutines meet.

The direct handoff only happens when opposite operations meet (sender finds waiting receiver, or receiver finds waiting sender). If the buffer has capacity and no one is waiting, the data goes through the buffer normally.

## Multiple Waiters

When multiple goroutines block on the same channel operation, they all enter the channel's wait queue (recvq or sendq). The behavior when unblocking depends on whether a value is sent or the channel is closed.

**Single value sent:**
When one value arrives and multiple goroutines wait in recvq, the runtime wakes exactly one goroutine. The selection is non-deterministic - even though recvq is a FIFO queue (ordered by when goroutines blocked), the runtime doesn't guarantee waking the first waiter. This prevents systematic starvation patterns.

Example with three waiting receivers:

> [!example]- Three receivers waiting for single value
> ```go
> ch := make(chan int)
> 
> go func() { v := <-ch; fmt.Println("g1:", v) }()  // Blocks, added to recvq
> go func() { v := <-ch; fmt.Println("g2:", v) }()  // Blocks, added to recvq  
> go func() { v := <-ch; fmt.Println("g3:", v) }()  // Blocks, added to recvq
> 
> ch <- 42  // Wakes one goroutine (non-deterministic which one)
> // Only one goroutine prints, the other two remain blocked
> ```

**Channel closed:**
When a channel closes, the runtime iterates through the entire recvq and wakes all waiting goroutines simultaneously. Each woken goroutine receives the zero value for the channel's type. This broadcast behavior enables the [[Done Cancellation Pattern]] 🔵 - a single `close(done)` can signal multiple workers at once.

Example with three waiting receivers:

> [!example]- Three receivers when channel closes
> ```go
> ch := make(chan int)
> 
> go func() { v, ok := <-ch; fmt.Println("g1:", v, ok) }()
> go func() { v, ok := <-ch; fmt.Println("g2:", v, ok) }()
> go func() { v, ok := <-ch; fmt.Println("g3:", v, ok) }()
> 
> close(ch)  // Wakes ALL goroutines
> // All three print: "gN: 0 false"
> ```

The symmetric case applies to sendq - multiple senders can block on a full channel, and a single receive wakes one sender. When a channel closes, all waiting senders are woken and panic (since send-to-closed panics), which is why closing channels is always the receiver's responsibility.

The contrast between single-value wakeup (one goroutine) and close wakeup (all goroutines) is fundamental to channel-based coordination patterns. Single values enable work distribution (worker pools), while close enables broadcast signaling (graceful shutdown).

## Comparison to Network I/O

Channel blocking follows a similar pattern to [[Network Poller|network I/O blocking]]:

- Both use `gopark()` to park goroutines
- Both remove goroutines from scheduler queues
- Both store parked goroutines in specialized wait structures
- Both maintain non-blocking M threads

**Key difference:** [[Channels]] own their wait queues directly (recvq/sendq in hchan), while the network poller uses a separate netpoller thread and file descriptor mapping. Channel wakeups happen inline during send/receive operations, while network wakeups come from the dedicated netpoller thread monitoring epoll/kqueue events.

## Cache Locality

When waking a goroutine, the runtime prefers adding it to the current P's local queue rather than the global queue. This preference optimizes cache locality - the sender just touched the data being transferred, so having the receiver run on the same P increases the chance that data is still in CPU cache. This microoptimization can measurably improve performance in high-throughput channel code.

## Understanding Channel Blocking

The efficiency of channel blocking comes from separating parked goroutines from the scheduler. When 10,000 goroutines block on channels, they consume memory for their stacks but require zero scheduler work. The [[Go Scheduler]] only considers runnable goroutines, keeping its queues small and traversal fast. This design enables massive concurrency - parking goroutines is essentially free from a scheduling perspective.

The direct handoff optimization reveals why unbuffered channels are not inherently slower. When goroutines rendezvous, the data transfer happens via direct memory copy regardless of buffer size. Buffered channels only improve throughput when production and consumption rates are mismatched, allowing temporary accumulation without blocking.

Channel blocking provides memory-safe communication between goroutines without explicit locking. The channel's internal mutex protects the recvq/sendq operations, but application code never interacts with these locks directly. This abstraction is what makes channels both safe and ergonomic - the complexity is hidden behind simple send and receive operators.
