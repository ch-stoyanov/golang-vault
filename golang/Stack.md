# Stack

**What it is**: Memory region for local variables and function call tracking

**Size**:
- [[OS Thread]]: ~1MB (fixed allocation)
- [[User Thread]] (e.g., [[Goroutine]]): ~2KB initial, grows dynamically as needed

## What It Stores
- Local variables
- Function parameters
- Return addresses (where to go back after function ends)
- Function call chain

## Location
Lives in RAM, not in [[Cache]].

But: When thread accesses stack → data copied to cache automatically.

## Why OS Thread Stack is Large
Must handle worst-case nested function calls from the start.
1MB fixed allocation allows deep call stacks.

## Why User Thread Stack is Small
**Starts at 2KB initial allocation**, grows dynamically on demand (Go manages this).
Can have thousands without running out of memory.

**Key advantage:** Only allocates what's actually needed:
- Simple goroutine with shallow calls: stays at ~2KB
- Deep recursive function: grows to whatever size needed
- Fixed OS thread: always reserves full 1MB regardless of usage

See [[Stack Growth]] - how Go dynamically expands stacks

## Memory Calculation
> [!example]- Code Example
> ```text
> 10,000 OS threads: 10,000 × 1MB = 10GB (impossible)
> 10,000 goroutines: 10,000 × 2KB initial = 20MB + growth as needed (feasible)
> ```

**Note:** 2KB is initial allocation per goroutine. Actual memory usage grows only for goroutines that need it (deep call stacks, large local variables).

This is major reason [[User Thread|user threads]] scale better.

## Each Thread Has Own Stack
- [[OS Thread]] at address X: stack at 0x1000
- [[Goroutine]] A: stack at 0x5000 (separate from OS thread's stack)
- [[Goroutine]] B: stack at 0x6000

All separate locations in RAM.

## Your Question
**User thread stack is separate from OS thread stack**
→ No! [[User Thread]] gets its own separate stack in [[RAM]]
→ Not carved from [[OS Thread]]'s 1MB
→ Each [[Goroutine]] has independent 2KB initial stack

Understanding stacks connects to [[Thread Anatomy]] 🔵 (stack is part of thread), [[Cache]] (stack data gets cached when accessed by [[CPU Core]]), [[Stack Growth]] (how Go dynamically expands goroutine stacks), [[Heap]] 🔵 (shared memory contrast), [[Mutex]] (protects [[Heap|heap]], not stack), and [[Race Conditions]] (happens with [[Heap|heap]] data, not stack).
