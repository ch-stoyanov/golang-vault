# CPU Registers 🔵

**Status**: To explore - basic overview only, not fully understood yet

**What they are**: Tiny, super-fast storage spots directly in CPU

**Count**: ~100 registers on x64 architecture

## Types
- **General purpose**: RAX, RBX, RCX, etc. - working data
- **Special purpose**:
  - [[Program Counter]] (instruction pointer)
  - [[Stack]] pointer
  - Flags register (comparison results)

## Why They Exist
CPU can't work directly with [[RAM]] - too slow.
Process:
1. Load data from RAM → register
2. Do work on register (super fast)
3. Store result from register → RAM

## Size
Each register: 64 bits (8 bytes) on modern CPUs

## During [[Context Switch]]
Must save/restore ~100 register values:
1. Copy all registers → [[RAM]] (~1-2μs)
2. Load new thread's registers from RAM
3. CPU now has new thread's working data

This is the "fast part" of context switching.

## Each Thread Has Own Register State
When [[OS Thread|thread]] or [[Goroutine]] isn't running:
- Register values stored in RAM (as metadata)
- Loaded back when [[OS Thread|thread]] resumes
- See [[Memory Layout and Switching]] for details

Like saving/loading game state.

[[CPU Registers]] are saved/restored during [[Context Switch]], with special registers like [[Program Counter]] and [[Stack]] pointer being critical. [[Thread Anatomy]] 🔵 includes registers as key components. [[Memory Layout and Switching]] details register saving process for [[OS Thread|OS threads]] and [[Goroutine|goroutines]]. Understanding register behavior at the instruction level requires knowledge of [[Assembly Language]] 🔵.

