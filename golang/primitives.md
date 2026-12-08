# Primitives

**What it is:** Built-in value types that copy their entire data on assignment, contrasting with composite types like slices and maps that have internal pointer semantics

## Value Type Behavior

Primitive types exhibit true copy-on-assignment - assigning a primitive variable to another copies all the data. Both variables are independent:

> [!example]- Primitive Copy Behavior
> ```go
> x := 42
> y := x
> y = 100
> fmt.Println(x)  // 42 (unchanged)
> fmt.Println(y)  // 100
> ```

This contrasts with [[Slices]] and [[Maps]], which contain internal pointers that create shared state even though Go passes them by value. When you assign a slice to another variable, modifications to elements affect both because they share the underlying array.

## Numeric Types

**Integers:**
- Signed: `int8`, `int16`, `int32`, `int64`, `int` (platform-dependent: 32 or 64 bits)
- Unsigned: `uint8`, `uint16`, `uint32`, `uint64`, `uint` (platform-dependent: 32 or 64 bits)
- Aliases: `byte` (alias for `uint8`), `rune` (alias for `int32`)

**Floating-point:**
- `float32` - 32-bit IEEE-754 floating point
- `float64` - 64-bit IEEE-754 floating point

**Complex:**
- `complex64` - complex number with float32 real and imaginary parts
- `complex128` - complex number with float64 real and imaginary parts

**Platform-dependent types** (`int`, `uint`) match the architecture - 32 bits on 32-bit systems, 64 bits on 64-bit systems. In most modern production code, you're working with 64-bit integers on 64-bit servers.

## Boolean Type

The `bool` type has two possible values: `true` and `false`. Unlike C, integers cannot be used where booleans are expected - `if 1` is a compile error in Go.

## String Type

Strings occupy a special position among primitives - technically a built-in type, but with more complex internal structure. Unlike pure value types (int, bool), [[strings]] are immutable sequences of bytes implemented as a hidden struct with pointer and length.

**Key characteristics:**
- Immutable - cannot modify bytes after creation
- UTF-8 encoded - stores bytes, not characters
- Hidden structure - `{ptr *byte, len int}` not exposed to users
- Cheap passing - copies only 16-byte header, not data
- Zero value `""` - always valid, cannot be nil

See [[strings]] for comprehensive coverage of immutability, UTF-8 encoding, byte vs rune distinction, performance (strings.Builder), and common gotchas.

## Zero Values

Every primitive type has a default [[zero-value-pattern|zero value]] when declared without initialization:

| Type | Zero Value |
|------|------------|
| Numeric types | `0` |
| `bool` | `false` |
| `string` | `""` (empty string) |

**Primitive zero values are always valid and usable.** A zero-value integer can be used in arithmetic, a zero-value bool can be checked in conditionals, and a zero-value string can be safely passed to functions or concatenated. This contrasts with [[Maps]] and [[Channels]], whose zero values (`nil`) require initialization with `make()` before use.

> [!example]- Zero Value Usability
> ```go
> var count int      // 0 - can increment immediately
> var name string    // "" - can append, check len(), pass to functions
> var ready bool     // false - can check in if statement
> 
> // All immediately usable without initialization
> count++
> name = name + "suffix"
> if !ready {
>     fmt.Println("Not ready")
> }
> ```

This property makes primitives follow the [[Zero Value Pattern]], where types are usable without explicit initialization. See [[pointers]] for pass-by-value vs pass-by-reference semantics, [[strings]] for detailed coverage of string internals, and [[Slices]] for how composite types differ from primitives in their copy behavior.
