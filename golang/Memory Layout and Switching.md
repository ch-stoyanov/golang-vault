# Memory Layout and Switching

**What it is**: How programs organize memory and what happens during [[Context Switch]]

## Memory Regions

Every program has 4 regions:

| Region | Shared? | Purpose |
|--------|---------|---------|
| **Code** | Yes (all [[Goroutine|goroutines]]) | Machine instructions (read-only) |
| **[[Stack]]** | No (per-goroutine) | Local variables, function calls (2KB starting) |
| **Heap** | Yes (needs sync) | Dynamic allocations (`make`, `&struct{}`) |
| **Data** | Yes (all goroutines) | Global variables, constants |

## [[CPU Registers]]: Execution State

**Critical registers** during [[Context Switch]]:
- **[[Program Counter]] (PC)** - next instruction address
- **Stack Pointer (SP)** - top of current goroutine's [[Stack]]
- **Frame Pointer (FP)** - base of current function frame
- **General registers (AX, BX, etc.)** - intermediate computation values

All computation happens through registers. Must be saved during switch.

## Context Switch Steps

**1. Save current state**
- PC → "I was at line 42 of function X"
- SP → "My stack top is at 0xABCD"
- FP → "My frame starts at 0xABCE"
- General registers → temporary values

**2. [[Go Scheduler]] picks next [[Goroutine]]** from queue

**3. Restore new state**
- Load saved PC, SP, FP, registers into [[CPU Core]]
- CPU now points to different code, different stack

**4. Resume execution**
- Goroutine continues as if never stopped

See [[Context Switch]] for cost details.

## What Queues Contain

[[Go Scheduler]] queues store **goroutine metadata pointers**:
- Goroutine ID
- Saved registers (PC, SP, FP, etc.)
- [[Stack]] bounds (start/end addresses)
- Status (runnable/running/waiting)

**NOT in queue**: actual stack memory, code, heap objects (too large)

See [[Queue Population]] for how queues get filled.

## Why Stacks Are Separate

Each [[Goroutine]] needs own [[Stack]]:
- Different functions called
- Local variables don't interfere
- Return addresses point to correct continuation

## Why Code Is Shared

Instructions are read-only:
- `func add(a, b)` compiles to same machine code
- Multiple [[Goroutine|goroutines]] execute same function with different [[Stack|stacks]]

## Why Heap Needs Synchronization

Multiple [[Goroutine|goroutines]] access same objects:
> [!example]- Code Example
> ```go
> counter := &Counter{}  // Heap
> go func() { counter.mu.Lock(); counter.value++; counter.mu.Unlock() }()
> go func() { counter.mu.Lock(); counter.value++; counter.mu.Unlock() }()
> ```

Requires [[Mutex]] 🔵, [[Channels]] 🔵, or [[Atomic Operations]] 🔵.

Memory layout understanding connects to [[Context Switch]] (switching cost), [[Go Scheduler]] (performs switches), [[Goroutine|goroutines]] (what gets switched), [[Queue Population]] (what queues store - metadata pointers), [[Stack]] (per-goroutine memory), and [[CPU Registers]] (saved/restored state).
