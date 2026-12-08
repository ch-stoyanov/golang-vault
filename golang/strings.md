**What it is:** Immutable sequences of bytes, typically UTF-8 encoded text, implemented as a hidden struct with pointer and length

## Immutability

Strings cannot be modified after creation. Any apparent modification creates a new string in a different memory location:

> [!example]- String Immutability
> ```go
> s := "hello"
> s[0] = 'H'  // ❌ Compile error: cannot assign to s[0]
> s = "Hello" // ✅ Reassigns variable to new string
> ```

**Why immutable:** Enables safe memory sharing between variables. Multiple string variables can point to the same underlying byte array without risk of one modification affecting another. This allows cheap substrings - when you slice a string with `s[1:5]`, the result shares the original's memory, requiring only a new header.

## Internal Structure (Hidden)

Like [[Slices]], [[maps]], and [[Channels]], strings hide their internal structure behind clean syntax. The string type is implemented as a two-field struct:

> [!example]- String Internal Structure (Hidden)
> ```go
> // User code cannot access this - hidden by compiler
> type string struct {
>     ptr *byte  // Pointer to byte data
>     len int    // Number of bytes
> }
> ```

**Why hidden:** The abstraction guarantees immutability by preventing direct pointer access. Users interact through indexing `s[i]` and `len()`, not struct fields. This pattern appears across Go's built-in types - implementation flexibility without breaking user code.

**Size:** String variables occupy 16 bytes on 64-bit systems (8-byte pointer + 8-byte length), regardless of the actual string data size. This is what's copied when passing strings to functions - not the data itself.

This structure explains key behaviors:

1. **O(1) length** - `len(s)` returns the length field, no byte-counting required
2. **Can contain null bytes** - Not null-terminated like C strings, so `"\x00"` is valid data
3. **Cheap substrings** - `s[1:5]` creates a new header pointing to existing data, no allocation
4. **Cheap passing** - Function calls copy only 16 bytes, not the entire string data

## Bytes vs Characters

Strings store bytes, not characters. UTF-8 encoding means one Unicode character can be 1-4 bytes:

- ASCII: 1 byte per character (`'h'`, `'A'`, `'7'`)
- Non-ASCII Latin: 2 bytes (`'é'`, `'ñ'`)
- Chinese/Japanese: 3 bytes (`'世'`, `'界'`)
- Emoji: 4 bytes (`'😀'`)

> [!example]- UTF-8 Byte Counting
> ```go
> s := "Hello世界"
> fmt.Println(len(s))                    // 11 bytes (5 + 3 + 3)
> fmt.Println(utf8.RuneCountInString(s)) // 7 characters
> fmt.Println(s[5])                      // First byte of '世', not the character
> ```

**Critical gotcha:** `len(s)` returns bytes, not character count. Indexing `s[i]` returns a byte, which may be mid-character for multi-byte encodings.

## Types: byte vs rune

Go provides two types for string element access:

**`byte`** is an alias for `uint8` (1 byte). Used for ASCII and raw binary data. Indexing a string returns bytes:

> [!example]- Byte Indexing
> ```go
> s := "hello"
> b := s[0]    // byte (uint8)
> fmt.Printf("%T %d %c\n", b, b, b)  // uint8 104 h
> ```

**`rune`** is an alias for `int32` (4 bytes). Represents a Unicode code point (one character). Range loops over strings decode UTF-8 and yield runes:

> [!example]- Rune Iteration
> ```go
> s := "Hello世界"
> 
> // ❌ WRONG: Byte indexing breaks multi-byte characters
> for i := 0; i < len(s); i++ {
>     fmt.Printf("%c ", s[i])  // Produces garbage for '世界'
> }
> 
> // ✅ CORRECT: Range decodes UTF-8 to runes
> for i, r := range s {
>     fmt.Printf("Position %d: %c\n", i, r)
> }
> // Output:
> // Position 0: H
> // Position 1: e
> // Position 2: l
> // Position 3: l
> // Position 4: o
> // Position 5: 世 (i jumps by 3 bytes)
> // Position 8: 界 (i jumps by 3 bytes)
> ```

Notice the index `i` doesn't increment by 1 each iteration - it jumps by the byte-width of each character. Range iteration correctly handles UTF-8 decoding.

**Go has no `char` type** - use `byte` for ASCII/binary data, `rune` for Unicode characters.

## Operations

**Passing strings:** Cheap - copies only the 16-byte header (pointer + length), not the data itself.

**Substring `s[i:j]`:** Cheap - creates new header pointing to the same underlying bytes. No allocation unless the substring is later modified (which requires creating an entirely new string).

**Concatenation `s1 + s2`:** Expensive - allocates new memory, copies both strings' bytes. Each concatenation allocates.

**Indexing `s[i]`:** Returns a byte (not a character). Can break multi-byte UTF-8 characters.

> [!example]- Substring Memory Sharing
> ```go
> s := "hello world"
> sub := s[0:5]  // "hello" - shares memory with s, no allocation
> // sub.ptr points into s's data, sub.len = 5
> ```

**GC consideration:** Substrings hold references to the full original string. If you slice one small piece from a giant string, the entire original stays in memory until the substring is garbage collected. To release the original, explicitly copy: `sub = string([]byte(s[0:5]))`.

## String ↔ []byte Conversion

Both `[]byte(s)` and `string(b)` perform data copies:

> [!example]- String/Byte Slice Conversion
> ```go
> s := "hello"
> b := []byte(s)     // COPIES bytes to new slice
> b[0] = 'H'         // Modifies slice, doesn't affect s
> fmt.Println(s)     // "hello" (unchanged)
> fmt.Println(string(b))  // "Hello" (COPIES slice to new string)
> ```

**Why copy:** Strings are immutable, [[slices]] are mutable. Sharing memory would violate immutability. The copy ensures safety.

**Practical use:**
- Convert to `[]byte` for I/O operations (network, files)
- Convert to `[]rune` for character-level text manipulation (correctly handles UTF-8)

## Performance: String Concatenation

Concatenating strings in loops is O(n²) - each `+=` allocates a new string and copies all previous data:

> [!example]- String Builder for Performance
> ```go
> // ❌ BAD: O(n²) - each += allocates and copies everything
> var s string
> for i := 0; i < 1000; i++ {
>     s += "a"  // Iteration 1: allocate 1 byte
>               // Iteration 2: allocate 2 bytes, copy previous 1
>               // Iteration 3: allocate 3 bytes, copy previous 2
>               // ... 1+2+3+...+1000 = 500,500 bytes copied
> }
> 
> // ✅ GOOD: O(n) - pre-allocates buffer, writes once
> var sb strings.Builder
> sb.Grow(1000)  // Pre-allocate (optional but recommended)
> for i := 0; i < 1000; i++ {
>     sb.WriteString("a")  // Append to buffer
> }
> s := sb.String()  // Single allocation/copy at end
> ```

**Rule:** Always use `strings.Builder` for constructing strings in loops. The builder maintains a growable internal buffer and performs a single allocation at the end when calling `.String()`.

## String Literals

String literals in source code are stored in the compiled binary's read-only section. They're allocated once at program startup:

> [!example]- String Literal Storage
> ```go
> s1 := "hello"
> s2 := "hello"
> // Compiler MAY intern identical literals (same memory address)
> // But this is an optimization, not guaranteed
> 
> s3 := "hel" + "lo"  // Runtime concatenation - allocates new memory
> ```

**Interning:** The compiler may optimize identical literals to share memory, but this is an implementation detail. Runtime string operations always allocate new memory.

## Zero Value & Comparison

The zero value of a string is `""` (empty string). **Strings can never be `nil`** - this contrasts with [[slices]], [[maps]], and [[Channels]], which can be `nil`:

> [!example]- String Zero Value
> ```go
> var s string
> fmt.Println(s == "")     // true
> fmt.Println(len(s))      // 0
> if s == nil {            // ❌ Compile error: cannot compare string to nil
> }
> 
> // Empty string internal: {ptr: nil, len: 0}
> // Still a valid string, not nil
> ```

String comparison is byte-by-byte lexicographic (dictionary order):

> [!example]- String Comparison
> ```go
> "a" < "b"        // true
> "abc" < "abd"    // true (compares byte-by-byte)
> "世" > "界"       // true (compares UTF-8 bytes)
> ```

Because strings are comparable, they can be used as [[maps]] keys. The [[Zero Value Pattern]] applies - zero-value strings are immediately usable without initialization.

## Common Gotchas

**1. Slicing by bytes can break UTF-8:**

> [!example]- UTF-8 Slicing Gotcha
> ```go
> s := "Hello世界"
> sub := s[0:7]  // Cuts through middle of '世' (bytes 5-7)
> fmt.Println(sub)  // "Hello世" - might display replacement character �
> 
> // Safe character-based slicing:
> runes := []rune(s)
> sub = string(runes[0:6])  // First 6 characters
> ```

**2. Cannot take address of string element:**

> [!example]- No Address-of Element
> ```go
> s := "hello"
> ptr := &s      // ✅ Address of string variable (type *string)
> ptr := &s[0]   // ❌ Compile error: cannot take address of s[0]
> 
> // If you need pointer to bytes, convert to slice:
> b := []byte(s)
> ptr := &b[0]   // ✅ Address of first byte (type *byte)
> ```

This limitation maintains immutability - exposing element addresses would allow mutation via [[pointers]].

**3. Substring holds reference to full original:**

> [!example]- Substring Memory Leak
> ```go
> func processFirstWord(text string) string {
>     // text might be 1GB log file contents
>     word := strings.Split(text, " ")[0]
>     return word  // ❌ Keeps entire 1GB in memory!
> }
> 
> // Fix: explicitly copy to release original
> func processFirstWord(text string) string {
>     word := strings.Split(text, " ")[0]
>     return string([]byte(word))  // ✅ Copies word, releases original
> }
> ```

**4. `len()` counts bytes, not characters:**

Already covered above, but worth repeating - use `utf8.RuneCountInString()` for character count.

## Contrast with Other Types

Unlike [[primitives]] (int, bool) which have true value semantics, strings have hidden pointer structure like [[slices]]. The key differences:

- [[slices]]: Mutable, can modify elements, three-field header (ptr, len, cap)
- Strings: Immutable, cannot modify elements, two-field header (ptr, len)
- [[maps]] & [[Channels]]: Require [[make]] for initialization, zero value is `nil` (unusable)
- Strings: Zero value `""` is valid, don't use [[make]] or [[new]]

See [[pointers]] for why `&s[0]` is illegal, and [[Zero Value Pattern]] for why empty strings are immediately usable.
