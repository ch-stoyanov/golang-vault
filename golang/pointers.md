# Pointers

**What it is:** A pointer stores the memory address of another variable, enabling pass-by-reference semantics in Go's pass-by-value world

## Core Concepts

### Two Key Operators

Go provides two operators for working with pointers:

1. **`&` (address-of)** - Gets the memory address of a variable
2. **`*` (dereference)** - Gets or sets the value at a memory address

> [!example]- Basic Pointer Operations
> ```go
> x := 42
> p := &x          // p holds address of x (type: *int)
> fmt.Println(p)   // 0xc00001a0a8 (memory address)
> fmt.Println(*p)  // 42 (value at that address)
> *p = 100         // Modify value at address
> fmt.Println(x)   // 100 (x changed!)
> ```

The pointer type syntax uses `*Type` notation. For example, `*int` is a pointer to an integer, `*User` is a pointer to a User struct. The zero value for any pointer type is `nil`, representing a pointer that doesn't point to anything.

### Pass by Value vs Pass by Pointer

Go passes everything by value by default - functions receive copies of arguments. This is a fundamental aspect of Go's calling convention.

**Pass by Value (Default):**

> [!example]- Pass by Value
> ```go
> func increment(n int) {
>     n++  // Modifies the COPY
> }
> 
> x := 5
> increment(x)
> fmt.Println(x)  // Still 5 (original unchanged)
> ```

**Pass by Pointer (Reference):**

> [!example]- Pass by Pointer
> ```go
> func increment(n *int) {
>     *n++  // Modifies the ORIGINAL
> }
> 
> x := 5
> increment(&x)
> fmt.Println(x)  // 6 (original changed!)
> ```

## Why sync.WaitGroup and Mutex Need Pointers

This is critical for [[sync.WaitGroup]] and [[Mutex]] - they must be shared, not copied. Each contains internal state that would be duplicated incorrectly if passed by value.

> [!example]- WaitGroup Pointer Requirement
> ```go
> var wg sync.WaitGroup
> 
> // ❌ WRONG - passes copy of WaitGroup
> func worker(wg sync.WaitGroup) {
>     defer wg.Done()  // Decrements COPY's counter
> }
> go worker(wg)  // Each goroutine gets separate counter!
> 
> // ✅ CORRECT - passes pointer to same WaitGroup
> func worker(wg *sync.WaitGroup) {
>     defer wg.Done()  // Decrements SHARED counter
> }
> go worker(&wg)  // All goroutines share same counter
> ```

**Why it breaks without pointer:**
- `wg.Add(1)` increments the original counter
- `go worker(wg)` passes a copy with counter=1
- `wg.Done()` decrements the copy's counter (original still 1)
- `wg.Wait()` waits forever (original counter never reaches 0)

The same principle applies to [[Mutex]] - each [[Goroutine]] needs to share the same lock, not have separate locks. Without a pointer, each goroutine would have its own mutex, providing no synchronization at all.

## When to Use Pointers

### Must use pointers:

1. **Modify the original** - Need changes visible to caller
2. **Share state** - [[sync.WaitGroup]], [[Mutex]], counters, caches
3. **Avoid copying large data** - Passing 10MB struct by value is expensive
4. **Method receivers that modify** - See [[Method Receivers]] 🔵

### Don't need pointers:

1. **Small immutable data** - ints, bools, small structs (< 100 bytes)
2. **Read-only operations** - Just reading values
3. **Maps, slices, channels** - These already contain pointers internally

## When NOT to Use Pointers (Anti-patterns)

### Pointer to Slice (`*[]int`)

This is NOT idiomatic Go and should generally be avoided:

> [!example]- Anti-pattern: Pointer to Slice
> ```go
> // ❌ BAD - pointer to slice is confusing
> func appendValue(slice *[]int, value int) {
>     *slice = append(*slice, value)
> }
> 
> s := []int{1, 2, 3}
> appendValue(&s, 4)
> ```

**Why it's bad:**
- Slices already have pointer semantics for their contents
- Go convention: functions that modify slices return the new slice
- Pointer to slice is confusing (double indirection)
- Standard library doesn't do it (`append()` returns slice, doesn't take `*[]int`)

**Idiomatic approach - return new slice:**

