# Go Knowledge Map

#meta

**Purpose:** Complete reference of Go language concepts, standard library, and common patterns. Use this to track what areas of Go you've explored.

**Note:** This is a **comprehensive map**, not a learning path. Topics are organized by category, not difficulty.

---

## 1. Language Fundamentals

### 1.1 Basic Syntax
- Hello World program structure
- Package declaration and imports
- Comments (line and block)
- Statement terminators (semicolons - mostly implicit)
- Identifiers and naming conventions
- Exported vs unexported names (capitalization)

### 1.2 Variables & Constants
- Variable declaration (`var`, `:=` short declaration)
- Zero values (for all types)
- Type inference
- Multiple variable declaration
- Blank identifier `_`
- Variable shadowing (scoping rules)
- Short declaration scoping gotchas (`:=` in if/for)
- Assignment vs declaration distinction
- Constants (`const`)
- Constant expressions
- `iota` enumerator
- Typed vs untyped constants

### 1.3 Basic Types
- Numeric types (`int`, `int8/16/32/64`, `uint`, `uint8/16/32/64`, `uintptr`)
- Floating point (`float32`, `float64`)
- Complex numbers (`complex64`, `complex128`)
- Boolean (`bool`)
- String (`string`)
- Byte (`byte` alias for `uint8`)
- Rune (`rune` alias for `int32`, represents Unicode code point)

### 1.4 Type System
- Type identity vs type equality
- Named types vs unnamed types
- Type definitions (`type T U`)
- Type aliases (`type T = U`)
- Underlying types
- Type conversions (explicit)
- Assignability rules
- Type assertions (interface to concrete type)
- Type switches
- Comma-ok idiom

### 1.5 Operators
- Arithmetic operators (`+`, `-`, `*`, `/`, `%`)
- Comparison operators (`==`, `!=`, `<`, `>`, `<=`, `>=`)
- Logical operators (`&&`, `||`, `!`)
- Bitwise operators (`&`, `|`, `^`, `<<`, `>>`, `&^`)
- Assignment operators (`=`, `+=`, `-=`, etc.)
- Address operators (`&` address-of, `*` dereference)
- Increment/decrement (`++`, `--` - statements, not expressions)
- Operator precedence

### 1.6 Control Flow
- `if` statements
- `if` with short statement
- `else` and `else if`
- `for` loop (only loop construct)
- `for` as `while`
- Infinite loop
- `range` clause (iterate over slices, maps, strings, channels)
- `break` and `continue`
- Labels and labeled statements
- `goto` statement
- `switch` statement (expression switch)
- `switch` without condition (clean if-else-if chain)
- `fallthrough` keyword
- Type switch

---

## 2. Composite Types

### 2.1 Arrays
- Fixed-size array declaration
- Array literals
- Array indexing
- Array length (`len()`)
- Arrays are value types
- Multi-dimensional arrays

### 2.2 Slices
- Slice declaration
- Slice literals
- Slice internal structure (pointer, length, capacity)
- `make()` for slices
- Slice indexing and slicing operations
- `len()` and `cap()`
- `append()` function
- Append mechanics (growth strategy, capacity doubling)
- Slice growth and reallocation (when backing array changes)
- Backing array details (shared vs independent)
- Copy slices (`copy()`)
- Slice as function parameters (pass by value of slice header)
- Nil slices vs empty slices
- Slice gotchas (shared backing arrays, append pitfalls, loop variable capture)

### 2.3 Maps
- Map declaration
- Map literals
- `make()` for maps
- Map internal structure (hash table pointer, buckets)
- Map implementation (hash buckets, load factor, resizing)
- Map iteration order (non-deterministic)
- Accessing map elements
- Inserting and updating
- Deleting elements (`delete()`)
- Checking key existence (comma-ok idiom)
- Iterating maps (`range`)
- Maps are not thread-safe (concurrent read/write crashes)
- Nil maps vs empty maps
- Map pass-by-value behavior (header contains pointer)

### 2.4 Strings
- String literals (interpreted and raw)
- String immutability
- String indexing (byte access, not rune)
- String length (`len()` returns bytes, not runes)
- String concatenation
- `strings` package basics
- Rune iteration (`for range` over string)
- UTF-8 encoding
- Converting string to `[]byte` and `[]rune`

### 2.5 Structs
- Struct declaration
- Struct literals (named and positional)
- Accessing fields
- Anonymous fields (embedding)
- Struct tags
- Struct memory layout
- Struct comparison (comparable if all fields comparable)
- Empty struct (`struct{}` - zero bytes)

