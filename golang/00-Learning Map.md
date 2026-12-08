# Learning Map

#meta

## Progress Tracker

**Completed Topics:** 27

**Major areas covered:**
- ✅ **Hardware & Threading** - [[CPU Core]], [[Cache]], [[OS Thread]], [[User Thread]], [[Goroutine]], [[Process]], [[Stack]], [[Program Counter]]
- ✅ **Schedulers** - [[OS Scheduler]], [[Go Scheduler]], [[G-M-P Model]], [[GOMAXPROCS]], [[Sysmon]]
- ✅ **Scheduling Mechanisms** - [[Yield Points]], [[Async Preemption]], [[Cooperative vs Preemptive Scheduling]], [[M:N Threading]]
- ✅ **Synchronization** - [[Mutex]], [[Channels]], [[Select Statement]], [[Deadlock]], [[Race Conditions]], [[Atomic Operations]]
- ✅ **Channel Concepts** - [[Channel Patterns]] (timeout, done/cancel), [[Channels vs Mutex]]

**Major areas to explore:**
- 🔵 **I/O & Blocking** - [[Blocking IO]], [[Syscall]], [[Network Poller]]
- 🔵 **Advanced Scheduler** - [[Work Stealing]] (basics covered), [[Stack Growth]], [[Queue Implementation Details]]
- 🔵 **Memory & Performance** - [[Garbage Collector]], [[Virtual Memory]], [[Cache Coherency]], [[Cache Pollution and Context Switching]]
- 🔵 **Channel Advanced** - [[Directional Channels]], [[Channel Patterns]] deep dive (worker pools, pipelines, fan-out/fan-in)

## What to Learn Next

**Recommended (completes core understanding):**
1. [[Blocking IO]] 🔵 - When/why Ms block (completes scheduler understanding)
2. [[Work Stealing]] - Load balancing algorithm (already have basics, dive deeper)
3. [[Stack Growth]] - How goroutines grow beyond 2KB

**Quick topics (fill knowledge gaps):**
- [[Directional Channels]] 🔵 - Send-only/receive-only type restrictions (~10 min)
- [[Thread Pool]] 🔵 - Why idle Ms stick around (~10 min)

**Deep dives (when ready):**
- [[Network Poller]] 🔵 - How Go handles network I/O without blocking
- [[Garbage Collector]] 🔵 - Automatic memory management
- [[Cache Pollution and Context Switching]] 🔵 - Hidden costs of context switches

## Quick Topics (10-20 min each)

**For short study sessions - niche but useful deep dives**

**Completed:**
- ✅ [[Context Switch]] - Why switching is expensive
- ✅ [[GOMAXPROCS]] - Setting P count (container gotcha)
- ✅ [[Atomic Operations]] - Lock-free synchronization basics

**To Explore:**
- [[Directional Channels]] 🔵 - Send-only/receive-only type restrictions
- [[Thread Pool]] 🔵 - Why idle Ms stick around
- [[Timer Interrupt]] 🔵 - Hardware mechanism for OS scheduler
- [[CPU Registers]] 🔵 - Register types, usage in context switching
- [[RWMutex]] 🔵 - Multiple readers, single writer pattern
- [[Atomic Package]] 🔵 - Compare-and-swap, atomic patterns
- [[Queue Implementation Details]] 🔵 - P queue sizes across Go versions
- [[Scheduler Optimizations]] 🔵 - Tuning parameters (61-iteration check, etc.)
- [[CGo]] 🔵 - Calling C from Go (already brief mention, deeper dive)

---

**Status:** Ready for next exploration session
