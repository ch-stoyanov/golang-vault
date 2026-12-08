# Auto-Dereference

**What it is:** Go's syntactic feature that allows using dot notation (`.`) on both struct values and [[pointers]], automatically dereferencing pointers when needed

## Basic Behavior

Go provides a single syntax for accessing struct fields and methods regardless of whether you have a value or a pointer:

> [!example]- Value vs Pointer Access
> ```go
> type Person struct {
>     Name string
>     Age  int
> }
> 
> p := Person{Name: "Alice", Age: 30}
> ptr := &p
> 
> // Both use dot notation:
> fmt.Println(p.Name)    // "Alice" - direct value access
> fmt.Println(ptr.Name)  // "Alice" - automatic dereference
> 
> // Modify via pointer:
> ptr.Age = 31           // Automatically becomes (*ptr).Age
> fmt.Println(p.Age)     // 31 - original modified
> ```

When you write `ptr.Field`, Go internally converts this to `(*ptr).Field`. The pointer is automatically dereferenced before accessing the field. This works for both reading and writing fields.

## Manual vs Automatic Dereference

Go allows both explicit and automatic dereferencing, but the automatic syntax is idiomatic:

> [!example]- Explicit vs Automatic
> ```go
> type Point struct {
>     X, Y float64
> }
> 
> ptr := &Point{X: 3.0, Y: 4.0}
> 
> // Automatic (idiomatic Go):
> fmt.Println(ptr.X)     // 3.0
> ptr.Y = 5.0
> 
> // Manual (verbose, not idiomatic):
> fmt.Println((*ptr).X)  // 3.0
> (*ptr).Y = 5.0
> 
> // Both compile to identical machine code
> ```

Both forms are legal Go and compile to the same code. However, idiomatic Go uses the automatic form (`ptr.Field`). You'll rarely see `(*ptr).Field` in Go codebases unless the author is emphasizing the pointer dereference for documentation purposes.

## Why This Feature Exists

Auto-dereference simplifies code and makes it more flexible. To understand why, consider the alternative from C/C++.

**The C/C++ Problem:**

In C and C++, you must use different operators depending on whether you have a value or a pointer:

> [!example]- C/C++ Syntax (for comparison)
> ```c
> struct Point {
>     float x, y;
> };
> 
> Point p = {3.0, 4.0};
> Point* ptr = &p;
> 
> printf("%f\n", p.x);     // Use . for values
> printf("%f\n", ptr->x);  // Use -> for pointers
> 
> // Using wrong operator causes compile error:
> // ptr.x    ❌ Compile error
> // p->x     ❌ Compile error
> ```

This creates friction: you must remember whether each variable is a value or pointer, and changing between them requires updating all access syntax throughout your code.

**Go's Solution:**

Go uses the same `.` operator for both values and [[pointers]]. The compiler determines whether dereferencing is needed:

> [!example]- Go's Unified Syntax
> ```go
> type Point struct {
>     X, Y float64
> }
> 
> // Change function from value to pointer:
> // Before:
> func process(p Point) {
>     fmt.Println(p.X)  // Works
> }
> 
> // After (optimize to avoid copying):
> func process(p *Point) {
>     fmt.Println(p.X)  // Still works - no syntax change!
> }
> ```

This means you can refactor between passing values and [[pointers]] (for performance or mutation) without changing every field access in your code. The calling syntax remains identical.

## Where Auto-Dereference Applies

Auto-dereference is **not** universal in Go. It only works with the dot operator (`.`), not with bracket indexing (`[]`):

**Works with dot notation:**

> [!example]- Auto-Dereference with Dot Operator
> ```go
> type Person struct {
>     Name string
> }
> 
> func (p *Person) Greet() string {
>     return "Hello, " + p.Name  // ✅ Auto-dereference works
> }
> 
> ptr := &Person{Name: "Bob"}
> fmt.Println(ptr.Name)    // ✅ Auto-dereference works
> ptr.Greet()              // ✅ Auto-dereference works
> ```

**Does NOT work with bracket indexing:**

> [!example]- No Auto-Dereference with Brackets
> ```go
> arr := [3]int{1, 2, 3}
> ptr := &arr
> 
> fmt.Println(ptr[0])      // ❌ Compile error: invalid operation
> fmt.Println((*ptr)[0])   // ✅ Must explicitly dereference
> 
> // Same for slices:
> s := []int{1, 2, 3}
> sPtr := &s
> fmt.Println(sPtr[0])     // ❌ Compile error
> fmt.Println((*sPtr)[0])  // ✅ Must explicitly dereference
> 
> // Same for maps:
> m := map[string]int{"a": 1}
> mPtr := &m
> fmt.Println(mPtr["a"])   // ❌ Compile error
> fmt.Println((*mPtr)["a"]) // ✅ Must explicitly dereference
> ```

