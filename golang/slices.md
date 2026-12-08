# Slices

**What it is:** A dynamic, resizable view into an underlying array with a three-field header containing pointer, length, and capacity

## Internal Structure (Hidden)

A slice is internally a struct with three fields that point to an underlying array, but this struct is not exposed to user code - you cannot access `s.ptr`, `s.len`, or `s.cap` directly:

> [!example]- Slice Internal Structure
> ```go
> type slice struct {
>     ptr *T     // Pointer to first element of underlying array
>     len int    // Number of accessible elements (s[0] to s[len-1])
>     cap int    // Capacity from ptr to end of array (room to grow)
> }
> ```

**Why hidden:** Safety from manual corruption of critical invariants like `len <= cap`. The abstraction provides cleaner syntax (`s[i]` instead of `s.ptr[i]`) and enables the runtime to optimize or change internal layout across Go versions without breaking user code. Users interact with slices through indexing `s[i]`, functions `len(s)` and `cap(s)`, and the `append()` operation. Note that [[Auto Dereference]] doesn't apply here because slices aren't accessed as structs. This pattern of hiding internal complexity appears in other built-in types like strings, [[maps]], and [[Channels]].

This three-field structure explains all slice behavior - when operations modify which field, and how that creates sharing or independence.

> [!example]- Visualizing Slice Structure
> ```go
> s := make([]int, 3, 5)
> // s.ptr -> [0, 0, 0, ?, ?]  (5-element array)
> // s.len = 3 (can access [0..2])
> // s.cap = 5 (reserved space)
> 
> s[0] = 10  // Modifies array via ptr
> fmt.Println(len(s))  // 3
> fmt.Println(cap(s))  // 5
> ```

## Why Three Fields

The three-field design enables slices to be both efficient and flexible:

**`ptr`** points to the first element in the underlying array. Slicing operations adjust this pointer to reference different starting positions in the same array, enabling cheap subslices without copying data.

**`len`** tracks how many elements you can access. You can index `s[0]` through `s[len-1]`. Accessing beyond `len` causes a panic, even if the element exists in the underlying array within capacity.

**`cap`** tracks reserved space from `ptr` to the end of the array. When `append` needs more room, it checks capacity. If `len < cap`, append reuses the array. If `len == cap`, append allocates a new, larger array.

> [!example]- Length vs Capacity
> ```go
> s := make([]int, 3, 5)
> fmt.Println(s[0])  // ✅ OK - within len
> fmt.Println(s[4])  // ❌ PANIC - beyond len (even though within cap)
> 
> s = append(s, 10)  // Now len=4, still within cap=5
> fmt.Println(s[3])  // ✅ OK - len increased to 4
> ```

## Slices vs Arrays

Arrays are rigid, fixed-size value types:

> [!example]- Array Limitations
> ```go
> var a [3]int    // Type is [3]int
> var b [5]int    // Type is [5]int - DIFFERENT type!
> 
> // Cannot write generic function for both:
> func sum(arr [3]int) int {  // Only works for [3]int
>     total := 0
>     for _, v := range arr {
>         total += v
>     }
>     return total
> }
> 
> sum(a)  // ✅ OK
> sum(b)  // ❌ Compile error: [5]int cannot be used as [3]int
> ```

Arrays are true copy-on-assignment - assigning or passing an array copies all elements:

> [!example]- Array Copy Behavior
> ```go
> a := [3]int{1, 2, 3}
> b := a           // Copies all 3 elements
> b[0] = 99
> fmt.Println(a)   // [1 2 3] (unchanged)
> fmt.Println(b)   // [99 2 3]
> ```

**Slices are flexible** - same type regardless of length:

> [!example]- Slice Flexibility
> ```go
> func sum(s []int) int {  // Works for any length
>     total := 0
>     for _, v := range s {
>         total += v
>     }
>     return total
> }
> 
> s1 := []int{1, 2, 3}
> s2 := []int{1, 2, 3, 4, 5}
> sum(s1)  // ✅ OK
> sum(s2)  // ✅ OK - same function handles both
> ```

**Every slice has an underlying array.** You work with slices, Go manages arrays. When you create a slice, Go allocates an array and gives you a slice header pointing to it.

## Pass-by-Value Creates Shared State

Go passes slices by value - the 24-byte header (on 64-bit systems) is copied to the function. However, the `ptr` field in that copy points to the same underlying array, creating shared state:

> [!example]- Pass-by-Value Shares Array
> ```go
> func modify(s []int) {
>     s[0] = 999  // Modifies SHARED array via copied ptr
> }
> 
> original := []int{1, 2, 3}
> modify(original)
> fmt.Println(original)  // [999 2 3] - changed!
> ```

This contrasts sharply with [[primitives]], where pass-by-value creates complete independence:

> [!example]- Primitive Pass-by-Value (No Sharing)
> ```go
> func modify(n int) {
>     n = 999  // Modifies COPY only
> }
> 
> x := 42
> modify(x)
> fmt.Println(x)  // 42 (unchanged)
> ```

**Why the difference?** Primitives like `int` contain all their data in the variable itself. Slices contain a pointer to external data. Copying the header copies the pointer, and both pointers reference the same array.

## Slice Creation

**`make([]T, len, cap)`** creates a slice with specified length and capacity:

> [!example]- Make with Length and Capacity
> ```go
> s := make([]int, 3, 5)
> // Creates 5-element array: [0, 0, 0, 0, 0]
> // s.ptr -> array[0]
> // s.len = 3 (can access [0..2])
> // s.cap = 5
> 
> fmt.Println(s)       // [0 0 0]
> fmt.Println(len(s))  // 3
> fmt.Println(cap(s))  // 5
> ```

**`make([]T, len)`** creates a slice where capacity equals length:

> [!example]- Make with Length Only
> ```go
> s := make([]int, 3)
> // Same as: make([]int, 3, 3)
> // Creates 3-element array: [0, 0, 0]
> // s.len = 3, s.cap = 3
> ```

**Slice literal `[]T{values}`** creates a slice from specified values:

> [!example]- Slice Literal
> ```go
> s := []int{1, 2, 3}
> // Creates 3-element array: [1, 2, 3]
> // s.len = 3, s.cap = 3
> ```

**`var s []T`** creates a nil slice - the zero value for slice types:

> [!example]- Nil Slice
> ```go
> var s []int
> // s.ptr = nil
> // s.len = 0
> // s.cap = 0
> 
> fmt.Println(s == nil)  // true
> fmt.Println(len(s))    // 0
> fmt.Println(cap(s))    // 0
> ```

## Append Behavior

The `append` function has critical dual behavior depending on capacity:

**Within capacity** - reuses the array, increments len, ptr unchanged:

> [!example]- Append Within Capacity
> ```go
> s := make([]int, 3, 5)  // len=3, cap=5
> fmt.Printf("Before: ptr=%p len=%d cap=%d\n", s, len(s), cap(s))
> // Before: ptr=0xc0000b4000 len=3 cap=5
> 
> s = append(s, 10)
> fmt.Printf("After:  ptr=%p len=%d cap=%d\n", s, len(s), cap(s))
> // After:  ptr=0xc0000b4000 len=4 cap=5
> // Same pointer - reused array
> ```

**Exceeds capacity** - allocates new array, copies data, updates ptr:

> [!example]- Append Exceeds Capacity
> ```go
> s := make([]int, 3, 3)  // len=3, cap=3 (no room)
> fmt.Printf("Before: ptr=%p len=%d cap=%d\n", s, len(s), cap(s))
> // Before: ptr=0xc0000b4020 len=3 cap=3
> 
> s = append(s, 10)
> fmt.Printf("After:  ptr=%p len=%d cap=%d\n", s, len(s), cap(s))
> // After:  ptr=0xc0000b6000 len=4 cap=6
> // Different pointer - new array allocated
> ```

**Critical: Always assign the result.** The `ptr` field can change, so you must write `s = append(s, value)`. If you don't assign, you're working with a stale header pointing to the old array:

> [!example]- Must Assign Append Result
> ```go
> s := []int{1, 2, 3}
> append(s, 4)     // ❌ WRONG - s unchanged
> fmt.Println(s)   // [1 2 3]
> 
> s = append(s, 4) // ✅ CORRECT
> fmt.Println(s)   // [1 2 3 4]
> ```

## Capacity Growth Strategy

When append needs to grow beyond capacity, it doesn't grow by one element. Go uses a threshold-based strategy:

**Below 256 elements** - doubles capacity (100% growth):

> [!example]- Capacity Doubling
> ```go
> s := make([]int, 0, 1)
> for i := 0; i < 10; i++ {
>     s = append(s, i)
>     fmt.Printf("len=%d cap=%d\n", len(s), cap(s))
> }
> // Output:
> // len=1 cap=1
> // len=2 cap=2  (doubled)
> // len=3 cap=4  (doubled)
> // len=4 cap=4
> // len=5 cap=8  (doubled)
> // len=6 cap=8
> // len=7 cap=8
> // len=8 cap=8
> // len=9 cap=16 (doubled)
> // len=10 cap=16
> ```

**At or above 256 elements** - grows approximately 25% each time:

The formula changes at the 256-element threshold. Smaller slices double to minimize repeated allocations. Larger slices grow more conservatively to avoid wasting memory.

**Why pre-allocating helps:**

