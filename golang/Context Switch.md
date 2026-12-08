# Context Switch

**What it is**: Changing which [[OS Thread]] a [[CPU Core]] is executing

## What Happens
1. Save current thread's state:
   - [[CPU Registers]] (~100 values) → RAM
   - [[Program Counter]] (which instruction)
   - [[Stack]] pointer
2. [[OS Scheduler]] picks next thread
3. Load new thread's state from RAM
4. Jump to new thread's instructions

## The Cost

**Save/restore overhead**: ~1-2μs (copying registers and state)
**Total cost**: ~10-100μs

**The difference (~98μs)**: See [[Cache Pollution and Context Switching]] 🔵 - to explore what causes the additional cost.

## Impact With Many Threads
500 threads on 8 cores, ~10ms time slices:
- Each core: ~100 switches/second
- All cores: ~800 switches/second
- Time lost: ~8-80ms/sec = **1-10% CPU wasted**

## Why This Matters
This is why:
- [[OS Thread|OS threads]] are expensive
- [[User Thread|User threads]] exist (lighter switching, no OS involvement)
- Too many threads = poor performance

## Your Realization
**Initial thought**: "Expensive because of saving state"
**To explore**: [[Cache Pollution and Context Switching]] 🔵 - understanding the real cost beyond state saving.

## Compared To
- **[[OS Thread]] switching**: Hardware [[Timer Interrupt]] 🔵 forces it via [[OS Scheduler]]
- **[[User Thread]] switching**: Program does it voluntarily via [[Yield Points]] (see [[Go Scheduler]])
  - May still have performance implications (see [[Cache Pollution and Context Switching]] 🔵)
  - But no OS overhead, so cheaper overall
  - See [[Cooperative vs Preemptive Scheduling]]