### 2.6 Pointers
- Pointer declaration
- Address-of operator (`&`)
- Dereference operator (`*`)
- Pointer to struct field access (automatic dereferencing)
- Nil pointers
- Pointer comparison
- No pointer arithmetic (unlike C)
- When to use pointers (large structs, mutation, shared state)
- Value vs reference semantics (comprehensive understanding)

---

## 3. Functions

### 3.1 Function Basics
- Function declaration
- Parameters (single and multiple)
- Variadic parameters (`...`)
- Return values (single and multiple)
- Named return values
- Naked returns
- Function signatures and types
- Functions as values
- Function comparison (only comparable to `nil`)

### 3.2 Advanced Function Concepts
- Anonymous functions
- Closures (capturing variables)
- Higher-order functions (functions accepting/returning functions)
- Recursion
- `init()` functions (package initialization)
- `main()` function (program entry point)

### 3.3 Defer
- `defer` keyword
- Execution timing (function exit)
- LIFO order (stack behavior)
- Arguments evaluated immediately
- Defer with closures
- Defer in loops (gotcha - resource leaks)
- Defer modifying named return values
- Defer and panic recovery

### 3.4 Panic & Recover
- `panic()` function
- When to use panic (programmer errors, unrecoverable states)
- Panic unwinding stack
- `recover()` function
- Recovery only works in deferred functions
- Re-panicking
- Panic vs error returns (idiomatic Go prefers errors)

---

## 4. Methods & Interfaces

### 4.1 Methods
- Method declaration
- Method receivers (value vs pointer)
- Method sets
- When to use pointer receivers (mutation, large structs, consistency)
- Methods on non-struct types
- Methods vs functions
- Automatic dereferencing/referencing (Go convenience)

### 4.2 Interfaces
- Interface declaration
- Interface satisfaction (implicit)
- Method sets (value vs pointer receivers)
- Interface satisfaction rules (T vs *T)
- Empty interface (`interface{}` / `any`)
- Type assertions
- Type switches
- Interface values (internal structure: type pointer + value pointer)
- Dynamic dispatch
- Nil interface vs interface holding nil value
- Interface embedding
- Common interfaces (`io.Reader`, `io.Writer`, `fmt.Stringer`, `error`)
- Type assertion implementation details

### 4.3 Interface Patterns
- Accept interfaces, return concrete types
- Small interfaces (interface segregation)
- Interface composition
- Mocking with interfaces (testing)
- Duck typing

---

## 5. Error Handling

### 5.1 Error Basics
- `error` interface
- Creating errors (`errors.New()`, `fmt.Errorf()`)
- Returning errors (idiomatic Go - explicit error returns)
- Checking errors (if `err != nil`)
- Error wrapping (`%w` verb in `fmt.Errorf()`)
- Error unwrapping (`errors.Unwrap()`)
- `errors.Is()` (comparing wrapped errors)
- `errors.As()` (type assertions on wrapped errors)

### 5.2 Error Patterns
- Sentinel errors (exported package-level errors)
- Custom error types (structs implementing `error`)
- Error context and wrapping chains
- When to panic vs return error
- Don't ignore errors (avoid bare `_` assignments)

---

## 6. Concurrency (Go Runtime & Scheduler)

### 6.1 Goroutines
- `go` keyword
- Goroutine definition (user-space threads)
- Goroutine stack (initial ~2KB, grows dynamically)
- Creating goroutines
- Goroutine lifecycle
- Main goroutine exit behavior (program terminates)
- Goroutine leaks

### 6.2 Go Scheduler & Runtime
- Go Runtime
- Go Scheduler (M:N cooperative scheduler)
- G-M-P Model (G=goroutine, M=OS thread, P=logical processor)
- GOMAXPROCS (setting number of Ps)
- Cooperative scheduling
- Yield points (function calls, channel ops, blocking syscalls)
- Async preemption (Go 1.14+, forced after 10ms)
- Work stealing (load balancing)
- Queue population (global run queue, local run queues)
- Sysmon (system monitor thread)
- Blocking syscalls and M creation dynamics
- Network poller (epoll/kqueue integration for non-blocking I/O)
- netpoller integration with scheduler
- Runtime package basics