> [!example]- Idiomatic Slice Modification
> ```go
> func appendValue(slice []int, value int) []int {
>     return append(slice, value)
> }
> 
> s := []int{1, 2, 3}
> s = appendValue(s, 4)  // Reassign returned slice
> ```

**When you DO need `*[]int` (rare):**

Only when replacing the slice entirely (not appending). This is uncommon and should be well-documented when used:

> [!example]- Rare Valid Use of *[]int
> ```go
> func replaceSlice(slice *[]int) {
>     *slice = []int{99, 100}  // Completely new slice
> }
> ```

### Why Slice Contents Can Be Modified Without Pointer

A slice is internally a struct with a pointer to the underlying array:

> [!example]- Slice Internal Structure
> ```go
> type slice struct {
>     ptr *array  // Pointer to underlying array
>     len int
>     cap int
> }
> ```

When you pass a slice by value:
- The `ptr`, `len`, `cap` are copied
- Both slices point to the **same underlying array**
- So `slice[0] = 99` modifies the shared array

**But `append()` doesn't work without reassignment:**

> [!example]- Why Append Requires Reassignment
> ```go
> func addItem(slice []int) {
>     slice = append(slice, 99)  // ❌ Reassigns LOCAL slice descriptor
> }
> 
> s := []int{1, 2, 3}
> addItem(s)  // s unchanged
> ```

**Why append fails:**
- `append()` returns a new slice descriptor (updated ptr/len/cap)
- The `=` assignment modifies the **local copy's** descriptor
- The original's descriptor is unchanged

**Key distinction:**
- `slice[0] = 99` - modifies **shared array data**
- `slice = append(...)` - reassigns **local slice variable**

The problem is the `=` assignment to a local copy, not append specifically. See [[Slices]] 🔵 for deeper dive on internal structure.

### Similar Pattern for Maps and Channels

[[Maps]] 🔵 and [[Channels]] also contain pointers internally:
- You can modify their contents without pointers
- But to replace the map/channel itself, you'd need a pointer (rarely needed)

This is why concurrent modifications to maps are unsafe and cause panics - multiple [[Goroutine|goroutines]] are modifying the same underlying hash table through different map values.

## Nil Pointers

An uninitialized pointer has the value `nil`, representing a pointer that doesn't point to any variable.

> [!example]- Nil Pointer Behavior
> ```go
> var p *int           // p is nil (doesn't point to anything)
> fmt.Println(p)       // <nil>
> fmt.Println(*p)      // ❌ PANIC: nil pointer dereference
> 
> // Safe check:
> if p != nil {
>     fmt.Println(*p)  // Only dereference if not nil
> }
> ```

**Important:** Declaring a pointer doesn't allocate memory - it's nil until assigned. Always check `if p != nil` before dereferencing pointers that might be nil.

## Common Gotchas

### 1. Nil Pointer Dereference

Dereferencing a nil pointer causes a runtime panic:

> [!example]- Nil Dereference Panic
> ```go
> var p *int
> fmt.Println(*p)  // ❌ PANIC: runtime error: invalid memory address or nil pointer dereference
> ```

Always check `if p != nil` before dereferencing pointers that might be nil. This is one of the most common runtime panics in Go programs.

### 2. Pointer Comparison

Comparing pointers compares their **addresses**, not the values they point to:

> [!example]- Pointer vs Value Comparison
> ```go
> x := 10
> y := 10
> px := &x
> py := &y
> 
> fmt.Println(px == py)   // false (different addresses)
> fmt.Println(*px == *py) // true (same values: 10 == 10)
> ```

Two pointers are equal only if they point to the same variable or both are `nil`. This is fully defined behavior according to the Go specification.

### 3. Escape Analysis

In languages like C, returning a pointer to a local variable is dangerous (dangling pointer). Go is safe because of escape analysis:

> [!example]- Safe Return of Local Variable Address
> ```go
> func createPointer() *int {
>     x := 42
>     return &x  // ✅ Works in Go!
> }
> 
> p := createPointer()
> fmt.Println(*p)  // 42
> ```

**Why it works:**
- The Go compiler detects that `x` **escapes** the function (its address is returned)
- It allocates `x` on the [[Heap]] instead of the [[Stack]]
- The [[Garbage Collector]] tracks that the returned pointer is still in use
- Memory won't be collected until there are no more references

