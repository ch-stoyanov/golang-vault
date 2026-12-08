# M:N Threading

**What it is**: Threading model that maps M user threads onto N OS threads

**Used by**: Go, Erlang, and other languages designed for massive concurrency

## The Three Models

### 1:1 (One-to-One)
**Each user thread = one OS thread**

**Advantages:**
- Simple implementation
- True parallelism
- OS handles all scheduling

**Disadvantages:**
- Expensive - each thread needs ~1MB stack
- 10,000 tasks = 10,000 OS threads = ~10GB RAM
- Underutilized - most threads idle/waiting
- Excessive [[Context Switch|context switching]]

**Used by:** C++ std::thread, modern Java, Rust

### M:1 (Many-to-One)
**All user threads share one OS thread**

**Advantages:**
- Lightweight - minimal memory
- Fast switching (no OS involvement)
- Can create millions of threads

**Disadvantages:**
- No parallelism - only one CPU core used
- Wastes modern multi-core hardware
- One blocking operation blocks all threads

**Used by:** Old Python greenlets, early user thread systems

### M:N (Many-to-Few)
**M user threads multiplex onto N OS threads**

**Advantages:**
- Lightweight like M:1 (small stacks)
- Parallel like 1:1 (uses all cores)
- N typically matches CPU core count
- M can be huge (10,000+)

**Disadvantages:**
- Complex implementation (need scheduler)
- Runtime overhead (managing mapping)

**Used by:** Go ([[Goroutine|goroutines]]), Erlang (processes)

## Comparison Table

| Model | Parallelism | Memory Cost | Scalability | Use Case |
|-------|-------------|-------------|-------------|----------|
| **1:1** | ✅ Yes | ❌ High (1MB/thread) | ❌ Poor | Moderate concurrency |
| **M:1** | ❌ No | ✅ Low | ⚠️ Limited | Single-core, I/O-bound |
| **M:N** | ✅ Yes | ✅ Low (2KB initial) | ✅ Excellent | Massive concurrency |

## Why Go Uses M:N

**The problem Go solves:** Web servers handling 10,000+ concurrent connections

### With 1:1 Threading
> [!example]- Code Example
> ```text
> 10,000 connections
> = 10,000 OS threads
> = 10,000 × 1MB = 10GB RAM
> = Massive context switching overhead
> → Doesn't scale
> ```

### With M:1 Threading
> [!example]- Code Example
> ```text
> 10,000 connections
> = 10,000 user threads
> = 1 OS thread
> = Low memory
> BUT: 7 cores idle on 8-core machine
> → Wastes hardware
> ```

### With M:N Threading (Go)
> [!example]- Code Example
> ```text
> 10,000 connections
> = 10,000 goroutines (M)
> = 10 OS threads (N ≈ cores)
> = 10,000 × 2KB + 10 × 1MB ≈ 30MB
> = All 8 cores utilized
> → Scales beautifully
> ```

## Go's M:N Implementation

**M (Many):** [[Goroutine|Goroutines]] - user threads
- Lightweight (~2KB initial [[Stack]])
- Can create millions
- Managed by [[Go Scheduler]]

**N (Few):** [[OS Thread|OS Threads]] (M in [[G-M-P Model]])
- Typically N ≈ CPU core count
- Set by [[GOMAXPROCS]]
- Actually execute on [[CPU Core|cores]]

**The Mapping:**
> [!example]- Code Example
> ```text
> 10,000 Goroutines (M)
>     ↓ scheduled by
> Go Scheduler (distributed on each OS thread)
>     ↓ onto
> 10 OS Threads (N)
>     ↓ scheduled by
> OS Scheduler
>     ↓ onto
> 8 CPU Cores
> ```

## Who Does The M→N Mapping?

**The [[Go Scheduler]]** - but it's distributed, not centralized!

### Distributed Scheduling

**Not this (centralized):**
> [!example]- Code Example
> ```text
> [One Scheduler Boss]
>     ↓ commands
> M1, M2, M3 (workers obey)
> ```

**But this (distributed):**
> [!example]- Code Example
> ```text
> M1 runs scheduler code → picks from P1's queue
> M2 runs scheduler code → picks from P2's queue
> M3 runs scheduler code → picks from P3's queue
> ```

Each [[OS Thread]] independently runs scheduler code to pick its next [[Goroutine]].

### Where Scheduler Code Lives

**In memory's Code Section**, loaded from Go binary:

> [!example]- Code Example
> ```text
> Memory (RAM):
> ├─ Code Section (Read-Only)
> │  ├─ Your main() function          (address 5000-5100)
> │  ├─ Your functions                (address 5100-10000)
> │  ├─ Go scheduler code             (address 1000-2000)
> │  └─ Other runtime code            (address 2000-5000)
> │
> ├─ Heap
> │  ├─ P data structures (queues + state)
> │  ├─ Goroutine metadata
> │  └─ ...
> │
> └─ Stacks (per OS thread, per goroutine)
> ```

**How M executes scheduler:**
> [!example]- Code Example
> ```text
> M's Program Counter:
> 1. PC = 5050  (executing goroutine code)
> 2. Hit yield point
> 3. PC = 1200  (JUMP to scheduler code)
> 4. PC = 1210  (scheduler picks next G)
> 5. PC = 5100  (JUMP to next goroutine's code)
> ```

## What Scheduler Actually Maps

**The scheduler maps G→M (which goroutine runs on which thread):**

> [!example]- Code Example
> ```text
> M1 ← attached to P1 → runs: G1 → G5 → G2 → G8 → ...
> M2 ← attached to P2 → runs: G3 → G4 → G9 → G10 → ...
> M3 ← attached to P3 → runs: G6 → G7 → G11 → G12 → ...
> ```

**M-to-P attachment is relatively stable:**
- M stays attached to same P during normal operation
- Only detaches when M blocks on [[Syscall]] or [[Blocking IO]]
- [[Sysmon]] can force detachment for long-blocked M

**G-to-M execution changes constantly:**
- Every [[Yield Points|yield point]], scheduler picks next G
- [[Work Stealing]] moves Gs between Ps
- This is the M→N mapping in action

## Why M:N Is Hard

**Complexity that Go's runtime handles:**

1. **Scheduler implementation** - distributed scheduling logic
2. **Work stealing** - load balancing across N threads
3. **[[G-M-P Model]]** - movable P enables M blocking without losing Gs
4. **[[Cooperative Scheduling]]** - [[Yield Points]] for switching
5. **[[Async Preemption]]** - backup for tight loops
6. **[[Sysmon]]** - monitoring and intervention

This complexity is why most languages avoid M:N and use 1:1 instead.

## Real-World Impact

**Why Go excels at network services:**

Traditional 1:1 server (e.g., Java without virtual threads):
- 1 thread per connection
- 10,000 connections = 10,000 threads = crash

Go M:N server:
- 1 goroutine per connection
- 10,000 connections = 10,000 goroutines on 10 threads = smooth
- [[Network Poller]] makes it even more efficient

This is why Go became popular for:
- Web servers (handle 100k+ connections)
- Microservices (massive concurrent requests)
- Distributed systems (many concurrent operations)

## How M:N Threading Works in Go

M:N threading maps M user threads onto N OS threads. In Go, this means mapping M goroutines onto N OS threads (called Ms in the [[G-M-P Model]]). A typical ratio might be 10,000 goroutines running on 10 OS threads. This model balances the lightweight nature of user threads with the parallelism of OS threads - you get the memory efficiency of 2KB goroutines compared to 1MB+ OS threads, enabling scaling to millions of goroutines, while still achieving parallelism across all CPU cores unlike the M:1 model which is limited to a single core.

The scheduler operates as distributed code running independently on each OS thread, not as a centralized boss component. Each M independently picks the next G from its P's queue and coordinates through shared structures like Ps and the global queue. This decentralized architecture eliminates bottlenecks and enables fast local scheduling decisions.

The scheduler code itself lives in memory's Code Section, loaded from the Go binary at startup. It's regular compiled code at specific memory addresses that all Ms jump to. The scheduler is not "in" the P - P is just data (a queue plus state).

The M-to-P attachment remains mostly stable and doesn't change frequently. An M only detaches from its P when the M blocks on a syscall or becomes idle. The M:N mapping refers to which goroutines run on which threads (constantly changing), not which threads attach to which Ps (stable). The [[Go Scheduler]] performs this G→M mapping, running distributed on each M and coordinating through P queues and [[Work Stealing]].

M:N threading is Go's secret weapon for scalability. The complexity of managing the M→N mapping is hidden in Go's runtime, giving developers massive concurrency with simple syntax (`go function()`). This explains why Go can handle 10,000+ concurrent connections on modest hardware while languages using 1:1 threading struggle. The tradeoff is runtime complexity (which Go handles) for developer simplicity and application scalability.

Understanding M:N threading connects [[Go Scheduler]] (implements it), [[G-M-P Model]] (enables it), [[Goroutine]] (M in the model), [[OS Thread]] (N in the model), [[User Thread]] (general concept), [[Cooperative Scheduling]] (how switching works), [[Work Stealing]] (load balancing), [[GOMAXPROCS]] (configures N), [[Yield Points]] (switching mechanism), and [[Async Preemption]] (backup switching).