> [!example]- Pre-allocation Avoids Reallocations
> ```go
> // Bad - many reallocations
> s := []int{}
> for i := 0; i < 1000; i++ {
>     s = append(s, i)  // Reallocates ~10 times
> }
> 
> // Good - one allocation
> s := make([]int, 0, 1000)
> for i := 0; i < 1000; i++ {
>     s = append(s, i)  // Never reallocates
> }
> ```

When you know the final size, using `make([]T, 0, expectedSize)` allocates the full capacity upfront, avoiding all reallocations.

## Slicing Operations

The slice expression `a[low:high]` creates a new slice header pointing to the same array:

> [!example]- Slicing Creates New Header
> ```go
> a := []int{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
> b := a[2:5]  // Elements [2, 3, 4]
> 
> // b.ptr = &a[2] (points to element 2 of a's array)
> // b.len = 3 (high - low = 5 - 2)
> // b.cap = 8 (cap(a) - low = 10 - 2)
> 
> fmt.Println(b)       // [2 3 4]
> fmt.Println(len(b))  // 3
> fmt.Println(cap(b))  // 8 (from position 2 to end of array)
> ```

**Capacity calculation** for `a[low:high]` is `cap(a) - low` because capacity measures from the new starting position (`ptr`) to the end of the original array.

**Modifications are shared** because both slices point to the same array:

> [!example]- Slicing Shares Array
> ```go
> a := []int{0, 1, 2, 3, 4}
> b := a[1:4]  // [1, 2, 3]
> 
> b[0] = 99    // Modifies element a[1]
> fmt.Println(a)  // [0 99 2 3 4]
> fmt.Println(b)  // [99 2 3]
> ```

**Append can overwrite original's elements** when the sliced slice has remaining capacity:

> [!example]- Append to Sliced Slice Overwrites Original
> ```go
> a := []int{0, 1, 2, 3, 4}
> b := a[0:3]  // [0, 1, 2], but cap=5 (remaining capacity!)
> 
> b = append(b, 99)  // Overwrites a[3]
> 
> fmt.Println(a)  // [0 1 2 99 4] - a[3] changed!
> fmt.Println(b)  // [0 1 2 99]
> ```

This happens because `b` has `cap=5` (from position 0 to end of array). When `append` sees `len(b)=3 < cap(b)=5`, it reuses the array, writing to position 3 - which is also `a[3]`.

**When append reallocates, slices become independent:**

> [!example]- Reallocation Creates Independence
> ```go
> a := []int{0, 1, 2}
> b := a[0:3]  // cap=3 (no remaining capacity)
> 
> b = append(b, 99)  // Forces reallocation (len=cap)
> 
> // Now b points to NEW array
> b[0] = 777
> fmt.Println(a)  // [0 1 2] (unchanged)
> fmt.Println(b)  // [777 1 2 99]
> ```

**The gotcha:** You don't always know when append will reallocate. Whether slices share or become independent depends on capacity, which isn't always visible in the code.

## Three-Index Slicing

The three-index slice operation `a[low:high:max]` allows limiting the capacity of the resulting slice:

> [!example]- Three-Index Slice Syntax
> ```go
> a := []int{0, 1, 2, 3, 4, 5}
> b := a[1:4:4]  // low=1, high=4, max=4
> 
> // b.ptr = &a[1]
> // b.len = high - low = 4 - 1 = 3
> // b.cap = max - low = 4 - 1 = 3
> 
> fmt.Println(b)       // [1 2 3]
> fmt.Println(len(b))  // 3
> fmt.Println(cap(b))  // 3 (limited by max)
> ```

**Capacity formula:** `cap = max - low` instead of `cap = cap(a) - low`.

By setting `max = high`, you create a slice with `len = cap`, forcing any append to reallocate immediately:

> [!example]- Forcing Reallocation with Three-Index Slice
> ```go
> a := []int{0, 1, 2, 3, 4, 5}
> b := a[1:4:4]  // len=3, cap=3
> 
> b = append(b, 99)  // MUST reallocate (len=cap)
> 
> // b now points to new array
> b[0] = 777
> fmt.Println(a)  // [0 1 2 3 4 5] (unchanged)
> fmt.Println(b)  // [777 2 3 99]
> ```

**Common pattern: `a[low:high:high]`** creates a slice where capacity equals length, guaranteeing that the first append will create an independent array. This solves the "sometimes shares, sometimes doesn't" problem by forcing immediate independence.

**Important: Three-index slicing doesn't prevent modification sharing.** Both slices still point to the same array until append reallocates:

> [!example]- Modification Sharing Persists
> ```go
> a := []int{0, 1, 2, 3, 4}
> b := a[0:3:3]  // len=3, cap=3
> 
> b[0] = 99      // Still modifies shared array
> fmt.Println(a) // [99 1 2 3 4] - changed!
> 
> // Only append creates independence
> b = append(b, 777)
> b[1] = 888
> fmt.Println(a) // [99 1 2 3 4] - now unchanged
> fmt.Println(b) // [99 888 2 777]
> ```

