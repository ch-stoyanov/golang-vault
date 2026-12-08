# Structs

**What it is:** A composite type that groups related fields together under a single name

## Composite Type Fundamentals

A struct is Go's primary way to combine multiple values of different types into a single unit. Unlike [[primitives]] which hold a single value, a struct is a composite type that can contain any number of fields, each with its own type.

In Go, structs are value types like [[primitives]], meaning assignment copies all fields. This contrasts with [[slices]] and [[maps]], which contain pointers to their underlying data structures and therefore share state when copied.

> [!example]- Struct Copy vs Map Copy
> ```go
> // Structs copy ALL data
> type Point struct {
>     X, Y int
> }
> 
> p1 := Point{X: 10, Y: 20}
> p2 := p1           // Copies both X and Y
> p2.X = 99
> fmt.Println(p1.X)  // 10 (unchanged)
> fmt.Println(p2.X)  // 99
> 
> // Maps copy pointer only (shared state)
> m1 := map[string]int{"x": 10, "y": 20}
> m2 := m1           // Copies pointer to same underlying map
> m2["x"] = 99
> fmt.Println(m1["x"])  // 99 (changed!)
> fmt.Println(m2["x"])  // 99
> ```

**Terminology note:** Struct instances are formally called "values" or "instances." Colloquially, they're sometimes called "objects," though Go doesn't have classes or inheritance like object-oriented languages.

## Declaration and Initialization

Go provides several ways to create structs, each suited to different situations.

### Type Definition

The most common approach is defining a named struct type:

> [!example]- Named Struct Type
> ```go
> type Person struct {
>     Name string
>     Age  int
>     City string
> }
> ```

This creates a reusable type that can be instantiated multiple times. Named types are required when you want to attach methods (see [[Method Receivers]] section below).

### Struct Literals

Once you have a type, you can create instances using struct literals:

> [!example]- Struct Literal with Named Fields (Idiomatic)
> ```go
> p := Person{
>     Name: "Alice",
>     Age:  30,
>     City: "Portland",
> }
> ```

**Positional initialization** is possible but fragile - field order changes break code:

> [!example]- Positional Initialization (Avoid)
> ```go
> p := Person{"Alice", 30, "Portland"}  // Works but fragile
> // If struct changes order, this breaks silently
> ```

### Partial Initialization

Unspecified fields receive their [[zero-value-pattern|zero values]]:

> [!example]- Partial Initialization
> ```go
> p := Person{
>     Name: "Bob",
>     Age:  25,
>     // City omitted - gets zero value ""
> }
> 
> fmt.Println(p.City)  // "" (empty string)
> ```

### Zero Value

The zero value of a struct has all fields set to their respective zero values:

> [!example]- Zero Value Struct
> ```go
> var p Person
> // p.Name = ""  (zero value for string)
> // p.Age = 0    (zero value for int)
> // p.City = ""  (zero value for string)
> 
> fmt.Printf("%+v\n", p)  // {Name: Age:0 City:}
> ```

### Pointer Initialization

You can create a pointer to a struct using `&` or `new`:

> [!example]- Pointer to Struct
> ```go
> // Using & (common)
> p := &Person{
>     Name: "Carol",
>     Age:  28,
> }
> 
> // Using new (gets zero-valued struct)
> p := new(Person)
> // Equivalent to: p := &Person{}
> ```

Note: The `new` built-in is covered in a separate topic if you need to understand memory allocation details.

### Anonymous Structs

For one-off data structures, you can declare the struct inline without a type name:

> [!example]- Anonymous Struct
> ```go
> point := struct {
>     X int
>     Y int
> }{X: 10, Y: 20}
> 
> // Common pattern: inline table-driven tests
> tests := []struct {
>     input    int
>     expected int
> }{
>     {input: 1, expected: 2},
>     {input: 2, expected: 4},
>     {input: 3, expected: 6},
> }
> ```

Anonymous structs are useful for temporary data structures, test tables, or JSON unmarshaling when you don't need the type elsewhere.

### When to Use Each Method

| Method | Use Case |
|--------|----------|
| Named type `type T struct` | Reusable type, need methods, clear documentation |
| Named fields `T{Name: "x"}` | Default initialization style (safe, clear) |
| Positional `T{val1, val2}` | Avoid (fragile to field reordering) |
| Partial init `T{Name: "x"}` | Some fields can use zero values |
| Zero value `var t T` | All fields zero-value usable |
| Pointer `&T{}` or `new(T)` | Large struct, need to modify, stateful object pattern |
| Anonymous `struct{...}{}` | One-off data, test tables, inline definitions |

