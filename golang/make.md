# make()

**What it is:** Built-in function that allocates and initializes [[slices]], [[maps]], and [[Channels]] (the only three types it works with).

## Core Concepts

The `make()` function has signature `func make(T, size...) T` and returns a value of type `T`, not a pointer. This contrasts with [[new]], which returns `*T` for any type.

**Why make() exists:** [[slices]], [[maps]], and [[Channels]] have hidden internal structures that must be initialized before use. Their [[zero-value-pattern|zero value]] is `nil`, which isn't usable for maps and channels (nil map panics on write, nil channel blocks forever). The `make()` function allocates these internal structures and returns a ready-to-use value.

**Only works with three types:**
- Slices: allocates hidden backing array and returns slice header `{ptr, len, cap}`
- Maps: allocates hash table structure (pointer to `hmap` in runtime)
- Channels: allocates queue buffer and synchronization primitives (pointer to `hchan` in runtime)

Trying `make(Server)` or `make(int)` produces a compile error — `make()` is restricted to these three types.

## Usage by Type

### Slices

> [!example]- Slice Creation with make()
> ```go
> s := make([]int, 5)      // len=5, cap=5, elements zeroed to 0
> s := make([]int, 0, 10)  // len=0, cap=10, ready to append
> s := make([]int, 5, 3)   // ❌ Compile error: len > cap
> ```

For [[slices]], `make([]T, len, cap)` takes length and optional capacity. If capacity is omitted, it equals length. The allocated backing array has `cap` elements, all zeroed. The returned slice has length `len` (initial accessible elements).

**Common pattern:** Use `make([]T, 0, cap)` when you know the eventual size but want to use `append()` to fill it. This pre-allocates memory, avoiding multiple reallocations.

**Alternative:** For simple cases, `var s []T` (nil slice) works fine with `append()` — [[slices]] are partially [[zero-value-pattern|zero-value usable]].

### Maps

> [!example]- Map Creation with make()
> ```go
> m := make(map[string]int)     // Empty map, ready to use
> m := make(map[string]int, 10) // Capacity hint (optimization)
> 
> // Equivalent to map literal:
> m := map[string]int{}         // Also creates empty map
> ```

For [[maps]], `make(map[K]V)` creates an empty map ready for writes. The optional capacity hint `make(map[K]V, n)` is a performance optimization suggesting initial size — the map still grows dynamically as needed.

**Critical:** Maps are NOT [[zero-value-pattern|zero-value usable]]. A nil map (`var m map[K]V`) panics on write:

```go
var m map[string]int
m["key"] = 42  // ❌ Panic: assignment to entry in nil map
```

You must use `make(map[K]V)` or a map literal `map[K]V{}` before writing.

### Channels

> [!example]- Channel Creation with make()
> ```go
> ch := make(chan int)     // Unbuffered (synchronous)
> ch := make(chan int, 5)  // Buffered (capacity 5)
> ```

For [[Channels]], `make(chan T)` creates an unbuffered channel (synchronous, direct handoff). `make(chan T, n)` creates a buffered channel with capacity `n`.

**Critical:** [[Channels]] are NOT [[zero-value-pattern|zero-value usable]]. A nil channel (`var ch chan int`) blocks forever on send or receive (doesn't panic, just blocks). You must use `make()` to create a usable channel — it's the **only** way to create channels.

## Why make() Returns Value, Not Pointer

Unlike [[new]], which returns `*T`, `make()` returns type `T` itself. This seems counterintuitive for reference types, but it's correct:

**Internal representation:**
- Slices: struct `{ptr *array, len int, cap int}` — contains pointer to backing array
- Maps: pointer to runtime `hmap` structure
- Channels: pointer to runtime `hchan` structure

All three types already contain pointers internally, so passing them by value gives reference semantics. Modifying a slice/map/channel in a function affects the original:

```go
func modify(m map[string]int) {
    m["key"] = 42  // Modifies original map
}

func main() {
    m := make(map[string]int)
    modify(m)
    fmt.Println(m["key"])  // Prints 42
}
```

No need for `*map[K]V` or `*chan T` — the value types already provide shared access to the underlying data.

## Comparison with new()

| Feature | `make(T)` | `new(T)` |
|---------|-----------|----------|
| Works with | Slices, maps, channels only | Any type |
| Returns | `T` (value) | `*T` (pointer) |
| Action | Allocates **and initializes** | Allocates and **zeros** |
| Result | Ready to use | May need initialization |

**Common mistakes:**
- `new([]int)` returns `*[]int` pointing to nil slice (not useful, should use `make([]int, 0)`)
- `new(map[K]V)` returns `*map[K]V` pointing to nil map (not useful, should use `make(map[K]V)`)
- `new(chan T)` returns `*chan T` pointing to nil channel (not useful, should use `make(chan T)`)

These are technically valid but create pointers to nil values, requiring additional dereferencing and initialization. Always use `make()` for slices, maps, and channels.

## Practical Guidance

**Slices:**
- Use `var s []T` + `append()` for simple cases (zero-value usable with append)
- Use `make([]T, len)` when you know exact size and want to index directly
- Use `make([]T, 0, cap)` when you know eventual size but want to append

**Maps:**
- **MUST initialize** before writing (not zero-value usable)
- Use `make(map[K]V)` or map literal `map[K]V{}`
- Capacity hint `make(map[K]V, n)` is optional optimization

**Channels:**
- **MUST use make()** — only way to create channels
- Use `make(chan T)` for unbuffered (synchronous)
- Use `make(chan T, n)` for buffered (asynchronous up to capacity)

## Connection to Zero Value Pattern

The need for `make()` highlights which types violate the [[Zero Value Pattern]]:

**Zero-value usable (no make() needed):**
- [[structs]] — all fields get zero values, struct is immediately usable if fields are zero-value types
- Primitives (`int`, `string`, `bool`) — zero values (0, "", false) are meaningful
- [[Mutex]] and other sync primitives — zero value is unlocked mutex, ready to use

**NOT zero-value usable (require make()):**
- [[maps]] — nil map panics on write, must allocate hash table
- [[Channels]] — nil channel blocks forever, must allocate queue buffer
- [[slices]] (partially usable) — nil slice works with `append()`, but indexing panics

When designing [[structs]], including map or channel fields breaks zero-value usability. See [[Zero Value Pattern]] for lazy initialization techniques using [[sync.Once]] to restore the pattern.
