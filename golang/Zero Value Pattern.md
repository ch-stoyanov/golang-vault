# Zero Value Pattern

**What it is:** Go design pattern where a type's zero value (the default value when declared without initialization) is immediately usable without explicit initialization or constructor calls.

## Philosophy

> **Go Proverb:** "Make the zero value useful."

In Go, many types are designed so their zero value is meaningful and ready to use. This reduces boilerplate and makes code simpler — no need for `New()` functions or initialization ceremony.

From Effective Go: "the zero value for `sync.Mutex` is defined to be an unlocked mutex" and "the zero value for `Buffer` is an empty buffer ready to use."

## Examples We've Seen

**sync package primitives:**
- [[Mutex]] - zero value is an unlocked mutex, ready to Lock()
- [[sync.WaitGroup]] - zero value has counter at 0, ready to Add()
- [[sync.Once]] - zero value is ready to call Do()

All can be declared and used immediately:
```go
var mu sync.Mutex     // Ready to use
var wg sync.WaitGroup // Ready to use
var once sync.Once    // Ready to use

mu.Lock()             // Works immediately
```

**Other standard library types:**
- `bytes.Buffer` - zero value is empty buffer ready for writes
- `strings.Builder` - zero value ready to build strings

**Transitivity property:**
When all struct fields are zero-value usable, the struct itself becomes zero-value usable:

```go
type Counter struct {
    mu    sync.Mutex  // Zero-value usable
    count int         // Zero-value usable (0)
}

var c Counter  // Zero-value usable! Both fields are zero-value usable
c.mu.Lock()    // Works
c.count++      // Works
```

This transitivity makes it easy to design types that follow the pattern — just ensure all fields are zero-value usable.

## Counter-Examples (Zero Value NOT Usable)

Some types require explicit initialization with `make()` because they need allocated memory structures:

**Channels:**
- `var ch chan int` creates nil channel
- Nil channel blocks forever on send/receive (doesn't panic, just blocks)
- Must use `make(chan int)` to allocate queue buffer and internal structure
- Channels need allocated memory for the message queue and synchronization primitives

**Maps:**
- `var m map[string]int` creates nil map
- Reading from nil map returns zero value (but is useless)
- Writing to nil map panics: `assignment to entry in nil map`
- Must use `make(map[string]int)` to allocate hash table structure
- Maps need allocated memory for hash buckets and collision chains

**Slices (partially usable):**
- `var s []int` creates nil slice
- Can read: `len(s)` returns 0 ✅
- Can append: `s = append(s, 1)` works (allocates backing array) ✅
- Cannot index: `s[0] = 99` panics with "index out of range" ❌
- Slices are partially zero-value usable — some operations work, others don't

**Key distinction:** Types requiring allocated memory structures ([[Channels]], [[Maps]]) cannot be zero-value usable, whereas types only tracking state (sync primitives) can be. See [[make]] for when initialization is required.

## Why This Matters

**Good design:** Types following this pattern are easier to use and harder to misuse. No "forgot to initialize" bugs.

**Transitivity:** If struct fields use zero-value types, the struct itself has a useful zero value:
```go
type SafeCounter struct {
    mu    sync.Mutex  // Zero value is unlocked
    count int         // Zero value is 0
}

var sc SafeCounter  // Immediately usable, no initialization needed
sc.mu.Lock()        // Works
```

**Breaking transitivity:** Including a non-zero-value-usable field breaks the pattern:
```go
type Cache struct {
    mu    sync.Mutex           // Zero-value usable
    items map[string]string    // NOT zero-value usable
}

var cache Cache
cache.mu.Lock()           // ✅ Works
cache.items["key"] = "v"  // ❌ Panic: assignment to entry in nil map

// Cache is NOT zero-value usable (one field breaks it)
```

This pattern appears throughout Go's standard library and is considered idiomatic Go design.

## Making Types Zero-Value Usable

When structs contain [[Maps]] or [[Channels]] (which aren't zero-value usable), use lazy initialization with [[sync.Once]] to restore the pattern:

```go
type Cache struct {
    mu    sync.Mutex
    once  sync.Once           // Add Once field
    items map[string]string
}

func (c *Cache) lazyInit() {
    c.once.Do(func() {
        c.items = make(map[string]string)
    })
}

func (c *Cache) Set(key, value string) {
    c.lazyInit()  // Initialize on first use
    c.mu.Lock()
    defer c.mu.Unlock()
    c.items[key] = value
}

// Now zero-value usable!
var cache Cache
cache.Set("key", "value")  // Works
```

This lazy initialization pattern is common in Go's standard library for making complex types zero-value usable. The [[sync.Once]] ensures thread-safe initialization exactly once, even under concurrent access.

## Why Sync Primitives Follow This Pattern

All sync package primitives ([[Mutex]], [[RWMutex]], [[sync.WaitGroup]], [[sync.Once]], `sync.Pool`, `sync.Map`, `sync.Cond`) are zero-value usable because they're **control structures**, not data containers:

- **No allocated storage needed:** Unlike [[Maps]] (hash tables) or [[Channels]] (message queues), sync primitives don't require separate memory allocation
- **State tracking only:** They just track state (locked/unlocked, counter value, "has run once")
- **Meaningful zero state:** The state can meaningfully start at zero (unlocked, count=0, hasn't run yet)

This design choice reflects Go's philosophy: synchronization primitives should be lightweight and immediate to use. You're coordinating goroutines, not storing data, so there's no reason to require initialization ceremony.