## Zero Values and Transitivity

Each field in a struct gets its zero value when not explicitly initialized. Whether the entire struct is zero-value usable depends on whether all fields are zero-value usable - this is called transitivity.

A zero-value usable struct means you can declare it with `var s StructType` and use it immediately without initialization. This follows the [[Zero Value Pattern]] principle where zero values should provide sensible default behavior.

> [!example]- Zero-Value Usable Struct
> ```go
> type Counter struct {
>     count int
>     mu    sync.Mutex
> }
> 
> // Zero value is usable - no constructor needed
> var c Counter
> c.mu.Lock()
> c.count++
> c.mu.Unlock()
> ```

This works because `int` zero value is `0` (usable) and `sync.Mutex` zero value is an unlocked mutex (usable). The struct inherits zero-value usability from its fields.

**Breaking transitivity** happens when a field's zero value is not usable:

> [!example]- NOT Zero-Value Usable (Broken Transitivity)
> ```go
> type Cache struct {
>     data map[string]string
>     mu   sync.Mutex
> }
> 
> var c Cache
> c.mu.Lock()
> c.data["key"] = "value"  // PANIC: assignment to nil map
> c.mu.Unlock()
> ```

The `map` field has a nil zero value. While you can read from a nil map (returns zero value), you cannot write to it. This breaks the struct's zero-value usability.

**Solution: Constructor pattern**

> [!example]- Constructor for Non-Zero-Value-Usable Structs
> ```go
> func NewCache() *Cache {
>     return &Cache{
>         data: make(map[string]string),
>     }
> }
> 
> c := NewCache()
> c.mu.Lock()
> c.data["key"] = "value"  // Works - map initialized
> c.mu.Unlock()
> ```

**Important note about nil maps in structs:** You can read from a nil map (returns zero value for the value type), but you cannot write to it. This asymmetry is a common gotcha:

> [!example]- Nil Map Read vs Write
> ```go
> type Config struct {
>     options map[string]string
> }
> 
> var cfg Config
> val := cfg.options["key"]  // OK - returns "" (zero value for string)
> cfg.options["key"] = "val" // PANIC - cannot write to nil map
> ```

**Common pattern:** [[maps]] and [[channels]] almost always break zero-value usability because their zero values are `nil`. Structs containing these types typically need constructors.

## Field Access and Memory

### Field Access

Struct fields are accessed using dot notation:

> [!example]- Field Access
> ```go
> type Person struct {
>     Name string
>     Age  int
> }
> 
> p := Person{Name: "Alice", Age: 30}
> fmt.Println(p.Name)  // "Alice"
> fmt.Println(p.Age)   // 30
> 
> p.Age = 31
> fmt.Println(p.Age)   // 31
> ```

Go provides [[Auto Dereference]] for pointer access - you use the same `.` syntax whether you have a value or a pointer:

> [!example]- Auto-Dereference
> ```go
> p1 := Person{Name: "Bob", Age: 25}
> p2 := &Person{Name: "Carol", Age: 28}
> 
> // Same syntax for both
> fmt.Println(p1.Name)  // "Bob"  (value)
> fmt.Println(p2.Name)  // "Carol" (pointer, auto-dereferenced)
> 
> // No need for (*p2).Name or p2->Name like in C
> ```

### Memory Layout

Struct fields are stored sequentially in memory, with possible padding for alignment:

> [!example]- Sequential Memory Layout
> ```go
> type Point struct {
>     X int  // 8 bytes on 64-bit
>     Y int  // 8 bytes on 64-bit
> }
> 
> fmt.Println(unsafe.Sizeof(Point{}))  // 16 bytes
> ```

The size of a struct equals the sum of its field sizes plus any padding the compiler adds for memory alignment. Padding ensures fields are aligned to their natural boundaries (e.g., 8-byte values on 8-byte boundaries), which improves CPU access speed.

Field order can affect struct size due to padding, but this is an optimization detail you rarely need to worry about unless working with very large structs or performance-critical code.

### Pass by Value

Structs follow Go's pass-by-value semantics - when you pass a struct to a function or assign it to another variable, all fields are copied:

