# User Thread

**What it is**: Thread managed by program, not OS

**Also called**: Green thread, lightweight thread

## Key Property
**Must run on [[OS Thread]]** - can't exist without one.
Only way to get [[CPU Core]] to execute instructions.

## Composition
Same as [[OS Thread]], but smaller:
- [[Program Counter]] - independent from OS thread's counter
- [[Stack]] - ~2KB initial in RAM (grows dynamically vs 1MB fixed for OS thread)
- [[CPU Registers]] state - independent
- Code - instructions

## How They Work
> [!example]- Code Example
> ```text
> 10,000 user threads (goroutines)
>     ↓ multiplexed onto
> 10 OS threads
>     ↓ scheduled onto
> 8 CPU cores
> ```

This is the [[M:N Threading]] pattern - M user threads mapped onto N OS threads.

- Program's scheduler (e.g., [[Go Scheduler]]) picks which user thread runs
- [[OS Scheduler]] picks which OS thread runs
- Two schedulers cooperate, don't conflict

## Why Lighter Than OS Threads
- **Smaller stack**: 2KB initial (grows dynamically) vs 1MB fixed
- **User-space switching**: No OS involvement
- **Program controls**: Custom scheduling logic

## Size Comparison
> [!example]- Code Example
> ```text
> 10,000 OS threads: 10,000 × 1MB = 10GB (impossible!)
> 10,000 user threads: 10,000 × 2KB initial + 10 OS threads × 1MB = 20MB + 10MB = 30MB initial
> ```

**Note:** User thread stacks grow as needed. See [[Stack Growth]] for dynamic allocation mechanism.

## Examples in Different Languages
- **Go**: [[Goroutine]]
- **Erlang**: Processes (confusingly named - see [[Erlang Processes]] 🔵)
- **Java**: Green threads (deprecated, now uses OS threads - see [[JVM Threading]] 🔵)
- **Python**: Greenlets (gevent library - see [[Python Concurrency]] 🔵)
- **Kotlin**: [[Coroutines]] 🔵

## Can't Mix Types
**Q: "Can I put a goroutine and an Erlang process on same OS thread?"**
→ No. Different [[Process|processes]] = different memory spaces
→ OS threads belong to one process
→ Each runtime manages only its own user threads

## Scheduling
Program has its own scheduler:
- [[Go Scheduler]] for goroutines
- Uses [[Yield Points]] to switch cooperatively
- Much faster than OS switching

## Your Mental Journey
**Initial confusion**: "If user threads are in OS thread executing sequentially, how does scheduler interrupt?"
→ **Realization**: Compiler inserts [[Yield Points]] - jumps back to scheduler
→ It's cooperative, not preemptive

**Connection made**: User threads explain how Go runs 10,000 [[Goroutine|goroutines]] efficiently - they're lightweight and program-managed.
Also see: [[M:N Threading]] 🔵 - mapping M user threads to N OS threads

User threads are managed by program schedulers like [[Go Scheduler]], using [[Yield Points]] for cooperative switching. They run on [[OS Thread|OS threads]] scheduled by [[OS Scheduler]]. [[Stack Growth]] enables dynamic stack expansion for user threads. Go's implementation as [[Goroutine|goroutines]] demonstrates the pattern. [[CPU Core|Cores]] execute OS threads, which in turn execute user threads.
