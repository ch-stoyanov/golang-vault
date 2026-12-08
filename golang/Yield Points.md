# Yield Points

**What they are**: Locations in code where [[Goroutine]] can be switched by [[Go Scheduler]]

**Also called**: Preemption points, safepoints

## Where Compiler Places Them

Go compiler automatically inserts at:
1. **Function entry** - when function starts
2. **Function calls** - before calling another function
3. **Loop back-edges** - before jumping back to loop start
4. Between large blocks of work

## How They Work

> [!example]- Code Example
> ```text
> Address 2015: [YIELD POINT CHECK]
> Address 2016: Check if should yield (time-based or other conditions)
> Address 2017: If YES → JUMP to Go scheduler
> Address 2018: If NO → continue
> ```

Note: Exact threshold is implementation detail. [[Async Preemption]] 🔵 forces switch after 10ms if cooperative yields don't fire.

## Properties

**Deterministic**:
- Same code → same yield points every time
- Compiler decides at compile time
- Doesn't change between runs

**Not controllable**:
- Can't tell compiler "put yield point here"
- No annotations to control placement
- Compiler optimizes automatically

**Safe**:
- Placed where goroutine state is consistent
- No risk of data corruption during switch
- Safe to save/restore state

## What You Write vs What Compiles

### Your Code:
> [!example]- Code Example
> ```go
> func work() {
>     x := 2 + 2
>     fmt.Println(x)
>     y := 5 + 5
> }
> ```

### What Compiler Creates:
> [!example]- Code Example
> ```text
> Address 2000: x = 2 + 2
> Address 2010: [YIELD CHECK] ← Inserted by compiler
> Address 2015: fmt.Println(x)
> Address 2025: [YIELD CHECK] ← Inserted by compiler
> Address 2030: y = 5 + 5
> ```

You never see these - compiler adds them automatically.

## Why They're Needed

Without yield points:
> [!example]- Code Example
> ```go
> func rogue() {
>     for { x = x + 1 }  // Never yields, hogs OS thread
> }
> ```

With yield points at loop back-edge:
- Every loop iteration checks "should I yield?"
- After running too long → yields to [[Go Scheduler]]
- Other goroutines get their turn

## Your Confusion → Clarity

**Initial confusion**: "If goroutine executes sequentially, how does Go scheduler interrupt?"

**Realization**: It doesn't "interrupt" from outside. [[Goroutine]] has built-in checks (yield points) that jump to scheduler voluntarily.

**Connection made**: This is [[Cooperative Scheduling]] vs OS's [[Preemptive Scheduling]] (see [[Timer Interrupt]] 🔵 and [[Cooperative vs Preemptive Scheduling]]).

Yield points are inserted by the compiler into every [[Goroutine]], enabling [[Go Scheduler]] to switch between goroutines cooperatively. [[Async Preemption]] provides backup when yield points don't trigger. [[Program Counter]] tracks execution position and changes during yields. [[Compiler Optimizations]] 🔵 determine placement strategy. [[OS Thread|OS threads]] don't use yield points - they use [[Timer Interrupt]] 🔵 instead.