> [!example]- Pass by Value Copies Everything
> ```go
> type Rectangle struct {
>     Width  int
>     Height int
> }
> 
> func double(r Rectangle) {
>     r.Width *= 2
>     r.Height *= 2
>     // Modifies the copy, not the original
> }
> 
> rect := Rectangle{Width: 10, Height: 5}
> double(rect)
> fmt.Println(rect)  // {Width: 10, Height: 5} (unchanged)
> ```

For large structs, copying can be expensive. Use [[pointers]] to pass by reference:

> [!example]- Pass Pointer to Avoid Copy
> ```go
> func double(r *Rectangle) {
>     r.Width *= 2
>     r.Height *= 2
>     // Modifies original via pointer
> }
> 
> rect := Rectangle{Width: 10, Height: 5}
> double(&rect)
> fmt.Println(rect)  // {Width: 20, Height: 10} (modified)
> ```

## Value vs Pointer Convention

This is one of the most important practical patterns in Go: when to create struct values vs pointers.

**Convention (not a rule):**
- **Simple data** (Point, Config, coordinates, small immutable data) → create values
- **Objects with behavior/state** (Server, Cache, Database, stateful entities) → create pointers

> [!example]- Simple Data: Use Values
> ```go
> type Point struct {
>     X, Y int
> }
> 
> type Config struct {
>     Timeout  time.Duration
>     MaxRetry int
> }
> 
> // Create as values
> p := Point{X: 10, Y: 20}
> cfg := Config{Timeout: 5 * time.Second, MaxRetry: 3}
> ```

> [!example]- Objects with Behavior: Use Pointers
> ```go
> type Server struct {
>     addr   string
>     router *http.ServeMux
>     logger *log.Logger
> }
> 
> type Cache struct {
>     data map[string]interface{}
>     mu   sync.RWMutex
> }
> 
> // Create as pointers
> s := &Server{
>     addr:   ":8080",
>     router: http.NewServeMux(),
>     logger: log.Default(),
> }
> 
> c := &Cache{
>     data: make(map[string]interface{}),
> }
> ```

### Why This Convention Exists

**1. Methods usually use pointer receivers for stateful objects**

Objects that maintain state need pointer receivers to modify that state. Creating them as pointers from the start maintains consistency:

> [!example]- Pointer Receiver Pattern
> ```go
> type Counter struct {
>     count int
> }
> 
> func (c *Counter) Increment() {
>     c.count++  // Modifies the original
> }
> 
> // Create as pointer - matches method receiver pattern
> c := &Counter{}
> c.Increment()
> fmt.Println(c.count)  // 1
> ```

**2. Prevents accidental copies of stateful objects**

Creating stateful objects as values risks making accidental copies, leading to bugs:

> [!example]- Accidental Copy Problem
> ```go
> type Database struct {
>     conn *sql.DB
>     mu   sync.Mutex
> }
> 
> // BAD: Created as value
> db := Database{conn: openDB()}
> 
> // Accidental copy when passing to function
> func process(db Database) {  // Copies entire Database!
>     db.mu.Lock()   // Locks the COPY's mutex
>     defer db.mu.Unlock()
>     // Other code continues with original's unlocked mutex
> }
> 
> process(db)  // Creates dangerous copy with separate mutex
> ```

With pointer creation, passing around maintains the single source of truth:

> [!example]- Pointer Prevents Copy
> ```go
> // GOOD: Created as pointer
> db := &Database{conn: openDB()}
> 
> func process(db *Database) {  // Passes pointer (8 bytes)
>     db.mu.Lock()   // Locks the original's mutex
>     defer db.mu.Unlock()
> }
> 
> process(db)  // No copy, operates on original
> ```

**3. Clearer intent**

Creating something as a pointer signals "this is a stateful object with identity." Creating as a value signals "this is simple data."

**Important note:** Even when you create a struct as a value, you can still call pointer-receiver methods on it due to [[Auto Dereference]]. Go automatically takes the address when needed:

> [!example]- Auto-Address-Taking for Methods
> ```go
> type Counter struct {
>     count int
> }
> 
> func (c *Counter) Increment() {
>     c.count++
> }
> 
> // Create as value
> c := Counter{}
> c.Increment()  // Go automatically converts to (&c).Increment()
> fmt.Println(c.count)  // 1 - works!
> ```

However, problems appear when you pass the value around:

> [!example]- Value Passing Creates Copies
> ```go
> func double(c Counter) {  // Receives COPY
>     c.Increment()
>     c.Increment()
>     fmt.Println(c.count)  // 2 (on the copy)
> }
> 
> c := Counter{}
> double(c)
> fmt.Println(c.count)  // 0 (original unchanged)
> ```