### 6.3 Channels
- Channel declaration
- Unbuffered channels (synchronous, rendezvous)
- Buffered channels (capacity N, blocks on N+1)
- Channel internal structure (hchan: buffer, waitq, lock)
- Channel operations (send, receive, close)
- Directional channels (send-only, receive-only)
- Closing channels (`close()`)
- Receiving from closed channel (zero value + `ok` flag)
- Range over channels
- Nil channels (block forever on send/receive)
- FIFO ordering
- Channel as function parameters (pass by value of pointer)
- Channel implementation details (runtime representation)

### 6.4 Select Statement
- `select` statement (multiplex channel operations)
- Select cases
- Default case (non-blocking)
- Select with nil channels (disabling cases)
- Random selection when multiple cases ready
- Select implementation (runtime mechanics)

### 6.5 Channel Patterns
- Timeout pattern (with `time.After`)
- Done/cancellation pattern (signaling with `close()`)
- Worker pool pattern
- Pipeline pattern
- Fan-out/fan-in pattern
- Semaphore pattern (limiting concurrency)
- Rate limiting with channels
- Context cancellation propagation

### 6.6 Synchronization Primitives
- `sync.Mutex` (mutual exclusion)
- `sync.RWMutex` (read-write mutex)
- `sync.WaitGroup` (counter-based coordination)
- `sync.Once` (one-time initialization)
- `sync.Cond` (condition variables)
- `sync.Pool` (object pooling)
- `sync.Map` (concurrent map)

### 6.7 Atomic Operations
- `sync/atomic` package
- Atomic load/store operations
- Atomic add/swap/compare-and-swap
- Lock-free synchronization
- When to use atomic vs mutex

### 6.8 Concurrency Concepts
- Race conditions
- Data races (formal definition from memory model)
- Deadlock
- Goroutine hang prevention
- Channels vs mutex (when to use each)
- Memory visibility and synchronization
- Happens-before relationships
- Memory ordering guarantees
- Safe concurrent patterns

---

## 7. Packages & Modules

### 7.1 Package Basics
- Package declaration
- Package naming conventions
- Import statements
- Import paths
- Blank imports (`import _`)
- Import aliases
- Package initialization order
- Internal packages

### 7.2 Go Modules
- `go.mod` file
- `go.sum` file (checksums for security)
- Module path
- Semantic versioning (major.minor.patch)
- `go mod init`
- `go mod tidy`
- `go get` (adding dependencies)
- `go mod vendor`
- `go mod why` (dependency explanation)
- `go mod graph` (dependency graph)
- Module replacement (`replace` directive)
- Module versioning (major version suffixes, v2+)
- Minimal version selection (MVS algorithm)
- Go workspaces (`go.work` - Go 1.18+)

### 7.3 Package Organization
- Project structure conventions
- `cmd/` directory (entry points)
- `pkg/` directory (libraries)
- `internal/` directory (unexported packages)
- Cyclic imports (not allowed)

---

## 8. Testing

### 8.1 Testing Basics
- `testing` package
- Test file naming (`_test.go`)
- Test function signature
- `t.Error()`, `t.Fail()`, `t.Fatal()`
- Running tests (`go test`)
- Test coverage (`go test -cover`)
- Verbose output (`-v` flag)
- Running specific tests (`-run` flag)

### 8.2 Table-Driven Tests
- Table-driven test pattern
- Test case structs
- Looping over test cases
- Subtests (`t.Run()`)

### 8.3 Benchmarking
- Benchmark function signature
- `b.N` (iteration count)
- Running benchmarks (`go test -bench`)
- `b.ResetTimer()`
- Benchmark memory allocations (`-benchmem`)

### 8.4 Examples
- Example function naming
- Verifiable examples (Output comments)
- Examples in documentation

### 8.5 Advanced Testing
- Test fixtures and setup/teardown
- Test helpers (`t.Helper()`)
- Parallel tests (`t.Parallel()`)
- Skipping tests (`t.Skip()`)
- Testing main package
- Integration tests
- Mocking patterns (interfaces)

---

## 9. Standard Library (Key Packages)

### 9.1 I/O
- `io` package
  - `io.Reader` interface
  - `io.Writer` interface
  - `io.Copy()`
  - `io.ReadAll()`
  - `io.EOF`
- `io/ioutil` (deprecated - functions moved to `io` and `os`)
- `bufio` package
  - Buffered reading/writing
  - `bufio.Scanner` (line-by-line reading)
  - `bufio.Reader`, `bufio.Writer`