**Summary table:**

| Operation | Syntax | Auto-Dereference? |
|-----------|--------|------------------|
| Struct field access | `ptr.Field` | ✅ Yes |
| Method call | `ptr.Method()` | ✅ Yes |
| Array indexing | `ptr[i]` | ❌ No - use `(*ptr)[i]` |
| Slice indexing | `ptr[i]` | ❌ No - use `(*ptr)[i]` |
| Map indexing | `ptr[key]` | ❌ No - use `(*ptr)[key]` |

Auto-dereference **only** works with `.` (dot notation for fields and methods), **not** with `[]` (bracket notation for indexing).

## Slices and Internal Structure

A common source of confusion: [[Slices]] are implemented internally as structs with three fields (`ptr`, `len`, `cap`), but you cannot access these fields directly using dot notation.

> [!example]- Slice Internal Structure (Conceptual)
> ```go
> // This is how slices work internally:
> type slice struct {
>     ptr *array  // Pointer to underlying array
>     len int     // Number of elements
>     cap int     // Capacity
> }
> 
> // But you CANNOT write:
> s := []int{1, 2, 3}
> fmt.Println(s.ptr)  // ❌ Compile error: no field 'ptr'
> fmt.Println(s.len)  // ❌ Compile error: no field 'len'
> 
> // Instead, use built-in functions:
> fmt.Println(len(s))  // ✅ Correct
> fmt.Println(cap(s))  // ✅ Correct
> ```

The internal struct is an implementation detail. From the language perspective, [[Slices]] are not exposed as structs with accessible fields. You access their properties through built-in functions (`len()`, `cap()`) rather than dot notation.

**Why auto-dereference doesn't matter for slice elements:**

When you pass a slice by value, the struct header is copied, but the `ptr` field (pointing to the underlying array) is shared. This is why you can modify slice elements without needing a pointer to the slice itself:

> [!example]- Slice Element Modification
> ```go
> func modify(s []int) {
>     s[0] = 99  // Modifies shared array (no pointer needed)
> }
> 
> original := []int{1, 2, 3}
> modify(original)
> fmt.Println(original)  // [99 2 3] - modified!
> ```

Auto-dereference is irrelevant here because `s[0]` uses bracket notation (not dot notation). The reason modification works is that [[Slices]] contain a pointer to the underlying array internally, so passing the slice by value still shares access to the array data. See [[slices]] for complete details on this behavior.

## Specification Details

The Go specification defines this behavior in the Selectors section:

**Rule 1:** For a value `x` of type `T` or `*T` where `T` is not a pointer or interface type, `x.f` denotes the field or method at the shallowest depth in `T`.

This means the same syntax (`x.f`) works whether `x` is type `T` (value) or `*T` (pointer).

**Rule 3:** As an exception, if the type of `x` is a defined pointer type and `(*x).f` is a valid selector expression denoting a field, `x.f` is shorthand for `(*x).f`.

This explicitly states that `ptr.field` is syntactic sugar for `(*ptr).field`.

**Specification example:**

> [!example]- Go Spec Example
> ```go
> type T2 struct {
>     z int
> }
> 
> var p *T2  // with p != nil
> 
> p.z  // Equivalent to: (*p).z
> ```

The specification confirms that both field access and method calls benefit from automatic dereferencing when using the dot operator. See [[pointers]] for related behavior with [[Method Receivers]].

## Key Takeaways

1. **Same syntax for values and pointers:** Use `ptr.Field` and `value.Field` - Go figures it out.

2. **Idiomatic Go:** Always write `ptr.Field`, never `(*ptr).Field` (unless emphasizing the dereference for documentation).

3. **Limited scope:** Auto-dereference works with `.` (fields and methods) but NOT with `[]` (array/slice/map indexing).

4. **Refactoring friendly:** Can change function parameters from `T` to `*T` without updating field access syntax throughout the function body.

5. **Not magic:** The compiler converts `ptr.Field` to `(*ptr).Field` at compile time - both forms generate identical code.

6. **Nil safety:** Attempting `ptr.Field` where `ptr` is `nil` causes a runtime panic, just like `(*ptr).Field` would. Always check `if ptr != nil` before dereferencing.

The auto-dereference feature is purely syntactic sugar that makes Go code cleaner and more flexible. It doesn't change the underlying semantics - [[pointers]] still need to be valid (non-nil) to access their fields, and the same memory is accessed whether you write `ptr.Field` or `(*ptr).Field`.