See [[Escape Analysis]] for details on stack vs heap allocation decisions. The compiler performs this analysis automatically - you don't need to specify where variables should be allocated.

**Performance note:** [[Heap]] allocation is slower than [[Stack]] allocation and creates GC pressure. This is why "avoid pointers for small values" is common advice - small values can stay on the stack when not referenced elsewhere.

### 4. Pointer to Pointer (Rare)

You can have pointers to pointers (any depth, though rarely beyond `**T`):

> [!example]- Pointer to Pointer
> ```go
> x := 10
> p := &x      // *int
> pp := &p     // **int
> 
> fmt.Println(**pp)  // 10
> ```

This pattern is occasionally seen in C interop via [[CGo]] 🔵, but almost never in idiomatic Go. The Go FAQ recommends avoiding pointer to interface in particular, as it rarely makes sense and can cause confusion.

## Method Receivers and Pointers

Methods can have pointer receivers, allowing modification of the receiver value. The method set of `*T` includes all methods with receiver `*T` or `T`, but the method set of `T` only includes methods with receiver `T`.

> [!example]- Pointer Receiver Method
> ```go
> type Point struct {
>     x, y float64
> }
> 
> func (p *Point) Scale(factor float64) {
>     p.x *= factor
>     p.y *= factor
> }
> 
> pt := Point{3, 4}
> pt.Scale(2)  // Compiler automatically takes address: (&pt).Scale(2)
> fmt.Println(pt)  // {6 8} - original modified
> ```

The compiler provides automatic convenience: if you have a value and call a pointer receiver method, Go automatically takes the address. However, this only works if the value is addressable (not a temporary expression result).

See [[Method Receivers]] 🔵 for complete details on when to use pointer vs value receivers and how they interact with interface satisfaction.

## Pointer Assignability

A value `x` can be assigned to a pointer variable `p` of type `*T` if:
1. `x` has type `*T` (identical types)
2. `x` has a type with identical underlying type to `*T` (with specific conditions)
3. `x` is the predeclared identifier `nil`

This means `nil` can be assigned to any pointer type, providing a universal "no pointer" value.

## Understanding Pointer Mechanics

Pointers are reference types that contain the memory address of another variable. When you create a pointer with `&x`, you're storing the address where `x` lives in memory. When you dereference with `*p`, you're accessing the value stored at that address.

Passing a pointer to a function still passes by value - you're copying the pointer (the address), not the data it points to. Both the original and copied pointers reference the same memory location, so modifications through either pointer affect the same underlying data.

The zero value `nil` represents a pointer that doesn't point anywhere. The Go specification defines `nil` as the zero value for pointer types, and comparing a pointer to `nil` is the standard way to check if it's been initialized.

[[Escape Analysis]] is the compiler optimization that determines whether a variable should be allocated on the [[Stack]] or [[Heap]]. When a variable's address is taken and returned from a function, it escapes to the heap. This ensures memory safety - unlike C where returning stack addresses creates dangling pointers, Go's escape analysis makes this pattern completely safe.

Pointer comparison compares addresses, not values. Two pointers are equal if they point to the same variable (same address) or both are `nil`. This is useful for checking identity rather than equality of values.

The `defer` statement is commonly used with pointer-based types like [[Mutex]] to ensure cleanup happens even if a function panics. For example, `defer mu.Unlock()` ensures the lock is released on all code paths.

## Most Important for Interviews

1. **Why [[sync.WaitGroup]] and [[Mutex]] need pointers** - This is the number one bug to spot in concurrent Go code. Passing by value creates separate counters/locks that don't synchronize anything.

2. **When NOT to use pointers** - The `*[]int` anti-pattern is a red flag in code review. Go convention is to return modified slices, not use pointer to slice.

3. **Pass by value vs pointer** - Understanding that Go always passes by value, but you can pass pointers (which are still copied, but reference the same data).

4. **Nil pointer dereference** - One of the most common runtime panics. Always check `if p != nil` before dereferencing.

5. **Escape analysis** - Why returning `&localVar` is safe in Go (heap allocation) but dangerous in C (stack deallocation).

6. **Pointer receivers** - When methods need to modify the receiver or avoid copying large structs. Also critical for interface satisfaction.

7. **Slice/map/channel internals** - Understanding why these don't need pointers for content modification but do need reassignment for structural changes.