The convention of creating stateful objects as pointers prevents this entire class of bugs.

## Struct Composition (Embedding)

Go supports composition through field embedding, allowing you to build complex types from simpler ones.

### Named Fields (Explicit)

The traditional approach uses named fields:

> [!example]- Named Field Composition
> ```go
> type Address struct {
>     Street string
>     City   string
>     Zip    string
> }
> 
> type Person struct {
>     Name    string
>     Age     int
>     Address Address  // Named field
> }
> 
> p := Person{
>     Name: "Alice",
>     Age:  30,
>     Address: Address{
>         Street: "123 Main St",
>         City:   "Portland",
>         Zip:    "97201",
>     },
> }
> 
> // Access via field name
> fmt.Println(p.Address.City)  // "Portland"
> ```

### Anonymous Fields (Embedding)

Anonymous fields (also called embedding) promote the embedded type's fields and methods to the outer struct:

> [!example]- Anonymous Field Embedding
> ```go
> type Person struct {
>     Name    string
>     Age     int
>     Address  // Anonymous field (no field name)
> }
> 
> p := Person{
>     Name: "Alice",
>     Age:  30,
>     Address: Address{
>         Street: "123 Main St",
>         City:   "Portland",
>         Zip:    "97201",
>     },
> }
> 
> // Can access both ways
> fmt.Println(p.Address.City)  // "Portland" (explicit)
> fmt.Println(p.City)          // "Portland" (promoted)
> ```

The embedded `Address` type's fields are promoted to `Person`, so you can access `p.City` directly instead of `p.Address.City`. Both syntaxes work - promotion provides a shortcut, not a replacement.

### Common Pattern: Embedding sync.Mutex

A frequent use of embedding is with [[Sync Package]] types to provide cleaner locking syntax:

> [!example]- Embedding sync.Mutex
> ```go
> type Counter struct {
>     sync.Mutex  // Embedded, no field name
>     count int
> }
> 
> func (c *Counter) Increment() {
>     c.Lock()    // Instead of c.Mutex.Lock()
>     c.count++
>     c.Unlock()  // Instead of c.Mutex.Unlock()
> }
> ```

Without embedding, you'd need a named field like `mu sync.Mutex` and call `c.mu.Lock()`. Embedding provides cleaner syntax by promoting the `Lock()` and `Unlock()` methods directly to `Counter`.

**Important:** Embedding is not inheritance. There's no polymorphism or method overriding. It's purely a syntax convenience for accessing inner fields/methods.

## Comparability

### When Structs Are Comparable

Structs are comparable if and only if all their fields are comparable. This is a recursive rule - if a struct contains another struct, that nested struct's fields must also be comparable.

Comparable types include [[primitives]] (int, string, bool), arrays of comparable types, and pointers. Non-comparable types include [[slices]], [[maps]], and functions.

> [!example]- Comparable Struct
> ```go
> type Point struct {
>     X int
>     Y int
> }
> 
> p1 := Point{X: 1, Y: 2}
> p2 := Point{X: 1, Y: 2}
> p3 := Point{X: 3, Y: 4}
> 
> fmt.Println(p1 == p2)  // true (all fields match)
> fmt.Println(p1 == p3)  // false (fields differ)
> ```

> [!example]- Non-Comparable Struct
> ```go
> type Person struct {
>     Name    string
>     Hobbies []string  // Slice is not comparable
> }
> 
> p1 := Person{Name: "Alice", Hobbies: []string{"reading"}}
> p2 := Person{Name: "Alice", Hobbies: []string{"reading"}}
> 
> // Compile error: invalid operation: p1 == p2
> // fmt.Println(p1 == p2)
> ```

### Struct Comparison with ==

When comparing structs with `==`, Go compares all fields. Both structs must have identical values in all corresponding fields for equality:

> [!example]- Struct Equality Comparison
> ```go
> type Config struct {
>     Host string
>     Port int
> }
> 
> c1 := Config{Host: "localhost", Port: 8080}
> c2 := Config{Host: "localhost", Port: 8080}
> c3 := Config{Host: "localhost", Port: 9090}
> 
> fmt.Println(c1 == c2)  // true (both fields match)
> fmt.Println(c1 == c3)  // false (Port differs)
> ```

**Connection to [[maps]]:** Map key types must be comparable. This means you can use comparable structs as map keys:

