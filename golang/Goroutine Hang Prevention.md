# Goroutine Hang Prevention

**What it is**: 3 mechanisms ensuring [[Goroutine|goroutines]] don't hog [[OS Thread|OS threads]]

## The Three Mechanisms

### 1. Function Entry Checks (Voluntary)
- [[Go Scheduler]] check at every function start
- "Has goroutine run too long?" → yield if yes
- [[Yield Points]] inserted by compiler

### 2. Loop Back-Edge Checks (Voluntary)
- Check at end of each loop iteration
- Before jumping back to loop start
- Catches tight loops without function calls

### 3. Async Preemption (Forceful - Go 1.14+)
**Problem:**
> [!example]- Code Example
> ```go
> for { x = x + 1 }  // Ignores voluntary checks
> ```

**How it works:**
1. Scheduler tracks: "Goroutine running 10ms without yielding"
2. Sends UNIX [[Signal]] 🔵 (SIGURG) to [[OS Thread]]
3. Signal handler (Go runtime code) runs:
   - Saves goroutine state
   - Jumps to scheduler
4. Scheduler picks different goroutine

**Key**: "Async" = happens anytime, not at [[Yield Points]]. Uses OS [[Signal|signals]] 🔵 to force interrupt (similar to [[Timer Interrupt]] 🔵).

## When Async Preemption Needed
- Tight CPU-bound loops
- Compiler optimizations removing voluntary checks
- Rogue goroutines

## Can It Still Fail?
**Yes**, in edge cases:
- [[Blocking IO]] - stuck in OS kernel 🔵
- [[CGo]] 🔵 - outside Go's control
- **Go's fix**: create new [[OS Thread]] to compensate

These mechanisms work together in [[Go Scheduler]] to ensure [[Goroutine|goroutines]] don't monopolize [[OS Thread|OS threads]]. [[Yield Points]] provide cooperative switching, while [[Async Preemption]] forces switches using signals. [[Sysmon]] monitors and triggers the forceful mechanism when needed.