## Copy Function

The `copy(dst, src)` function provides true independence by copying elements from source to destination:

> [!example]- Copy Creates Independent Slices
> ```go
> a := []int{1, 2, 3}
> b := make([]int, len(a))
> copy(b, a)  // Copies elements from a to b
> 
> b[0] = 99
> fmt.Println(a)  // [1 2 3] (unchanged)
> fmt.Println(b)  // [99 2 3]
> ```

The `copy` function returns the number of elements copied, which is `min(len(dst), len(src))`:

> [!example]- Copy Returns Count
> ```go
> src := []int{1, 2, 3, 4, 5}
> dst := make([]int, 3)
> n := copy(dst, src)  // Copies first 3 elements
> 
> fmt.Println(n)    // 3
> fmt.Println(dst)  // [1 2 3]
> ```

**When to use copy:**
1. Need to modify both slices independently
2. Passing slice to another [[Goroutine]] (concurrent access to shared array is unsafe)
3. Want to preserve original while experimenting with modifications

**Performance note:** `copy` allocates destination memory and copies all elements. For large slices, this is more expensive than slicing (which just creates a new header). Only use copy when independence is required.

## Nil vs Empty Slice

Go distinguishes between nil slices and empty slices, though they behave identically in 99% of cases:

**Nil slice** - zero value with all fields zero:

> [!example]- Nil Slice
> ```go
> var s []int
> // s.ptr = nil
> // s.len = 0
> // s.cap = 0
> 
> fmt.Println(s == nil)  // true
> ```

**Empty slice** - non-nil pointer, zero length:

> [!example]- Empty Slice
> ```go
> s := []int{}
> // s.ptr = <non-nil address>
> // s.len = 0
> // s.cap = 0
> 
> fmt.Println(s == nil)  // false
> ```

**Identical behavior for most operations:**

> [!example]- Nil and Empty Behave Identically
> ```go
> var nil_slice []int
> empty_slice := []int{}
> 
> // Both safe for append
> nil_slice = append(nil_slice, 1)    // ✅ Works
> empty_slice = append(empty_slice, 1) // ✅ Works
> 
> // Both safe for range
> for _, v := range nil_slice {}    // ✅ Works (no iterations)
> for _, v := range empty_slice {}  // ✅ Works (no iterations)
> 
> // Both return len=0
> fmt.Println(len(nil_slice))    // 0
> fmt.Println(len(empty_slice))  // 0
> 
> // Both panic on indexing
> fmt.Println(nil_slice[0])   // ❌ PANIC
> fmt.Println(empty_slice[0]) // ❌ PANIC
> ```

**The one difference - JSON encoding:**

> [!example]- JSON Encoding Difference
> ```go
> type Response struct {
>     Items []string
> }
> 
> r1 := Response{Items: nil}
> json1, _ := json.Marshal(r1)
> fmt.Println(string(json1))  // {"Items":null}
> 
> r2 := Response{Items: []string{}}
> json2, _ := json.Marshal(r2)
> fmt.Println(string(json2))  // {"Items":[]}
> ```

**Idiomatic Go:** Use nil slice by default (`var s []int`). Only create empty slice (`[]int{}`) when you specifically need non-nil for JSON encoding or API contracts that distinguish `null` from `[]`.

## Key Gotchas

**1. Append can reallocate unpredictably** - Whether append reuses or reallocates depends on capacity, which isn't always visible:

> [!example]- Hidden Reallocation
> ```go
> func process(s []int) {
>     // You don't know if this reallocates or reuses
>     s = append(s, 99)
> }
> ```

**2. Slicing shares arrays** - Both slices point to the same array, so modifications affect both:

> [!example]- Unexpected Sharing
> ```go
> a := []int{1, 2, 3, 4, 5}
> b := a[1:3]  // [2, 3]
> b[0] = 99
> fmt.Println(a)  // [1 99 3 4 5] - surprise!
> ```

**3. Append to sliced slice can overwrite original** - If the sliced slice has remaining capacity:

> [!example]- Append Overwrites
> ```go
> a := []int{1, 2, 3, 4, 5}
> b := a[0:2]         // [1, 2], but cap=5
> b = append(b, 99)   // Overwrites a[2]
> fmt.Println(a)      // [1 2 99 4 5]
> ```

These gotchas all stem from the three-field structure. Understanding when operations modify `ptr`, `len`, or `cap` explains when sharing happens and when independence emerges. See [[pointers]] for why the `ptr` field creates shared state, and [[Zero Value Pattern]] for how nil slices remain usable despite having zero values in all fields.
