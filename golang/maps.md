# Maps

**What it is:** Dynamic key-value data structure implemented as a hash table with automatic growth

## Internal Structure (Hidden)

Unlike [[Slices]] which have a three-field header (pointer, length, capacity), a map variable is a **single pointer** to a complex runtime hash table structure (called `hmap`) that is not exposed to users. The hash table internally contains buckets, overflow chains, growth metadata, hash seed, and element type information, but users never access these fields:

> [!example]- Map Variable Points to Hash Table
> ```go
> // Conceptually:
> type mapHeader struct {
>     ptr *hashTable  // Single pointer to hash table
> }
> 
> // Your map variable:
> m := make(map[string]int)
> // m is just a pointer to the hash table
> ```

**Why hidden:** The hash table implementation can evolve across Go versions - changing bucket sizes, hash algorithms, and growth strategies - without breaking user code. Users interact exclusively through map operations like `m[key]`, `len(m)`, and `delete(m, key)`, never accessing internal fields. This abstraction is crucial for concurrency safety, as manual access to locks, queues, or bucket structures would break the language's synchronization guarantees. This pattern of hiding internal complexity is consistent with [[Slices]], strings, and [[Channels]].

This single-pointer design means that like [[Slices]], maps exhibit pointer semantics even though Go passes them by value. When you pass a map to a function, you're passing the pointer by value - the copy points to the same hash table, creating shared state:

> [!example]- Pass-by-Value Creates Shared State
> ```go
> func modify(m map[string]int) {
>     m["key"] = 42  // Modifies SHARED hash table via copied pointer
> }
> 
> original := make(map[string]int)
> original["key"] = 1
> 
> modify(original)
> fmt.Println(original["key"])  // 42 - changed!
> ```

The pointer copy references the same underlying hash table, so modifications in the function affect the original. This mirrors [[Slices]] behavior where the copied header's `ptr` field points to the same array.

## Map Creation

Go provides three ways to create maps, each with different behavior:

**`make(map[K]V)` - empty allocated map:**

> [!example]- Make Creates Empty Map
> ```go
> m := make(map[string]int)
> // Creates hash table, ready to use
> // Can read (returns zero values)
> // Can write (adds entries)
> 
> fmt.Println(m["missing"])  // 0 (returns zero value)
> m["key"] = 42              // ✅ Works - adds entry
> ```

**`map[K]V{k: v, ...}` - literal with initial values:**

> [!example]- Map Literal
> ```go
> m := map[string]int{
>     "Alice": 25,
>     "Bob":   30,
> }
> // Creates hash table with two entries
> // Immediately usable for read and write
> ```

**`var m map[K]V` - nil map (zero value):**

> [!example]- Nil Map Behavior
> ```go
> var m map[string]int
> // m == nil (zero value)
> // Can read (returns zero values)
> // CANNOT write (panics!)
> 
> fmt.Println(m["missing"])  // 0 - reading works!
> fmt.Println(len(m))        // 0
> 
> m["key"] = 42  // ❌ PANIC: assignment to entry in nil map
> ```

**Comparison table:**

| Creation Method | Allocated? | Can Read? | Can Write? | Use Case |
|-----------------|------------|-----------|------------|----------|
| `make(map[K]V)` | ✅ Yes | ✅ Yes | ✅ Yes | Standard initialization |
| `map[K]V{...}` | ✅ Yes | ✅ Yes | ✅ Yes | Known initial data |
| `var m map[K]V` | ❌ No (nil) | ✅ Yes (returns zero) | ❌ Panic | Zero value, must initialize before write |

The nil map vs empty map distinction matters. Reading from nil maps is safe (returns [[zero-value-pattern|zero values]]), but writing panics. This commonly causes bugs in struct fields:

> [!example]- Nil Map in Struct Field
> ```go
> type Cache struct {
>     data map[string]string  // Nil until initialized!
> }
> 
> c := Cache{}
> c.data["key"] = "value"  // ❌ PANIC: nil map
> 
> // Fix: Initialize in constructor
> func NewCache() *Cache {
>     return &Cache{
>         data: make(map[string]string),
>     }
> }
> ```

