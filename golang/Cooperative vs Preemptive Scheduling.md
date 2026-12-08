# Cooperative vs Preemptive Scheduling

**What they are**: Two fundamental approaches to deciding when to switch between tasks/threads

**Core distinction**: WHO decides when to switch

## The Two Approaches

### Cooperative Scheduling
**The task decides** when to give up control (voluntary)
- Task explicitly yields to scheduler
- Scheduler waits for task to yield
- If task never yields → other tasks starve
- **Analogy**: Classroom where students raise hands voluntarily

### Preemptive Scheduling
**The scheduler decides** when to switch (forced)
- Scheduler interrupts running task
- Task has no choice - gets paused
- Ensures all tasks get fair time
- **Analogy**: Teacher with timer - "your 2 minutes are up!"

## Key Differences

| Aspect | Cooperative | Preemptive |
|--------|------------|------------|
| **Who decides** | Task | Scheduler |
| **Can task hog CPU** | YES | NO |
| **Fairness** | Depends on tasks | Guaranteed |
| **Complexity** | Simple | Complex (needs interrupts) |
| **Performance** | Fast switching | Slower (interrupt overhead) |
| **Trust required** | High (tasks must behave) | None (works with untrusted code) |

## Cooperative: Pros and Cons

**Advantages**:
- Clean stopping points (after complete operations)
- Simple to implement (just function calls)
- Fast switches (no interrupt overhead)
- Predictable (developer knows when switches happen)
- Efficient (no hardware interrupt handling)

**Disadvantages**:
- Trust-based - one misbehaving task ruins fairness
- Can starve other tasks
- Requires well-behaved tasks
- Bug in one task affects all tasks

## Preemptive: Pros and Cons

**Advantages**:
- Guaranteed fairness regardless of task behavior
- Can't starve other tasks
- Works with untrusted code
- Protects against bugs and malicious code
- No task cooperation needed

**Disadvantages**:
- Interrupts at arbitrary points (mid-operation)
- Context-blind (can stop important/nearly done work)
- Complex (needs hardware [[Timer Interrupt]] support, OS support)
- Slower (interrupt handling overhead)
- More expensive implementation

## Why Modern OSes Are Preemptive

**Cannot trust programs**:
- Bugs happen, even unintentionally
- Infinite loops, logic errors common
- One badly behaved program shouldn't freeze system

**Must guarantee fairness**:
- Multi-user systems (everyone gets CPU time)
- Diverse workloads (untrusted third-party apps)
- Security (defend against malicious code)
- Reliability (one crash shouldn't freeze system)

**Historical example**: Windows 3.1 (cooperative) → Windows 95 (preemptive)
- Windows 3.1: One hung program froze entire system
- Windows 95: Introduced preemptive multitasking
- Huge stability improvement - programs couldn't freeze OS

## Why Go Can Use Cooperative (Mostly)

**Trusted environment**:
- Runs your code (same program, controlled)
- Not multi-user (single program)
- Compiler inserts [[Yield Points]] automatically
- Can optimize for performance

**But needs backup**:
- Still has [[Async Preemption]] for edge cases
- Tight loops without function calls
- After 10ms → forces switch (preemptive backup)
- Best of both worlds: cooperative (fast) + preemptive (safe)

## Go's Hybrid Approach

Go combines both:

1. **Primary**: Cooperative via [[Yield Points]]
   - Fast and efficient
   - Clean stopping points
   - Compiler-inserted checks

2. **Backup**: Preemptive via [[Async Preemption]]
   - Guarantees fairness
   - Forces switch after 10ms
   - Handles tight loops

**Result**: Performance of cooperative + safety of preemptive

See [[Go Scheduler]] for how Go implements this hybrid model.

## Neither Is "Better"

**Context matters**:
- OS must be preemptive (untrusted code, multi-user)
- Runtime can be cooperative (trusted code, single program)
- Hybrid often best (primary cooperative, backup preemptive)

**Tradeoffs**:
- Cooperative: stop at good points, but might fail (trust-based)
- Preemptive: guaranteed fairness, but can interrupt important work
- Choice depends on requirements (trust, fairness, performance)

## Why Different Systems Make Different Choices

Neither approach is universally "better" - the appropriate choice depends on context. Cooperative scheduling is efficient and predictable but trust-based, while preemptive scheduling provides fairness and safety but runs slower and can interrupt work at inopportune moments.

Operating systems must use preemptive scheduling because they cannot trust programs. Bugs occur involuntarily, and a single misbehaving program shouldn't freeze the entire system. OSes need to guarantee fairness for all users and provide security against malicious code. The historical shift from Windows 3.1 (cooperative) to Windows 95 (preemptive) demonstrates this necessity - Windows 3.1 allowed one hung program to freeze the entire system, while Windows 95's preemptive approach brought massive stability improvements.

Go uses a hybrid approach because it operates in a trusted environment (your own code) where cooperative scheduling is viable. The compiler automatically inserts [[Yield Points]], but Go still needs a backup mechanism for edge cases like tight loops. [[Async Preemption]] after 10ms provides this safety net, delivering both speed and safety. This hybrid model is managed by [[Go Scheduler]] with support from [[Sysmon]], while [[OS Scheduler]] uses preemptive scheduling with [[Timer Interrupt]] for [[OS Thread|OS threads]]. The result combines the efficiency of cooperative scheduling with the guarantees of preemptive scheduling, optimally serving [[Goroutine|goroutines]].