> [!example]- Struct as Map Key
> ```go
> type Point struct {
>     X, Y int
> }
> 
> // OK - Point is comparable
> visited := make(map[Point]bool)
> visited[Point{X: 1, Y: 2}] = true
> 
> fmt.Println(visited[Point{X: 1, Y: 2}])  // true
> ```

But you cannot use structs containing [[slices]] or [[maps]] as map keys because they are not comparable.

## Struct Tags

Struct tags are string metadata attached to struct fields, accessed via reflection. They provide instructions to libraries on how to handle fields during operations like JSON encoding, database mapping, or validation.

### What Are Tags

Tags are string literals following the field type:

> [!example]- Basic Struct Tags
> ```go
> type User struct {
>     ID        int    `json:"id"`
>     Name      string `json:"name"`
>     Email     string `json:"email"`
>     Password  string `json:"-"`           // Omit from JSON
>     CreatedAt time.Time `json:"created_at,omitempty"`
> }
> ```

**Purpose:** Tags are instructions for libraries. Go itself doesn't enforce or interpret tags - they're just strings. Libraries use reflection to read tags and adjust their behavior.

### Common Uses

**JSON encoding** is the most common use case:

> [!example]- JSON Struct Tags
> ```go
> type Product struct {
>     ID       int     `json:"id"`
>     Name     string  `json:"name"`
>     Price    float64 `json:"price"`
>     Internal string  `json:"-"`              // Never include in JSON
>     Details  string  `json:"details,omitempty"` // Omit if zero value
> }
> 
> p := Product{
>     ID:    1,
>     Name:  "Widget",
>     Price: 19.99,
>     Internal: "secret",
> }
> 
> data, _ := json.Marshal(p)
> fmt.Println(string(data))
> // {"id":1,"name":"Widget","price":19.99}
> // Note: Internal omitted, Details omitted (empty string)
> ```

**Database mapping:**

> [!example]- Database Struct Tags
> ```go
> type User struct {
>     ID       int    `db:"user_id"`
>     Username string `db:"username"`
>     Email    string `db:"email"`
> }
> ```

**Validation:**

> [!example]- Validation Struct Tags
> ```go
> type SignupForm struct {
>     Email    string `validate:"required,email"`
>     Password string `validate:"required,min=8"`
>     Age      int    `validate:"gte=0,lte=130"`
> }
> ```

### Multiple Tags

A single field can have multiple tags for different libraries. Each library reads its own tag:

> [!example]- Multiple Tags per Field
> ```go
> type User struct {
>     Email string `json:"email" xml:"Email" db:"email_address" validate:"required,email"`
> }
> ```

When the JSON encoder processes this struct, it only looks at `json:` tags. The XML encoder only looks at `xml:` tags. Each library has its own namespace.

**Important:** Tags are just strings with no built-in meaning to Go. The format `key:"value"` is a convention that reflection-based libraries follow, but Go's compiler doesn't validate or interpret them.

## Method Receivers Preview

Structs are the foundation for Go's approach to methods. While Go doesn't have classes, you can attach functions to types using method receivers.

This is a brief overview - see [[Method Receivers]] 🔵 for complete exploration.

### Methods vs Functions

A method is a function with a special receiver argument:

> [!example]- Method vs Function
> ```go
> type Rectangle struct {
>     Width  int
>     Height int
> }
> 
> // Method (has receiver)
> func (r Rectangle) Area() int {
>     return r.Width * r.Height
> }
> 
> // Function (no receiver)
> func Area(r Rectangle) int {
>     return r.Width * r.Height
> }
> 
> rect := Rectangle{Width: 10, Height: 5}
> 
> // Both work, but method syntax is more idiomatic
> area1 := rect.Area()      // Method call
> area2 := Area(rect)       // Function call
> ```

### Value Receiver

A value receiver receives a copy of the struct:

> [!example]- Value Receiver
> ```go
> func (r Rectangle) Double() {
>     r.Width *= 2
>     r.Height *= 2
>     // Modifies the copy, not the original
> }
> 
> rect := Rectangle{Width: 10, Height: 5}
> rect.Double()
> fmt.Println(rect)  // {Width: 10, Height: 5} (unchanged)
> ```

### Pointer Receiver

A pointer receiver can modify the original struct:

> [!example]- Pointer Receiver
> ```go
> func (r *Rectangle) Double() {
>     r.Width *= 2
>     r.Height *= 2
>     // Modifies the original via pointer
> }
> 
> rect := Rectangle{Width: 10, Height: 5}
> rect.Double()  // Go auto-converts to (&rect).Double()
> fmt.Println(rect)  // {Width: 20, Height: 10} (modified)
> ```

