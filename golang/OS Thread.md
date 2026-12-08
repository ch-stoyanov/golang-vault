# OS Thread

**What it is**: Thread managed by operating system

**Also called**: Kernel thread

## Composition
An OS thread contains:
- [[Program Counter]] - current instruction location
- [[Stack]] - ~1MB in RAM for local variables, function calls
- [[CPU Registers]] state - ~100 register values
- Code - the actual instructions

## Properties
- **Heavy to create**: ~100ms, ~1MB [[Stack]] allocation
- **Expensive to switch**: [[Context Switch]] costs ~10-100μs ([[Cache]] pollution)
- **OS manages**: [[OS Scheduler]] controls when it runs
- **Belongs to [[Process]]**: Each process creates its own OS threads

## Thread States
- **Running**: Currently on a [[CPU Core]]
- **Ready**: Waiting for [[OS Scheduler]] to assign core
- **Blocked**: Waiting for IO, can't run yet (see [[Blocking IO]])

## Why ~500 Threads Exist
- OS itself: ~100 threads (kernel, services)
- Each program adds 5-20 threads
- Open 10-20 programs → ~500 threads total
- All compete for 8 [[CPU Core|cores]]

## Cost of Many Threads
With 500 threads on 8 cores:
- [[OS Scheduler]] rotates them every ~10ms
- ~100 [[Context Switch|switches]]/second per core
- 1-10% CPU time lost to switching overhead

## Compared To
- [[User Thread]] - much lighter (2KB stack), program manages
- [[Goroutine]] - Go's user thread implementation

## Can Contain
Some OS threads contain [[User Thread|user threads]]:
- OS thread runs program's scheduler code
- Program's scheduler switches between user threads
- OS just sees the OS thread running continuously

## How OS Threads Work in Practice

Opening programs creates new processes and threads. When you open Notepad, it creates a new [[Process]], which creates approximately 5-10 new OS threads. These threads join the roughly 500 threads competing for [[CPU Core|cores]], and the [[OS Scheduler]] rotates all threads via [[Context Switch]].

Threads terminate when their code finishes, but most use the [[Thread Pool]] 🔵 pattern with infinite loops so they persist. The [[Go Scheduler]] manages [[Goroutine|goroutines]] on these persistent OS threads.

Understanding OS threads explains why [[User Thread|user threads]] like [[Goroutine]] exist - they're much lighter (2KB vs 1MB [[Stack]]) and avoid expensive [[Context Switch|context switches]]. See [[Blocking IO]] 🔵 for thread states. [[CPU Registers]] hold thread state, and [[Program Counter]] tracks execution position.