### 9.2 File System
- `os` package
  - File operations (`os.Open`, `os.Create`, `os.ReadFile`, `os.WriteFile`)
  - File info (`os.Stat`, `os.FileInfo`)
  - Directory operations (`os.Mkdir`, `os.ReadDir`)
  - Environment variables (`os.Getenv`, `os.Setenv`)
  - Command-line arguments (`os.Args`)
  - Process exit (`os.Exit`)
- `path/filepath` package
  - Path manipulation
  - Walking directories (`filepath.Walk`)
  - Glob patterns

### 9.3 Formatting & String Manipulation
- `fmt` package
  - Formatted I/O (`fmt.Printf`, `fmt.Sprintf`)
  - Verbs (`%v`, `%+v`, `%#v`, `%T`, `%d`, `%s`, `%q`, `%w`, etc.)
  - `fmt.Println()`, `fmt.Print()`
  - `fmt.Scan()` family
- `strings` package
  - String manipulation (`Split`, `Join`, `Replace`, `Trim`, etc.)
  - String searching (`Contains`, `HasPrefix`, `HasSuffix`, `Index`)
  - `strings.Builder` (efficient string building)
- `strconv` package
  - String conversions (`Atoi`, `Itoa`, `ParseInt`, `FormatInt`, etc.)

### 9.4 Data Structures & Algorithms
- `sort` package
  - Sorting slices (`sort.Ints`, `sort.Strings`, `sort.Slice`)
  - Custom sorting (implementing `sort.Interface`)
  - Binary search (`sort.Search`)
- `container/list` (doubly linked list)
- `container/heap` (heap interface)
- `container/ring` (circular list)

### 9.5 Encoding
- `encoding/json`
  - JSON marshaling (`json.Marshal`)
  - JSON unmarshaling (`json.Unmarshal`)
  - Struct tags for JSON
  - JSON encoder/decoder (streaming)
- `encoding/xml`
- `encoding/csv`
- `encoding/base64`
- `encoding/hex`
- `encoding/gob` (Go binary encoding)

### 9.6 Networking
- `net` package
  - TCP/UDP connections (`net.Dial`, `net.Listen`)
  - `net.Conn` interface
  - IP address handling
- `net/http`
  - HTTP client (`http.Get`, `http.Post`, `http.Client`)
  - HTTP server (`http.ListenAndServe`, `http.Handler`, `http.HandlerFunc`)
  - Request and Response types
  - Middleware pattern
  - ServeMux (routing)
  - HTTP/2 support
- `net/url` (URL parsing)

### 9.7 Time & Scheduling
- `time` package
  - `time.Time` type
  - Current time (`time.Now`)
  - Time formatting and parsing (reference time: Mon Jan 2 15:04:05 MST 2006)
  - Duration type (`time.Duration`)
  - Timers (`time.NewTimer`, `time.After`)
  - Tickers (`time.NewTicker`, `time.Tick`)
  - Sleep (`time.Sleep`)
  - Time zones

### 9.8 Context
- `context` package
  - `context.Context` interface
  - `context.Background()`, `context.TODO()`
  - `context.WithCancel()` (cancellation)
  - `context.WithTimeout()` (timeout)
  - `context.WithDeadline()` (deadline)
  - `context.WithValue()` (request-scoped values)
  - Context propagation in APIs
  - Context cancellation patterns

### 9.9 Reflection
- `reflect` package
  - `reflect.Type` and `reflect.Value`
  - Type inspection
  - Value manipulation
  - Struct tag reading
  - When to use reflection (use sparingly)

### 9.10 Regular Expressions
- `regexp` package
  - Compiling regex (`regexp.Compile`, `regexp.MustCompile`)
  - Matching (`MatchString`, `Match`)
  - Finding (`FindString`, `FindAllString`)
  - Replacing (`ReplaceAllString`)

### 9.11 Math & Random
- `math` package (constants, functions)
- `math/rand` (pseudo-random numbers)
- `crypto/rand` (cryptographically secure random)

### 9.12 Hashing & Crypto
- `hash` package and subpackages (`hash/crc32`, `hash/fnv`)
- `crypto` package
  - `crypto/sha256`, `crypto/md5` (hashing)
  - `crypto/aes` (encryption)
  - `crypto/tls` (TLS connections)
  - `crypto/x509` (certificates)

### 9.13 Logging
- `log` package
  - Basic logging (`log.Println`, `log.Printf`, `log.Fatal`)
  - Custom loggers (`log.New`)
  - Log flags (timestamp, file, line)