## Key Requirements

Map keys must be **comparable** - they must support the equality operators `==` and `!=`. The Go spec defines this requirement: "The comparison operators == and != must be fully defined for operands of the key type; thus the key type must not be a function, map, or slice."

**Valid key types:**

> [!example]- Valid Map Keys
> ```go
> // Primitives - all comparable
> map[int]string
> map[float64]string
> map[string]int
> map[bool]string
> 
> // Pointers - compared by address
> map[*User]string
> 
> // Structs - if all fields comparable
> type Point struct {
>     X, Y int  // Both int (comparable)
> }
> map[Point]string  // ✅ Valid
> 
> // Arrays - if element type comparable
> map[[3]int]string  // ✅ Valid - [3]int is comparable
> ```

**Invalid key types:**

> [!example]- Invalid Map Keys
> ```go
> // Slices - not comparable
> map[[]int]string  // ❌ Compile error: invalid map key type []int
> 
> // Maps - not comparable
> map[map[string]int]string  // ❌ Compile error
> 
> // Functions - not comparable
> map[func()]string  // ❌ Compile error
> 
> // Structs containing non-comparable fields
> type Container struct {
>     Items []int  // Slice field!
> }
> map[Container]string  // ❌ Compile error: invalid map key type
> ```

**The recursive rule:** For nested types, **all fields at all levels** must be comparable:

> [!example]- Recursive Comparability
> ```go
> type Address struct {
>     Street string
>     City   string
> }
> 
> type Person struct {
>     Name    string
>     Age     int
>     Address Address  // Struct with comparable fields
> }
> 
> map[Person]string  // ✅ Valid - all fields at all levels comparable
> 
> // But if Address contained a slice:
> type Address struct {
>     Lines []string  // Slice field!
>     City  string
> }
> 
> map[Person]string  // ❌ Invalid - nested slice breaks comparability
> ```

**Float keys - technically valid but dangerous:**

> [!example]- Float Keys (Avoid)
> ```go
> m := make(map[float64]string)
> 
> // Floating point precision issues
> x := 0.1 + 0.2
> y := 0.3
> 
> m[x] = "from addition"
> m[y] = "direct"
> 
> fmt.Println(len(m))  // Might be 2 due to precision!
> // x and y might not be exactly equal
> ```

Floating point keys are legal but problematic due to precision. Prefer integer keys or string representations when possible.

## Map Operations

### Access - Reading Values

The simple access form `value := m[key]` returns the value if the key exists, or the [[zero-value-pattern|zero value]] if the key is missing:

> [!example]- Simple Map Access
> ```go
> m := map[string]int{"Alice": 25}
> 
> age := m["Alice"]   // 25 (key exists)
> age = m["Bob"]      // 0 (key missing, returns zero value)
> ```

This creates ambiguity: you can't distinguish "key missing" from "value is zero":

> [!example]- Zero Value Ambiguity
> ```go
> m := map[string]int{
>     "Alice": 25,
>     "Bob":   0,  // Explicitly set to zero
> }
> 
> fmt.Println(m["Bob"])      // 0 - key exists with zero value
> fmt.Println(m["Charlie"])  // 0 - key missing, returned zero value
> // Can't tell the difference!
> ```

The **comma-ok idiom** solves this by returning two values - the value and a boolean indicating presence:

> [!example]- Comma-Ok Idiom
> ```go
> m := map[string]int{
>     "Alice": 25,
>     "Bob":   0,
> }
> 
> // Two-value form detects presence
> age, ok := m["Bob"]
> if ok {
>     fmt.Println("Bob is", age)  // "Bob is 0"
> }
> 
> age, ok = m["Charlie"]
> if ok {
>     fmt.Println("Charlie is", age)
> } else {
>     fmt.Println("Charlie not found")  // This prints
> }
> 
> // Idiomatic: check in if statement
> if age, ok := m["Alice"]; ok {
>     fmt.Println("Alice is", age)
> }
> ```

