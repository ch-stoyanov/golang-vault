# Sysmon

**What it is**: Background system monitor thread that runs outside the [[G-M-P Model]], ensuring Go runtime health

**Created**: At program startup (alongside M1 and Ps)

**Why separate**: Must monitor even when all Ps are frozen/stuck - can't be starved like regular goroutines

## Why It Runs Outside G-M-P

**The circular dependency problem**:
- If sysmon was a goroutine on a P, it could be starved
- badGoroutine needs sysmon to preempt it
- sysmon needs badGoroutine to yield
- Result: starvation leading to system freeze (NOT deadlock - deadlock requires circular lock dependency)

**Must be independent**:
- Runs on dedicated [[OS Thread]] with no P
- Can monitor even when all Ps are stuck
- Never blocks, always watching
- Watchdog can't watch itself

**Correct terminology**:
- This is **starvation** (never gets CPU time), not deadlock
- Could also call it livelock (useless progress) or system hang
- **Deadlock** = circular wait on locks/resources
- This scenario = scheduler starvation freezing system

## Six Critical Responsibilities

**1. [[Async Preemption]]**
- Check if any goroutine running > 10ms
- Send SIGURG signal to force preemption
- Ensures fairness, prevents starvation
- Most visible to developers

**2. [[Network Poller]] Integration**
- Check if network I/O ready
- Wake goroutines waiting on sockets
- **Key capability**: enables "100k concurrent connections"
- Without this: 10k connections = 10k Ms = 10GB memory
- With this: 10k connections = ~8-12 Ms = 30MB memory
- Go's famous I/O efficiency

**3. Retake Ps from Long [[Syscall|Syscalls]]**
- Check if M blocked in syscall > 10ms
- Forcibly detach P from blocked M
- Assign P to different M
- Prevents Ps stuck with long-blocked Ms
- Keeps all Ps active and available
- See [[Blocking IO]] for blocking details

**4. [[Deadlock]] Detection**
- Check if all goroutines blocked (none runnable)
- Detect global deadlock (no progress possible)
- Panic with "fatal error: all goroutines are asleep - deadlock!"
- Fail fast with clear error message
- Saves developers from infinite hangs

**5. Force [[Garbage Collector]]**
- Check if 2+ minutes since last GC
- Force GC even if no allocations
- Prevents memory bloat in low-allocation workloads
- Good citizen for long-running services

**6. Scavenge Heap Memory**
- Return unused memory pages to OS
- OS can use memory for other programs
- Prevents memory hoarding
- System-level resource management

## How It Works

**Infinite loop with adaptive sleep**:
- Runs forever checking all six responsibilities
- Sleeps between checks (dynamic timing)
- Busy system: sleep 20μs (more responsive)
- Idle system: sleep up to 10ms (less CPU overhead)
- Balances responsiveness vs CPU cost

**Smart timing**:
- Adapts to system load automatically
- More checking when needed
- Less overhead when idle
- No configuration required

## Real-World Impact Priority

**By actual impact**:
1. **Network Poller** - enables Go's I/O scalability (100k+ connections)
2. **Async Preemption** - fairness guarantee, prevents starvation
3. **Retake Ps** - scheduler efficiency, keeps all Ps working
4. **Deadlock Detection** - developer experience, fail fast debugging
5. **Force GC** - memory management edge cases
6. **Scavenge Heap** - OS-level good citizenship

**Note**: All six matter - they work together for Go's performance and reliability. Priority is about frequency of impact, not importance.

## Why Sysmon Runs Outside the G-M-P Model

Sysmon must run outside the [[G-M-P Model]] to avoid starvation by non-yielding goroutines. If sysmon ran inside the model, a circular dependency would emerge: sysmon needs badGoroutine to yield, but badGoroutine needs sysmon to force the yield. This creates a starvation scenario leading to system freeze. The watchdog must remain independent to monitor the system even when the system is stuck.

This scenario represents starvation (sysmon never gets CPU) leading to hang, not true deadlock. True deadlock involves circular waits on locks or resources, while this scheduling scenario is more precisely described as starvation. When a badGoroutine continues "progressing" uselessly, that's livelock. Understanding the distinction between locks and scheduling is important for correct terminology.

All six of sysmon's responsibilities work together for Go's performance. The network poller enables Go's famous capability to handle 100k+ connections, async preemption provides fairness guarantees, retaking Ps maintains scheduler efficiency, deadlock detection enables fail-fast debugging, and GC/scavenge handle memory management. These responsibilities combine to deliver Go's reliability, efficiency, and scalability.

The dynamic sleep timing adapts between 20μs when the system is busy and 10ms when idle, balancing responsiveness against CPU overhead. This creates a smart tradeoff for efficiency - more checks when the system is active, fewer when idle. The system requires no configuration and adapts to load automatically.

Sysmon works with [[Async Preemption]], [[Go Scheduler]], [[G-M-P Model]], [[OS Thread|OS threads]], [[Network Poller]], [[Syscall]], [[Blocking IO]], [[Deadlock]] detection, [[Garbage Collector]], and [[Cooperative Scheduling]] to create Go's complete runtime environment.