- `log/slog` (structured logging - Go 1.21+)

### 9.14 Flags & CLI
- `flag` package (command-line flag parsing)

### 9.15 Templates
- `text/template` (text templating)
- `html/template` (HTML templating with auto-escaping)

### 9.16 Errors (Advanced)
- `errors` package
  - `errors.New`, `errors.Is`, `errors.As`, `errors.Unwrap`
  - Error wrapping with `%w`

### 9.17 Runtime & Debug
- `runtime` package
  - Goroutine control (`runtime.Gosched`, `runtime.Goexit`)
  - GC control (`runtime.GC`, `runtime.ReadMemStats`)
  - Stack traces (`runtime.Stack`, `runtime.Caller`, `runtime.Callers`)
  - Memory statistics (`runtime.MemStats`)
  - CPU count (`runtime.NumCPU`, `runtime.GOMAXPROCS`)
  - Version info (`runtime.Version`)
- `runtime/debug` package
  - Build info (`debug.ReadBuildInfo`)
  - Stack traces (`debug.Stack`, `debug.PrintStack`)
  - GC control (`debug.SetGCPercent`, `debug.FreeOSMemory`)
  - Panic on unexpected conditions (`debug.SetPanicOnFault`)
- `runtime/pprof` (programmatic profiling)
- `runtime/trace` (execution tracing)

### 9.18 Go Tooling Packages
- `go/parser` (parse Go source files)
- `go/ast` (abstract syntax tree)
- `go/token` (token definitions)
- `go/types` (type checker)
- `go/format` (format AST as Go code)
- `go/printer` (print AST)
- `go/build` (build context and constraints)
- `go/doc` (extract documentation)

### 9.19 System Interaction
- `syscall` package (low-level OS syscalls)
- `os/exec` (run external commands)
- `os/signal` (signal handling)
- `os/user` (user account lookups)
- `plugin` package (load Go plugins at runtime)

### 9.20 Other Useful Packages
- `bytes` (byte slice manipulation, `bytes.Buffer`)
- `unicode` (Unicode properties)
- `image` (image processing)
- `database/sql` (SQL database interface)
- `archive/zip`, `archive/tar` (archive formats)
- `compress/gzip`, `compress/zlib` (compression)

---

## 10. Tooling

### 10.1 Go Command
- `go run` (compile and run)
- `go build` (compile packages)
- `go install` (install binaries)
- `go test` (run tests)
- `go fmt` (format code)
- `go vet` (report suspicious constructs)
- `go mod` (module maintenance)
- `go get` (download and install)
- `go doc` (show documentation)
- `go clean` (remove build artifacts)
- `go generate` (code generation)
- `go list` (list packages)
- `go env` (print environment)
- `go work` (workspace commands - Go 1.18+)
- `go version -m` (build info from binary)
- `go mod why` (explain why package is needed)
- `go mod graph` (print module dependency graph)

### 10.2 Code Quality Tools
- `gofmt` (standard formatter)
- `goimports` (manage imports + format)
- `go vet` (static analysis)
- `golint` / `staticcheck` (linters)
- `go fix` (update code for new APIs)

### 10.3 Debugging & Profiling
- `delve` (debugger)
- `pprof` (profiling)
  - CPU profiling
  - Memory profiling
  - Goroutine profiling
  - Block profiling
  - Mutex profiling
- Race detector (`go test -race`, `go run -race`)
- Tracing (`go tool trace`)

### 10.4 Documentation
- `go doc` command
- `godoc` server
- Doc comments (convention)
- Package documentation structure

### 10.5 Build & Compilation
- Build constraints (build tags, `//go:build`)
- Cross-compilation (GOOS, GOARCH)
- Compiler directives (e.g., `//go:generate`, `//go:embed`)
- Linker flags (`-ldflags`)
- Build modes (`-buildmode`: default, exe, pie, plugin, c-shared, c-archive)
- Static linking vs dynamic linking
- Binary size optimization (stripping symbols)
- Vendor directory

---

## 11. Advanced Language Features

### 11.1 Generics (Go 1.18+)
- Type parameters
- Type constraints
- Generic functions
- Generic types
- Interface constraints
- `any` (alias for `interface{}`)
- `comparable` constraint
- Type inference with generics
- Generic usage patterns

### 11.2 Embedding
- Struct embedding (composition)
- Interface embedding
- Method promotion
- Embedding vs inheritance