### Auto-Dereference for Method Calls

Go's [[Auto Dereference]] applies to method calls - you can call pointer methods on values and value methods on pointers:

> [!example]- Auto-Conversion for Methods
> ```go
> type Counter struct {
>     count int
> }
> 
> func (c *Counter) Increment() {
>     c.count++
> }
> 
> // Call pointer method on value - Go converts
> c := Counter{}
> c.Increment()  // Becomes (&c).Increment()
> 
> // Call value method on pointer - Go converts
> func (c Counter) Get() int {
>     return c.count
> }
> 
> p := &Counter{count: 5}
> val := p.Get()  // Becomes (*p).Get()
> ```

### When to Use Which

| Use Case | Receiver Type | Reason |
|----------|--------------|--------|
| Need to modify receiver | Pointer `*T` | Value receiver modifies copy |
| Large struct | Pointer `*T` | Avoid copying all fields |
| Consistency | Match other methods | Mix of value/pointer is confusing |
| Small, immutable data | Value `T` | Simple types like Point, Time |
| Implements interface | Check interface requirements | Must match signature exactly |

### Idiomatic Pattern

Following the value vs pointer convention from earlier, objects with behavior typically use pointer receivers:

> [!example]- Pointer Receivers for Stateful Objects
> ```go
> type Server struct {
>     addr   string
>     router *http.ServeMux
> }
> 
> // Create as pointer
> s := &Server{addr: ":8080"}
> 
> // Methods use pointer receivers
> func (s *Server) Start() error {
>     // ...
> }
> 
> func (s *Server) Shutdown() error {
>     // ...
> }
> ```

This maintains consistency - the object is created as a pointer, passed as a pointer, and all methods use pointer receivers.

For complete coverage of receiver rules, method sets, interface satisfaction, and the addressability requirement, see [[Method Receivers]] 🔵.

## Constructors (Initialization Pattern)

Go doesn't have constructors as a language feature. Instead, the idiomatic pattern is to write functions named `NewXXX()` that return initialized instances.

> [!example]- Constructor Function Pattern
> ```go
> type Server struct {
>     addr   string
>     router *http.ServeMux
>     logger *log.Logger
> }
> 
> func NewServer(addr string) *Server {
>     return &Server{
>         addr:   addr,
>         router: http.NewServeMux(),
>         logger: log.Default(),
>     }
> }
> 
> // Usage
> s := NewServer(":8080")
> ```

### When Constructors Are Useful

**1. Complex initialization:**

> [!example]- Constructor for Complex Setup
> ```go
> func NewDatabase(connStr string) (*Database, error) {
>     conn, err := sql.Open("postgres", connStr)
>     if err != nil {
>         return nil, err
>     }
>     
>     db := &Database{
>         conn:  conn,
>         cache: make(map[string]interface{}),
>         ready: make(chan struct{}),
>     }
>     
>     if err := db.ping(); err != nil {
>         return nil, err
>     }
>     
>     return db, nil
> }
> ```

**2. Validation:**

> [!example]- Constructor with Validation
> ```go
> func NewEmail(addr string) (*Email, error) {
>     if !strings.Contains(addr, "@") {
>         return nil, errors.New("invalid email")
>     }
>     return &Email{address: addr}, nil
> }
> ```

**3. Encapsulation with unexported types:**

> [!example]- Constructor for Unexported Type
> ```go
> // unexported struct
> type cache struct {
>     data map[string]interface{}
>     mu   sync.RWMutex
> }
> 
> // Exported constructor
> func NewCache() *cache {
>     return &cache{
>         data: make(map[string]interface{}),
>     }
> }
> ```

### Not Required

Constructors are a convention, not a requirement. For simple structs or zero-value usable structs, inline initialization works perfectly:

> [!example]- Direct Initialization (No Constructor Needed)
> ```go
> type Point struct {
>     X, Y int
> }
> 
> // No NewPoint() needed
> p := Point{X: 10, Y: 20}
> 
> type Config struct {
>     Timeout  time.Duration
>     MaxRetry int
> }
> 
> // No NewConfig() needed
> cfg := Config{Timeout: 5 * time.Second, MaxRetry: 3}
> ```

The constructor pattern is most valuable when initialization requires logic beyond simple field assignment - validation, resource allocation, error handling, or setting up dependencies.