This is the standard Go pattern for checking map membership - the second return value `ok` is `true` if the key exists, `false` if missing.

### Setting Values

Assignment adds a new entry or overwrites an existing one:

> [!example]- Map Assignment
> ```go
> m := make(map[string]int)
> 
> m["Alice"] = 25   // Add new entry
> m["Alice"] = 26   // Overwrite existing entry
> 
> fmt.Println(m["Alice"])  // 26
> ```

No distinction between "add" and "update" - assignment handles both.

### Deleting Values

The `delete(m, key)` built-in removes an entry:

> [!example]- Delete Operation
> ```go
> m := map[string]int{"Alice": 25, "Bob": 30}
> 
> delete(m, "Alice")
> fmt.Println(len(m))        // 1
> fmt.Println(m["Alice"])    // 0 (key missing now)
> ```

**Delete is safe on missing keys** (no-op, doesn't panic):

> [!example]- Delete Missing Key
> ```go
> m := make(map[string]int)
> delete(m, "nonexistent")  // ✅ Safe - does nothing
> ```

**Delete is safe on nil maps** (no-op, doesn't panic):

> [!example]- Delete on Nil Map
> ```go
> var m map[string]int  // nil
> delete(m, "key")      // ✅ Safe - does nothing
> ```

This differs from map writes, which panic on nil maps. Deleting from nil maps is explicitly allowed and does nothing.

### Iteration

The `range` loop iterates over key-value pairs:

> [!example]- Map Iteration
> ```go
> m := map[string]int{
>     "Alice": 25,
>     "Bob":   30,
>     "Carol": 35,
> }
> 
> // Both key and value
> for name, age := range m {
>     fmt.Println(name, "is", age)
> }
> 
> // Key only
> for name := range m {
>     fmt.Println(name)
> }
> 
> // Value only (rare - need blank identifier)
> for _, age := range m {
>     fmt.Println(age)
> }
> ```

The iteration order is **deliberately randomized** - covered in detail in the gotchas section below.

## Map Gotchas

### 6.1 Nil Map vs Empty Map

This is the most common map bug. Nil maps can be read from (returning [[zero-value-pattern|zero values]]) but writes panic:

> [!example]- Nil Map Write Panic
> ```go
> var m map[string]int  // nil map
> 
> // Reading works
> fmt.Println(m["key"])   // 0 (zero value)
> fmt.Println(len(m))     // 0
> 
> // Writing panics
> m["key"] = 42  // ❌ PANIC: assignment to entry in nil map
> ```

Empty maps (created with `make` or literals) support both reads and writes:

> [!example]- Empty Map Works
> ```go
> m := make(map[string]int)  // Empty but allocated
> 
> fmt.Println(m["key"])   // 0 (zero value)
> m["key"] = 42           // ✅ Works - adds entry
> ```

**Common bug: uninitialized struct fields**

> [!example]- Struct Field Nil Map Bug
> ```go
> type Server struct {
>     cache map[string]string  // Nil until initialized!
> }
> 
> s := Server{}
> s.cache["key"] = "value"  // ❌ PANIC: nil map
> 
> // Fix 1: Constructor pattern
> func NewServer() *Server {
>     return &Server{
>         cache: make(map[string]string),
>     }
> }
> 
> // Fix 2: Lazy initialization with sync.Once
> type Server struct {
>     cache map[string]string
>     once  sync.Once
> }
> 
> func (s *Server) putCache(key, value string) {
>     s.once.Do(func() {
>         s.cache = make(map[string]string)
>     })
>     s.cache[key] = value
> }
> ```

The constructor pattern is clearest - initialize maps in a `NewXxx()` function. The [[sync-package|sync.Once]] approach works for lazy initialization where you want to defer allocation until first use.

### 6.2 Cannot Take Address of Map Element

Attempting to take the address of a map element is a compile error:

> [!example]- Cannot Take Address
> ```go
> m := map[string]int{"Alice": 25}
> 
> ptr := &m["Alice"]  // ❌ Compile error: cannot take the address of m["Alice"]
> ```

**Why:** Hash tables can reallocate and move elements during growth. If Go allowed taking addresses, those addresses would become invalid (dangling [[pointers]]) when the map grows and elements move to new memory locations.

Compare with [[Slices]], where you **can** take addresses of elements:

> [!example]- Slice Elements Can Be Addressed
> ```go
> s := []int{1, 2, 3}
> ptr := &s[0]  // ✅ Works - slice elements are addressable
> *ptr = 99
> fmt.Println(s)  // [99 2 3]
> ```

Slices allow this because even when append reallocates, it doesn't affect existing slice variables - they keep pointing to the old array. Maps would need to update all outstanding pointers during growth, which is impossible.

**Workaround: Store pointers as values**

If you need to modify map values in place (e.g., for large structs), store [[pointers]] as values:

> [!example]- Store Pointers as Values
> ```go
> type Person struct {
>     Name string
>     Age  int
> }
> 
> // Bad - must read, modify, write back
> m1 := make(map[string]Person)
> m1["Alice"] = Person{Name: "Alice", Age: 25}
> 
> p := m1["Alice"]  // Copies entire struct
> p.Age = 26        // Modifies copy
> m1["Alice"] = p   // Must write back
> 
> // Good - modify through pointer
> m2 := make(map[string]*Person)
> m2["Alice"] = &Person{Name: "Alice", Age: 25}
> 
> m2["Alice"].Age = 26  // ✅ Modifies in place
> // No need to write back
> ```

Storing pointers means the map holds small fixed-size values (8 bytes on 64-bit systems) and allows in-place modification without copying large structs.

### 6.3 Iteration Order is Randomized

Go **deliberately randomizes** map iteration order. Running the same code multiple times produces different orders:

> [!example]- Randomized Iteration Order
> ```go
> m := map[string]int{
>     "Alice": 25,
>     "Bob":   30,
>     "Carol": 35,
> }
> 
> // Run 1:
> for name := range m {
>     fmt.Print(name, " ")
> }
> // Output: Carol Bob Alice
> 
> // Run 2 (same code):
> for name := range m {
>     fmt.Print(name, " ")
> }
> // Output: Bob Alice Carol
> 
> // Run 3:
> for name := range m {
>     fmt.Print(name, " ")
> }
> // Output: Alice Carol Bob
> ```

**Why randomize?**

1. **Prevent reliance on order** - Maps are unordered by design. Hash tables don't guarantee any particular order. Randomizing prevents code from accidentally depending on a specific order that might change with Go version updates or different hash implementations.

2. **Security: prevent hash DoS attacks** - Without randomization, attackers could craft inputs that hash to the same bucket, degrading O(1) lookups to O(n) and causing denial of service. Random iteration order (combined with randomized hash seeds) prevents this. See [[Hash DOS]] 🔵 for details on hash collision attacks.

**Solution: Extract keys, sort, iterate**

If you need deterministic order, extract keys to a slice, sort it, then iterate using sorted keys:

> [!example]- Deterministic Iteration via Sorted Keys
> ```go
> m := map[string]int{
>     "Carol": 35,
>     "Alice": 25,
>     "Bob":   30,
> }
> 
> // Extract keys
> keys := make([]string, 0, len(m))
> for k := range m {
>     keys = append(keys, k)
> }
> 
> // Sort keys
> sort.Strings(keys)
> 
> // Iterate in sorted order
> for _, k := range keys {
>     fmt.Println(k, m[k])
> }
> // Always prints:
> // Alice 25
> // Bob 30
> // Carol 35
> ```

This pattern is common when generating consistent output (tests, logs, JSON with predictable field order).

### 6.4 Concurrent Access Requires Synchronization

Maps are **NOT safe for concurrent access**. Multiple [[Goroutine|goroutines]] accessing the same map requires explicit synchronization.

**Safe patterns:**
- Multiple goroutines **reading only** (no writes) - safe without synchronization
- Single goroutine accessing (reads/writes) - safe

**Unsafe patterns:**
- Concurrent read + write - race condition, undefined behavior
- Concurrent write + write - race condition, undefined behavior  
- Concurrent delete + anything - race condition, undefined behavior

Go detects concurrent writes and panics with "fatal error: concurrent map writes" (since Go 1.6):

> [!example]- Concurrent Write Detection
> ```go
> m := make(map[string]int)
> 
> // Goroutine 1: writing
> go func() {
>     for i := 0; i < 1000; i++ {
>         m["key"] = i
>     }
> }()
> 
> // Goroutine 2: writing
> go func() {
>     for i := 0; i < 1000; i++ {
>         m["key"] = i
>     }
> }()
> 
> time.Sleep(time.Second)
> // Program crashes: fatal error: concurrent map writes
> ```

The runtime detects this and terminates the program rather than allowing silent corruption.

**Solution 1: Map + [[Mutex]]** (most common, recommended default)

> [!example]- Map Protected by Mutex
> ```go
> type SafeMap struct {
>     mu   sync.Mutex
>     data map[string]int
> }
> 
> func (m *SafeMap) Set(key string, value int) {
>     m.mu.Lock()
>     defer m.mu.Unlock()
>     m.data[key] = value
> }
> 
> func (m *SafeMap) Get(key string) (int, bool) {
>     m.mu.Lock()
>     defer m.mu.Unlock()
>     val, ok := m.data[key]
>     return val, ok
> }
> 
> // Usage
> sm := SafeMap{data: make(map[string]int)}
> 
> go sm.Set("key1", 1)  // Safe
> go sm.Set("key2", 2)  // Safe
> go sm.Get("key1")     // Safe
> ```

This is the standard pattern: wrap the map in a struct with a [[Mutex]], provide methods that lock before accessing. Works for all use cases and provides type safety.

**Solution 2: [[sync-package|sync.Map]]** (specialized, only for specific use cases)

> [!example]- Using sync.Map
> ```go
> var m sync.Map
> 
> // Write
> m.Store("key", 42)
> 
> // Read
> value, ok := m.Load("key")
> if ok {
>     fmt.Println(value.(int))  // Type assertion required
> }
> 
> // Delete
> m.Delete("key")
> ```

[[sync-package|sync.Map]] is optimized for specific scenarios:
- **Write-once, read-many** - keys written once and never updated
- **Disjoint key sets** - different goroutines access entirely different keys

For most use cases, a regular map + [[Mutex]] is clearer, more type-safe, and often faster. Use sync.Map only when profiling shows it's beneficial.

**Solution 3: Channels** (pass ownership, no shared access)

> [!example]- Map Ownership via Channels
> ```go
> type Command struct {
>     key   string
>     value int
>     result chan int
> }
> 
> // Single goroutine owns map
> func mapOwner(commands <-chan Command) {
>     m := make(map[string]int)
>     for cmd := range commands {
>         if cmd.result != nil {
>             // Read request
>             cmd.result <- m[cmd.key]
>         } else {
>             // Write request
>             m[cmd.key] = cmd.value
>         }
>     }
> }
> 
> // Other goroutines send commands
> commands := make(chan Command)
> go mapOwner(commands)
> 
> // Write
> commands <- Command{key: "Alice", value: 25}
> 
> // Read
> result := make(chan int)
> commands <- Command{key: "Alice", result: result}
> age := <-result
> ```

This pattern uses [[Channels]] to serialize access - only one goroutine owns the map, others send requests via channels. More complex but avoids explicit locking. See [[Channels vs Mutex]] for when to use channels vs mutexes.

**Why Go doesn't make maps concurrent-safe by default:**

1. **Performance cost** - Adding locks to every map operation would slow down the 99% of map usage that's single-threaded. Most maps never see concurrent access.

2. **Fine-grained locking insufficient** - Many operations need multiple map accesses to be atomic. For example, "check if key exists, then insert" requires external locking anyway. Built-in locks wouldn't solve this:

> [!example]- Check-Then-Set Requires External Lock
> ```go
> // Even with hypothetical concurrent-safe map:
> if _, exists := m["key"]; !exists {  // Check
>     m["key"] = value                 // Set
> }
> // ❌ Race condition - another goroutine could insert between check and set
> 
> // Need external lock for atomicity:
> mu.Lock()
> if _, exists := m["key"]; !exists {
>     m["key"] = value
> }
> mu.Unlock()
> ```

Since you need external locks for complex operations anyway, Go doesn't add automatic per-operation locks that would just slow down simple cases.

## Comparison to Slices and Primitives

### Similarities with Slices

Both maps and [[Slices]] act like references despite being passed by value:

- **Pass-by-value but act like reference** - Both contain [[pointers]] (map: single pointer to hash table, slice: pointer to array). Passing them copies the pointer, creating shared state.
- **Nil vs empty distinction** - Both have meaningful nil values with different behavior than empty values.
- **NOT concurrent-safe** - Both require explicit synchronization for concurrent access.

### Differences from Slices

| Aspect | Map | Slice |
|--------|-----|-------|
| **Internal structure** | Single pointer to hash table | Three fields: {ptr, len, cap} |
| **Size tracking** | `len()` only (number of entries) | `len()` (accessible elements) and `cap()` (reserved space) |
| **Growth** | Automatic (hash table resizes as needed) | Manual via `append` (must reassign result) |
| **Nil behavior** | Read OK (returns zero), write **panics** | Read with index **panics**, `append` OK (allocates) |
| **Key/Index types** | Must be comparable (no slices/maps/functions) | Any integer expression works as index |
| **Ordering** | **Unordered** (iteration randomized) | **Ordered** (index 0, 1, 2, ...) |
| **Address elements** | ❌ Compile error (`&m[key]` invalid) | ✅ Works (`&s[i]` valid) |
| **Concurrent writes** | Panic with detection (runtime catches it) | Undefined behavior (silent corruption, harder to debug) |

**Key behavioral differences:**

> [!example]- Nil Map Panics on Write, Nil Slice Can Append
> ```go
> var m map[string]int  // nil map
> var s []int           // nil slice
> 
> m["key"] = 42         // ❌ PANIC: assignment to entry in nil map
> s = append(s, 42)     // ✅ Works - allocates new array
> ```

> [!example]- Cannot Address Map Elements, Can Address Slice Elements
> ```go
> m := map[string]int{"key": 42}
> s := []int{42}
> 
> ptr1 := &m["key"]  // ❌ Compile error
> ptr2 := &s[0]      // ✅ Works
> ```

> [!example]- Map Grows Automatically, Slice Needs Reassignment
> ```go
> m := make(map[string]int)
> m["key1"] = 1
> m["key2"] = 2  // Map grows automatically, no reassignment needed
> 
> s := make([]int, 0)
> s = append(s, 1)   // Must reassign - append might reallocate
> s = append(s, 2)   // Must reassign again
> ```

### When to Use Which

**Use maps when:**
- You need key-value lookups (not sequential access)
- Keys are comparable types
- Order doesn't matter or you'll sort keys explicitly
- You need O(1) average-case lookups by key

**Use [[Slices]] when:**
- You need ordered collection
- You need index-based access (0, 1, 2, ...)
- Element type can be any type (doesn't need to be comparable)
- Iteration order matters

**Use [[primitives]] when:**
- Simple values (numbers, strings, booleans)
- You want true copy-on-assignment (complete independence)
- No need for collections or lookups

The choice between maps and [[Slices]] fundamentally comes down to access pattern: do you look up by meaningful keys (map) or by sequential position (slice)?
