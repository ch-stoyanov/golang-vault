# Escape Analysis

**What it is:** Compiler optimization that determines whether a variable can safely live on the [[Stack]] or must be allocated on the [[Heap]], ensuring memory safety while preferring faster stack allocation when possible

## The Core Principle

**Default preference: Stack** (faster, no [[Garbage Collector|GC]] cost, automatically freed)

**Compiler's question:** "Can I prove this variable is safe on stack?"

**Safe on stack requires:**
- Variable doesn't outlive the function that created it
- Address never escapes the function
- Not shared across [[Goroutine|goroutines]]
- Fits within stack size limits
- Size known at compile time

**If compiler cannot prove ALL of these → Heap** (conservative, always correct)

## Why Stack vs Heap Matters

**Stack allocation (~2-3ns):**
- Move stack pointer (one instruction)
- Automatically freed on function return
- Zero [[Garbage Collector|GC]] cost

**Heap allocation (~10-100ns for small, ~1-10μs for large):**
- Search for free block
- Bookkeeping metadata
- Creates [[Garbage Collector|GC]] pressure
- See [[Heap]] for detailed comparison

**Stack is 5-1000x faster** when safe to use.

## The Six Escape Rules

### Rule 1: Address Returned from Function

```go
func create() *int {
    x := 42
    return &x  // x escapes → HEAP
}
```

**Why:** `x` must outlive `create()`. If `x` were on stack, the stack would be freed when function returns, creating a dangling pointer. Compiler moves `x` to [[Heap]] to ensure it persists.

**Contrast - value returned:**
```go
func create() int {
    x := 42
    return x  // x does NOT escape → STACK (copy returned)
}
```

Returning the value copies it to caller's stack. No pointer involved, so stack is safe.

**Composite literals with `&` - usually escape:**
```go
func local() {
    user := &User{name: "Alice"}  // User escapes → HEAP
    // Even though not returned/passed, & signals "I want a pointer"
    // Compiler is conservative: assumes pointer means sharing
}
```

**Why:** The `&` operator taking an address signals intent to use a pointer. Since pointers are typically used for sharing/passing data, the compiler conservatively allocates on [[Heap]]. Even if the pointer never leaves the function, most `&T{}` composite literals escape.

**To keep on stack:**
```go
func local() {
    user := User{name: "Alice"}  // No & → STACK (if doesn't escape)
}
```

Check with `go build -gcflags='-m'` to verify: output will show `moved to heap: User` for the pointer version.

### Rule 2: Stored in Long-Lived Location

**Global variable:**
```go
var global *int

func store() {
    x := 42
    global = &x  // x escapes → HEAP
}
```

**Heap-allocated struct:**
```go
type Container struct {
    value *int
}

func storeInStruct() {
    x := 42
    c := &Container{}  // c on heap
    c.value = &x       // x escapes → HEAP
}
```

**Why:** Global and heap-allocated containers outlive the function. Variables they reference must match that lifetime → [[Heap]].

**Contrast - local reference:**
```go
func local() {
    x := 42
    y := &x  // x does NOT escape → STACK
    // y only exists within local(), both freed together
}
```

### Rule 3: Captured by Goroutine

```go
func launch() {
    x := 42
    
    go func() {
        fmt.Println(x)  // x captured → HEAP
    }()
}
```

**Why:** `launch()` might return before the spawned [[Goroutine]] runs. Compiler cannot prove the goroutine finishes before function returns. Conservative choice: move `x` to [[Heap]].

**Contrast - immediate closure:**
```go
func noEscape() {
    x := 42
    
    func() {
        fmt.Println(x)  // Same goroutine → STACK
    }()  // Executes immediately, finishes before return
}
```

No `go` keyword means closure runs in the same [[Goroutine]], on the same [[Stack]], and completes before the function returns.

### Rule 4: Too Large for Stack

```go
func huge() {
    var big [10_000_000]int  // 80MB → HEAP
}
```

**Why:** [[Stack]] is small (2KB initial, grows to ~1MB typical). Large objects would overflow the stack. Threshold is typically ~10KB, but varies by Go version.

### Rule 5: Unknown Size at Compile Time

```go
func dynamic(n int) {
    s := make([]int, n)  // n is runtime value → backing array on HEAP
}
```

**Why:** [[Stack]] frames have fixed size determined at compile time. The compiler cannot allocate variable-sized data on the stack. Even if `n` turns out to be small at runtime, the compiler made the heap decision at compile time.

**Contrast - known size:**
```go
func fixed() {
    s := [10]int{}  // Array with compile-time size → STACK (if doesn't escape)
}
```

### Rule 6: Assigned to Interface

```go
func toInterface() {
    x := 42
    var i interface{} = x  // x escapes → HEAP
}
```

**Why:** `interface{}` stores a pointer to the value plus type information. The value needs a stable address on the [[Heap]].

**Common gotcha - fmt.Println:**
```go
func print(n int) {
    fmt.Println(n)  // n escapes! Println signature: func(a ...interface{})
}
```

Every argument to `fmt.Println` converts to `interface{}` → escapes to [[Heap]]. High-performance code avoids `fmt.Println` in hot paths.

## Edge Cases and Gotchas

### Loop Variable Capture

```go
var ptrs []*int

for i := 0; i < 3; i++ {
    ptrs = append(ptrs, &i)  // All point to SAME i
}

fmt.Println(*ptrs[0], *ptrs[1], *ptrs[2])  // Prints: 3 3 3
```

**Why:** Loop reuses a single `i` variable. Taking `&i` causes `i` to escape to [[Heap]]. All three pointers reference the same heap location. After loop ends, `i` = 3, so all pointers dereference to 3.

