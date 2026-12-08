# CPU Execution Scenario

**What it is**: Step-by-step example of [[CPU Core]] executing [[Goroutine|goroutines]]

**Purpose**: Show how [[Go Scheduler]] works at instruction level

## Setup

**System:**
- 8 [[CPU Core|cores]] available
- Go starts with:
  - 1 M (m0, main thread)
  - 1 sysmon M (system monitor)
  - Optionally 1 CGo extra M (if using [[CGo]] or on Windows)
- More Ms created as needed (eventually ~10 when busy)
- Tracking 1 thread (m0) for simplicity

**Go Program:**
> [!example]- Code Example
> ```go
> func main() {
>     go taskA()  // Creates goroutine
>     go taskB()  // Creates goroutine
>     doWork()    // Main continues
> }
> func taskA() { x := 1 + 2 }
> func taskB() { y := 3 + 4 }
> func doWork() { z := 5 + 6 }
> ```

## Step-by-Step Execution

### 1. Initial State
- [[CPU Core]] #1 executing [[OS Thread]] A
- Thread A running main [[Goroutine]]
- Queues empty

### 2. Execute `go taskA()`
- Allocates 2KB [[Stack]] for new goroutine
- Sets [[Program Counter]] to first instruction of taskA
- Adds to Thread A's local queue
- **Main continues** (no switch yet)

**Thread A queue:** [goroutine #2 (taskA)]

### 3. Execute `go taskB()`
- Allocates stack for goroutine #3
- Adds to Thread A's queue
- **Main continues**

**Thread A queue:** [goroutine #2 (taskA), goroutine #3 (taskB)]

### 4. Main Executes `doWork()`
- CPU executes: `z := 5 + 6`
- Loads 5, 6 into [[CPU Registers|registers]], adds, stores
- Main completes
- **[[Go Scheduler]] triggered**

### 5. Context Switch #1
**Scheduler:**
1. Main done → remove
2. Check local queue → found goroutine #2 (taskA)
3. Load taskA's state into CPU
4. Set PC to taskA's first instruction

**Thread A now running:** goroutine #2 (taskA)
**Queue:** [goroutine #3 (taskB)]

### 6. Execute taskA
- CPU executes: `x := 1 + 2`
- Loads 1, 2 into [[CPU Registers|registers]], adds, stores in goroutine #2's [[Stack]]
- taskA completes
- **Scheduler triggered**

### 7. Context Switch #2
**Scheduler:**
1. taskA done → remove
2. Check queue → found goroutine #3 (taskB)
3. Load taskB's state

**Thread A now running:** goroutine #3 (taskB)
**Queue:** []

### 8. Execute taskB
- CPU executes: `y := 3 + 4`
- taskB completes

### 9. Scheduler Finds Nothing
**Scheduler checks:**
1. Local queue → empty
2. Global queue → empty
3. [[Work Stealing]] 🔵 from other threads → nothing

**Thread A → idle**

### 10. Program Exits
- All goroutines complete
- [[Go Runtime]] shuts down
- Returns to OS

## Key Stats

- **Goroutines created:** 3 (main, taskA, taskB)
- **[[Context Switch|Context switches]]:** 2 (main→taskA, taskA→taskB)
- **[[OS Thread]] switches:** 0 (all on Thread A)

## Key Insight

The [[CPU Core|CPU]] doesn't "know" about [[Goroutine|goroutines]]. It only executes whatever [[OS Thread]] the [[OS Scheduler]] assigns. The [[Go Scheduler]], which runs on the thread itself, decides which goroutine's instructions execute next by setting the [[Program Counter]] to that goroutine's next instruction. The CPU then blindly executes whatever the PC points to, seeing only the OS thread, not the individual goroutines.

Goroutines achieve true parallelism when multiple [[CPU Core|cores]] and [[OS Thread|threads]] are active. This example simplified execution to a single thread for clarity, but real execution involves greater complexity with [[Work Stealing]] 🔵 and parallel execution across multiple cores.

Understanding CPU execution flow connects to several key concepts: [[Go Scheduler]] orchestrates the switching between goroutines, [[Context Switch]] describes the switching operation itself, [[Queue Population]] explains how work queues fill up, [[Program Counter]] tracks which instruction executes next, and [[Memory Layout and Switching]] details the memory structure supporting these operations.

