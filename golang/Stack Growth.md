# Stack Growth

**What it is:** Runtime mechanism that dynamically expands a [[Goroutine]]'s [[Stack]] when it runs out of space, allowing goroutines to start small (2KB) and grow as needed

## The Problem

[[Goroutine|Goroutines]] start with a 2KB [[Stack]], but some need more:
- Deep function call chains (recursion)
- Large local variables
- Complex call graphs

[[OS Thread|OS threads]] solve this with fixed 1MB stacks (wasteful). Go grows stacks dynamically - only allocates what's actually needed.

## Detection: Function Entry Checks

The compiler inserts a stack overflow check at **every function entry**:

```
// Pseudocode inserted by compiler
if stackPointer - myFrameSize < stackGuard {
    runtime.morestack()  // Grow stack, then retry
}
stackPointer -= myFrameSize  // Allocate frame
```

**Stack layout** (grows downward in memory):
```
0x2000  ← Top (stack starts here when empty)
  |
  |     [Usable space - function frames live here]
  |
0x1850  ← Stack guard (soft boundary, triggers growth)
  |     [Safety buffer ~80 bytes]
0x1800  ← Actual bottom of 2KB allocation
```

**Key points:**
- Check happens **before** function executes
- **Stack guard** is placed slightly above the actual bottom (safety buffer for leaf functions, signals)
- If check fails → grow stack → retry function entry

## Growth Process

When `runtime.morestack()` runs:

**1. Allocate new stack** - typically **2x current size** (2KB → 4KB → 8KB → 16KB...), usually allocated on the [[Heap]]

**2. Copy entire stack** - all data from old stack to new stack (local variables, parameters, return addresses, entire call chain)

**3. Adjust pointers** - any pointers pointing into the old stack must be updated to point to corresponding locations in the new stack

**4. Free old stack** - old stack memory is immediately reclaimed

**5. Resume execution** - goroutine continues in new stack, retry function entry (check now passes)

**Critical:** The [[Goroutine]] is paused during this entire process. No other code can access its stack during the move, making the operation safe.

## Pointer Adjustment

**The problem:** After copying the stack, pointers to the old stack location are invalid.

```go
func doStuff() {
    x := 42              // x at 0x1F00 in old stack
    ptr := &x            // ptr = 0x1F00
    
    deepCall()           // Stack grows! Old stack 0x1800-0x2000 → new 0x3000-0x4000
    
    fmt.Println(*ptr)    // ptr was updated to 0x3700 (new location of x)
}
```

**How runtime adjusts pointers:**

The compiler generates **stack maps** - metadata describing which stack locations and registers contain pointers at each point in the code. During stack growth, the runtime:

1. Scans the entire stack using stack maps
2. Identifies every pointer value
3. Checks if it points into the old stack range
4. If yes: calculates offset and updates to point into new stack
5. If no (points to [[Heap]] or elsewhere): leaves unchanged

**Adjustment rules:**

| Pointer Type | Example | Adjusted? |
|-------------|---------|-----------|
| Stack → Stack | `ptr := &localVar` | ✅ YES - target moved |
| Stack → Heap | `ptr := new(int)` | ❌ NO - heap didn't move |
| Heap → Heap | `obj.next = &other` | ❌ NO - neither moved |

**From developer perspective:** Pointers always remain valid. The address of a stack variable can change during execution, but the runtime ensures your pointers always point to the correct data.

## Stack Shrinking

Growth happens **immediately** when needed. Shrinking happens **lazily**:

**When:** During [[Garbage Collector]] runs
**Condition:** Goroutine using < 25% of its stack
**Action:** Shrink to half size (16KB → 8KB)
**Why conservative:** Avoid thrashing (grow/shrink/grow cycles)

**Lifecycle example:**
```
Start: 2KB
Deep recursion: 2KB → 4KB → 8KB → 16KB (grows immediately as needed)
Recursion unwinds: stays 16KB (doesn't shrink immediately)
GC runs, sees < 25% used: 16KB → 8KB (shrinks lazily)
```

**Trade-off:** Go optimizes for CPU efficiency over memory. Better to keep extra memory than waste CPU on repeated growth/shrinkage.

## Gotchas & Costs

### unsafe.Pointer and uintptr

```go
func broken() {
    x := 42
    ptr := unsafe.Pointer(&x)
    addr := uintptr(ptr)         // Convert to integer
    
    deepCall()                   // Stack might grow!
    
    ptr2 := unsafe.Pointer(addr) // ❌ addr is stale! Points to freed memory
}
```

**Problem:** `uintptr` is just an integer - not tracked by runtime. After stack growth, the address is invalid.

**Rule:** Never hold `uintptr` across function calls that might trigger stack growth.

### CGo Interaction

C code expects stacks not to move. Go's solution: C code runs on a special **system stack** (fixed, doesn't grow). The runtime switches between goroutine stack and system stack as needed when crossing the Go/C boundary.

### Stack Size Limit

Goroutine stacks can grow large, but not infinitely:
- **Max size:** 1GB on 64-bit systems
- **On overflow:** Runtime panics with "stack overflow"
- **Protects against:** Infinite recursion bugs

```go
func infiniteRecursion() {
    infiniteRecursion()  // Eventually: panic: stack overflow
}
```

### Cost of Deep Recursion

Stack growth is **not free**:
- Allocate new memory
- Copy entire stack (can be many KB)
- Scan and adjust all pointers
- Can happen multiple times for deep call chains

**Not a huge problem** for typical use, but deep recursion (thousands of frames) can trigger multiple growths with measurable overhead.

## Developer Perspective

**In normal Go code, stack growth is invisible:**
- Write code naturally, take addresses of local variables freely
- Runtime ensures pointers always work correctly
- Only pay (memory/CPU) for goroutines that actually need larger stacks

**Never depend on specific addresses:**
- Stack variables can move during execution
- Pointer values can change (but always remain valid)
- Only matters when using `unsafe` package

**Example - address changes mid-execution:**
```go
func demo() {
    x := 42
    fmt.Printf("Before: %p\n", &x)  // 0x1F00
    deepCall()                       // Stack grows
    fmt.Printf("After: %p\n", &x)   // 0x3700 - different address!
    // But &x is still valid - runtime updated it
}
```

This transparent stack management is key to why [[Goroutine|goroutines]] scale so well - start small, grow only when needed, no developer intervention required.