### 11.3 Memory Management
- Stack vs heap allocation
- Escape analysis (when variables escape to heap)
- Garbage collector (concurrent mark-and-sweep)
- GC phases (mark, sweep)
- Write barriers
- GC tuning (GOGC environment variable)
- Memory profiling
- Memory leaks (common causes)
- Object lifecycle
- Finalizers (`runtime.SetFinalizer`)

### 11.4 Unsafe Operations
- `unsafe` package
- `unsafe.Pointer`
- Pointer arithmetic workarounds
- Size and alignment (`unsafe.Sizeof`, `unsafe.Alignof`, `unsafe.Offsetof`)
- When to use unsafe (rarely - low-level systems code, performance-critical paths)

### 11.5 CGo
- Calling C from Go
- Importing C libraries
- CGo performance considerations
- CGo and Go scheduler (M blocking on syscalls)

### 11.6 Assembly
- Writing assembly in Go
- `//go:noescape` and other directives
- When to use assembly (highly performance-critical code)

---

## 12. Patterns & Best Practices

### 12.1 Idiomatic Go
- Accept interfaces, return structs
- Error handling patterns (explicit returns)
- Small interfaces
- Avoid premature abstraction
- Prefer composition over inheritance
- Avoid global state
- Use `defer` for cleanup
- Don't communicate by sharing memory, share memory by communicating

### 12.2 Common Patterns
- Functional options pattern
- Constructor patterns (zero values, `New()` functions)
- Builder pattern (less common in Go)
- Factory pattern
- Singleton pattern (using `sync.Once`)
- Observer pattern (channels)
- Iterator pattern (`range`)

### 12.3 Advanced Patterns
- Graceful shutdown pattern (context, signal handling)
- Circuit breaker pattern
- Retry and exponential backoff
- Rate limiting patterns
- Request-scoped data with context (patterns and anti-patterns)
- Multi-error handling (aggregating errors)
- Error tree patterns

### 12.4 Project Organization
- Flat package structure
- Domain-driven package names
- Avoiding package cycles
- Separating concerns
- Repository pattern (for data access)

### 12.5 Performance
- Benchmarking methodology
- Profiling and optimization workflow
- Reducing allocations
- Reusing buffers and objects (`sync.Pool`)
- String concatenation (`strings.Builder` vs `+=`)
- Slice preallocation (capacity hints)
- Map preallocation (size hints)
- Avoiding reflection in hot paths
- Inlining and compiler optimizations

### 12.6 Configuration & 12-Factor Apps
- Environment variables
- Configuration files (JSON, YAML, TOML)
- Configuration management libraries
- Secrets management

---

## 13. Ecosystem & Real-World Usage

### 13.1 Common Libraries (not in stdlib)
- Web frameworks (Gin, Echo, Fiber)
- ORMs (GORM, sqlx)
- CLI libraries (Cobra, urfave/cli)
- Validation libraries (validator)
- Logging (logrus, zap)
- Configuration (viper)
- Testing (testify)

### 13.2 Application Types
- Web servers and REST APIs
- gRPC services
- CLI tools
- Microservices
- System utilities
- DevOps tooling (Docker, Kubernetes written in Go)
- Cloud-native applications

### 13.3 Deployment
- Building Docker images (multi-stage builds)
- Container orchestration (Kubernetes)
- Environment configuration
- Graceful shutdown
- Health checks
- Metrics and observability (Prometheus)

---

## 14. Go Evolution & Version Features

### 14.1 Major Version Milestones
- Go 1.0 (stability promise)
- Go 1.5 (self-hosting compiler, GC improvements)
- Go 1.11 (modules introduced)
- Go 1.13 (errors wrapping)
- Go 1.14 (async preemption)
- Go 1.16 (modules on by default, embed)
- Go 1.18 (generics, fuzzing)
- Go 1.20+ (continued improvements)

### 14.2 Special Features by Version
- `//go:embed` directive (Go 1.16)
- Fuzzing (`testing.F`) (Go 1.18)
- `any` and `comparable` (Go 1.18)
- Structured logging `log/slog` (Go 1.21)

---

## Notes

- **Excluded:** Generic computer science concepts (OS threads, CPU cores, processes, OS scheduler, caches) that are not Go-specific
- **Included:** Go's implementation of concurrency (goroutines, Go scheduler, G-M-P model)
- **Focus:** Language spec, standard library, common patterns, and tooling
- **Granularity:** Matches current vault style - breaks topics into learnable chunks
- **Usage:** Check off areas you've explored; vault files will document the details
