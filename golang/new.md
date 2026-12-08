# new()

**What it is:** Built-in function that allocates memory for any type, zeros it, and returns a pointer to that memory.

## Signature

```go
func new(T) *T
```

Takes a type, returns a pointer to a zero-valued instance of that type.

## What new() Does

1. **Allocates memory** for type `T`
2. **Zeros the memory** (sets all bytes to zero, giving the [[zero-value-pattern|zero value]])
3. **Returns a pointer** `*T` to that memory

Works with **any type**: [[primitives]], [[structs]], arrays, etc.

## Examples

**With structs:**
```go
type Server struct {
    port int
    name string
}

s := new(Server)  // *Server with port=0, name=""
s.port = 8080     // Assign fields after creation
```

**With primitives:**
```go
p := new(int)     // *int pointing to 0
fmt.Println(*p)   // 0

*p = 42           // Modify through pointer
fmt.Println(*p)   // 42
```

**With slices/maps (not useful):**
```go
ps := new([]int)           // *[]int pointing to nil slice
pm := new(map[string]int)  // *map[string]int pointing to nil map

// These are pointers to nil - still can't use without further initialization!
*ps = make([]int, 0)       // Would need to dereference and assign
*pm = make(map[string]int) // More complex than just using make() directly
```

## Equivalent: &T{} Composite Literal

The `&T{}` syntax produces the **exact same result** as `new(T)`:

```go
new(Server)    // *Server with zero fields
&Server{}      // *Server with zero fields (IDENTICAL)
```

**But `&T{}` is more flexible:**
```go
&Server{port: 8080, name: "api"}  // Can initialize fields
new(Server)                        // Cannot initialize fields (always zero)
```

This is why `&T{}` is **strongly preferred** in idiomatic Go code.

## new() vs &T{}

| Feature | `new(T)` | `&T{}` |
|---------|----------|--------|
| Returns | `*T` | `*T` |
| Zero value | ✅ Yes | ✅ Yes (if no fields specified) |
| Can initialize fields | ❌ No | ✅ Yes |
| Readability | Less clear | More explicit |
| Idiomatic | ❌ Rare | ✅ Preferred |

**Syntax note:** You cannot use `&` on primitive literals:
```go
&42        // ❌ Compile error: cannot take address of 42
new(int)   // ✅ Works
```

## When new() Is Used

**Very rarely in practice.** Two cases where `new()` might appear:

**1. Generic code (cannot use &T{} syntax):**
```go
func allocate[T any]() *T {
    return new(T)  // Only option in generics
}
```

**2. Pointer to primitive (uncommon):**
```go
p := new(int)  // Slightly cleaner than var x int; p := &x
```

But even for primitives, most code just uses values directly rather than pointers.

## Bottom Line

**In practice:** You'll almost never write `new()` in real Go code. For [[structs]], always use `&T{}` (more flexible, idiomatic). For [[primitives]], rarely need pointers at all. `new()` exists for completeness and generic code, but `&T{}` replaced it for everyday use.

When you see `new()` in code, it's usually:
- Legacy code (written before composite literals existed)
- Generic functions (where `&T{}` syntax doesn't work)
- Someone unfamiliar with Go idioms

## Connection to make()

Unlike [[make]], which only works with [[Slices]], [[maps]], and [[Channels]], `new()` works with any type. But `new()` only allocates and zeros - it doesn't initialize internal structures. See [[make]] for types that need initialization beyond zero values.