**Fix:**
```go
for i := 0; i < 3; i++ {
    val := i                  // Create new variable each iteration
    ptrs = append(ptrs, &val) // Each iteration gets unique val on heap
}
// Prints: 0 1 2
```

See [[Loop Variable Capture]] for related closure bugs.

### Interface Assignment Performance

```go
func example() {
    x := 42
    y := 100
    fmt.Println(x, y)  // Both x and y escape to heap!
}
```

Even primitive values escape when passed to functions taking `interface{}`. This creates unexpected heap allocations in seemingly simple code.

### Slice of Pointers vs Slice of Values

```go
// Version 1: 1 heap allocation
users1 := []User{
    {name: "Alice"},
    {name: "Bob"},
}

// Version 2: 3 heap allocations
users2 := []*User{
    {name: "Alice"},
    {name: "Bob"},
}
```

**Slice of values:** Data stored inline in backing array (contiguous memory, better cache locality, less [[Garbage Collector|GC]] work)

**Slice of pointers:** Array stores pointers, each element is a separate heap allocation (scattered memory, more GC pressure)

**Prefer slice of values** unless pointer semantics are required.

## How Types Are Stored

### Primitives
```go
x := 42  // Stack (if doesn't escape)
```

### Strings
```go
s := "hello"
```
- String header (pointer + length): Stack
- String data: Read-only data segment (compiled into binary)

### Structs
```go
u := User{name: "Alice"}
```
- Struct itself: Stack (if doesn't escape)
- Fields follow same rules (string headers on stack, data in read-only segment)

### Slices
```go
s := []int{1, 2, 3}
```
- Slice header (pointer + len + cap): Stack
- Backing array: [[Heap]] (almost always - needs flexible lifetime for `append()`)

### Maps
```go
m := map[string]int{"a": 1}
```
- Map variable (8-byte pointer): Stack
- Hash table structure (hmap + buckets): [[Heap]] (always)

### Struct with Heap-Pointing Fields
```go
type Container struct {
    items []int
}

c := Container{items: []int{1, 2, 3}}
```
- Container struct: Stack (the "shell")
- Slice header: Stack (inside struct)
- Slice backing array: [[Heap]]

The struct stays on stack, but contains pointers to heap data.

## Checking Escape Decisions

**Use compiler flag to see escape analysis:**

```bash
go build -gcflags='-m' main.go
```

**Output examples:**
```
./main.go:5: moved to heap: x
./main.go:10: x does not escape
./main.go:15: leaking param: x to result ~r0 level=0
```

**Levels of detail:**
- `-gcflags='-m'` - basic escape info
- `-gcflags='-m -m'` - more verbose
- `-gcflags='-m -m -m'` - very detailed (usually too much)

This is the ONLY way to verify your assumptions about stack vs heap allocation.

## When to Care About Escape Analysis

**Care when:**
- Performance-critical hot paths (tight loops, high-frequency functions)
- Reducing [[Garbage Collector|GC]] pressure in high-throughput systems
- Debugging unexpected allocations (profiling shows high heap allocation rate)
- Interview questions about Go internals

**Don't care when:**
- Premature optimization (profile first!)
- Code clarity is more important than microseconds
- Allocation rate is already acceptable
- Most application code (Go's defaults are good enough)

**Rule:** Write clear code first. Profile. Optimize hot paths if needed. Check escape analysis to understand allocation sources.

## The Compiler's Conservative Approach

When uncertain, the compiler chooses **correctness over performance**:
- Wrong stack decision = crash (dangling pointer, undefined behavior)
- Wrong heap decision = slower but correct

**Examples where compiler is conservative:**
```go
func mystery(ptr *int) {
    // Does this store ptr globally? Compiler doesn't know!
    mightStoreGlobally(ptr)
}

func create() *int {
    x := 42
    mystery(&x)  // Compiler assumes x might escape → HEAP
    return nil
}
```

The compiler cannot analyze what `mightStoreGlobally()` does (separate package, runtime behavior, etc.), so it assumes the worst case.

## Relationship to Other Concepts

Escape analysis is the mechanism behind several Go behaviors:

**[[Stack Growth]]:** Variables that don't escape can benefit from small initial stacks, while escaped variables move to [[Heap]] before stack growth would be needed.

**[[Garbage Collector]]:** Only heap allocations create GC work. Stack allocations are free - they disappear on function return. Reducing escapes reduces GC pressure.

**[[Heap]]:** Provides the shared, flexible-lifetime storage for escaped variables. Understanding when variables escape explains heap allocation patterns.

**[[pointers]]:** Taking a variable's address (`&x`) is the most common trigger for escape analysis. The compiler must determine if the address leaves the function's scope.

**[[Goroutine]]:** Sharing data across goroutines via closures is a primary escape trigger. Each [[Goroutine]] has its own [[Stack]], so shared variables must live in the shared [[Heap]].

**[[G-M-P Model]]:** Per-P memory caches (mcache) optimize heap allocation speed for escaped variables. The scheduler's design influences allocation performance.

## Key Takeaways

1. **Compiler decides at compile time** - not the runtime allocator
2. **Default is stack** - heap is the fallback when stack isn't provably safe
3. **Conservative when uncertain** - correctness beats performance
4. **Most common triggers** - return pointer, share across goroutines, assign to interface
5. **Check with `-gcflags='-m'`** - the only way to verify assumptions
6. **Optimize hot paths only** - profile first, don't prematurely optimize

The beauty of escape analysis is that it's automatic - you write idiomatic Go code, and the compiler makes memory allocation decisions that are both safe and reasonably optimal. Understanding the rules helps you write more efficient code when it matters, but most of the time you can trust the compiler's choices.
