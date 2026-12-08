# Program Counter

**What it is**: Register that tracks which instruction to execute next

**Also called**: Instruction pointer

## How It Works
Contains memory address of next instruction:
> [!example]- Code Example
> ```text
> Program Counter = 0x2043
> → CPU fetches instruction at address 2043
> → Executes it
> → Program Counter becomes 0x2044
> → Repeat
> ```

## Jumping/Branching
Some instructions change program counter:
- **JUMP 3000**: Set program counter to 3000
- **CALL function**: Save current address, jump to function (see [[Call Stack]] 🔵)
- **RETURN**: Restore saved address

This is how [[Yield Points]] work - they JUMP to [[Go Scheduler]].

## During [[Context Switch]]
1. Save current thread's program counter → [[RAM]]
2. Load new thread's program counter from RAM
3. CPU now executes new thread's instructions

## Each Thread Has Own Counter
- [[OS Thread]] A: program counter = 2043
- [[OS Thread]] B: program counter = 5812
- [[Goroutine]] C: program counter = 9321 (saved in metadata)

All independent. When [[OS Thread|thread]] runs, its counter is loaded into [[CPU Core|CPU]].

## Why This Matters
Understanding program counter explains:
- How [[Context Switch|switching]] works (save/load counter) between [[OS Thread|OS threads]]
- How [[Yield Points]] work (JUMP instruction changes counter) in [[Go Scheduler]]
- Why code doesn't "change" - just which instruction we're executing
- [[Thread Anatomy]] 🔵 includes program counter as key component
- [[Branch Prediction]] 🔵 optimizes CPU jumps using program counter
