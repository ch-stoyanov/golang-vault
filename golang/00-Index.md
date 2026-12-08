# Index - Threading & Concurrency

#meta

**Start here** to explore concepts. See [[00-Learning Map]] to track your progress.

## Vault Organization

This vault uses **granular files with heavy cross-linking**:
- Each concept = one file
- Links (`[[like this]]`) show connections  
- Use Obsidian's graph view to see relationships
- Topics marked 🔵 are queued for future exploration

## Core Hardware
- [[CPU Core]] - Physical workers executing instructions
- [[Cache]] - Fast memory on cores (L1/L2/L3)
- [[CPU Registers]] 🔵 - Tiny ultra-fast storage in CPU (to explore)
- [[RAM]] 🔵 - main memory where data lives

## Threading Concepts
- [[OS Thread]] - Heavy thread managed by OS (~1MB stack)
- [[User Thread]] - Light thread managed by program (~2KB initial stack, grows dynamically)
- [[Goroutine]] - Go's user thread implementation

## Schedulers
- [[OS Scheduler]] - Assigns OS threads to cores (timer-based)
- [[Go Scheduler]] - Assigns goroutines to OS threads (cooperative)
- [[Go Runtime]] - Contains scheduler and more

## Thread Components
- [[Program Counter]] - Tracks which instruction to execute
- [[Stack]] - Local variables, function calls
- [[Thread Anatomy]] 🔵 - complete thread structure

## Operations
- [[Context Switch]] - Changing which thread runs (expensive!)
- [[Yield Points]] - Where goroutines can be switched
- [[Async Preemption]] - Forced preemption after 10ms (Go 1.14+)
- [[Queue Population]] - How goroutine queues get filled across threads
- [[Go Program Execution Flow]] - Step-by-step: from `go run` to executing goroutines

## Processes
- [[Process]] - Isolated program with own memory
- Creates multiple [[OS Thread|OS threads]]
- [[Thread Pool]] 🔵 - reusing threads efficiently

## Concurrency & Synchronization

**Concurrency Primitives:**
- [[context]] - standardized cancellation, timeouts, and request-scoped values across API boundaries; tree structure propagates cancellation; best practices (context as first param, never store in structs, WithValue guidelines); context vs channels

**sync Package (Synchronization Primitives):**
- [[Sync Package]] - Standard library package for shared memory synchronization primitives (Mutex, RWMutex, WaitGroup, Once, Pool, Map, Cond)
- [[Mutex]] - mutual exclusion locks to prevent race conditions
- [[sync.WaitGroup]] - counter-based coordination to wait for goroutine completion
- [[rwmutex]] - read/write lock allowing multiple concurrent readers OR one exclusive writer; prevents writer starvation by blocking new readers when writer waits
- [[Writer Starvation]] - problem where endless readers block writer forever; RWMutex prevents this
- [[sync.Once]] - ensure function runs exactly once (thread-safe lazy initialization, panic marks as done, error handling gotcha)

**Other Synchronization:**
- [[Race Conditions]] - concurrent access bugs
- [[Atomic Operations]] - lock-free synchronization with CPU hardware instructions; fast but only for simple operations (read/write/increment/CAS); used in Go scheduler for work stealing
- [[Deadlock]] - circular wait when goroutines block forever
- [[Channels]] - pipe/queue for goroutine communication (unbuffered, buffered, closing, range, select); internal structure (pointer to buffer) explains pass-by-value behavior
- [[Channel Blocking]] - how goroutines park/wake on channels using wait queues (recvq/sendq), direct handoff optimization, three goroutine states (running/runnable/waiting)
- [[Directional Channels]] - send-only/receive-only type restrictions for compile-time safety
- [[Select Statement]] - multiplexing multiple channel operations, random case selection, nil/closed channel behaviors, time.After gotcha
- [[Channel Patterns]] - common idioms (timeout, done/cancel, worker pools, pipelines)
  - [[Timeout Pattern]] - limit wait time with timers (gotchas: loops, cancellation)
  - [[Done Cancellation Pattern]] - graceful shutdown signaling
  - [[Worker Pool Pattern]] - fixed number of workers processing tasks from shared queue
- [[Channels vs Mutex]] - when to use channels vs mutexes for synchronization

**Completed I/O & System:**
- [[Blocking IO]] - blocking vs non-blocking I/O, network vs file I/O handling, thread scalability, how Go's netpoller avoids M blocking
- [[Network Poller]] - runtime component using epoll/kqueue to manage non-blocking network I/O, netpoller thread architecture, goroutine parking/waking on network events, enables millions of concurrent connections without blocking OS threads
- [[Syscall]] - system calls bridging user space to kernel space, blocking vs non-blocking syscalls, how Go handles file I/O (M blocks, P detaches) vs network I/O (non-blocking with netpoller), thread explosion problem with many concurrent blocking syscalls

**To Explore 🔵:**
- [[time Package]] 🔵 - time.After, time.NewTimer, time.Tick for timeouts and scheduling
- [[Scheduler Synchronization Mechanisms]] 🔵 - atomics vs locks in scheduler design

**Memory & Performance:**
- [[Garbage Collector]] - automatic memory management using mark-and-sweep; concurrent with brief STW pauses; GOGC controls trigger frequency; detect issues with gctrace; reduce pressure by minimizing heap allocations
- [[Memory Leaks]] - logical leaks where memory stays reachable but unused (goroutine leaks from blocked channels, time.After in loops, unbounded caches, defer accumulation, context leaks); detection with NumGoroutine/pprof/goleak; prevention patterns
- [[Write Barriers]] 🔵 - compiler-inserted checks on pointer writes during GC marking to enable safe concurrent collection
- [[Heap]] - shared memory region for dynamic allocations; size classes and per-P caching for speed; slower than stack due to fragmentation, metadata, and GC overhead; compiler decides stack vs heap via escape analysis
- [[Escape Analysis]] - compiler optimization determining stack vs heap allocation; six escape rules (return pointer, long-lived storage, goroutine capture, too large, unknown size, interface assignment); conservative approach favoring correctness; check with -gcflags='-m'
- [[Stack Growth]] - runtime mechanism dynamically expanding goroutine stacks from 2KB as needed; function entry checks, copy-and-adjust process, pointer adjustment with stack maps, lazy shrinking during GC
- [[Virtual Memory]] - process memory isolation
- [[Cache Coherency]] - multi-core cache synchronization

**Advanced Go:**
- [[G-M-P Model]] - Go scheduler internals (G=goroutine, M=thread, P=context)
- [[Work Stealing]] - load balancing algorithm
- [[CGo]] - calling C from Go
- [[GOMAXPROCS]] - setting P count (default=cores, container gotcha!)
- [[Sysmon]] - system monitor background thread (outside G-M-P)
- [[Thread Creation Dynamics]] 🔵 - how GOMAXPROCS affects thread count
- [[Queue Implementation Details]] 🔵 - queue sizes across Go versions
- [[Scheduler Optimizations]] 🔵 - tuning parameters like 61-iteration check

**Go Language Features:**
- [[pointers]] - pass by value vs reference, address-of (&), dereference (*), when to use pointers, *[]int anti-pattern, WaitGroup/Mutex pointer requirement
- [[Auto Dereference]] - syntactic feature allowing ptr.Field (same as (*ptr).Field); works with dot notation (fields/methods) but not brackets (indexing); makes code cleaner and refactoring-friendly
- [[defer]] - LIFO execution on function exit, argument evaluation timing, defer-in-loops gotcha
- [[Loop Variable Capture]] - bug where closures/goroutines capture loop variable reference instead of value, causing all to see final value; fixed in Go 1.22+ with per-iteration variables; pass as argument or shadow variable to fix
- [[Zero Value Pattern]] - Go design pattern where types are usable without initialization (sync primitives follow this, maps/channels don't); transitivity property, lazy initialization with sync.Once
- [[Method Receivers]] 🔵 - value vs pointer receivers, when to use each, Go's auto-deref/ref convenience, interface satisfaction rules (pointer receiver = only *T satisfies interface)
- [[Interfaces]] 🔵 - abstract types defining method signatures; implicit satisfaction (no "implements" keyword); enables polymorphism; method sets determine satisfaction; empty interface; type assertions
- [[Embedding]] 🔵 - composition over inheritance; embedded types promote fields and methods; anonymous fields in structs; method forwarding; alternative to class inheritance
- [[Anonymous Functions]] 🔵 - functions without names (closures), can be defined inline, capture variables from surrounding scope, commonly used with goroutines and callbacks
- [[new]] - built-in allocating zeroed memory returning pointer; rarely used (prefer &T{} composite literals)
- [[make]] - built-in allocating and initializing slices/maps/channels (only three types); returns value not pointer; essential for maps/channels (not zero-value usable)

**Go Data Structures:**
- [[primitives]] - built-in value types (int, bool) with true copy-on-assignment; zero values always usable (0, false)
- [[strings]] - immutable byte sequences with hidden {ptr, len} struct; UTF-8 encoding (byte vs rune); cheap substrings, expensive concatenation (use strings.Builder); zero value "" always usable; cannot be nil
- [[slices]] - dynamic view into array with three-field header (ptr, len, cap); pass-by-value shares array; append reallocation behavior; slicing operations and capacity gotchas; three-index slicing; copy for independence; nil vs empty slice
- [[maps]] - hash table with single pointer (pass-by-value shares state); comparable key requirement; nil map gotchas (read OK, write panics); cannot address elements; randomized iteration order; concurrent access requires sync; map+Mutex vs sync.Map
- [[structs]] - composite value type grouping related fields; value vs pointer creation convention (simple data vs stateful objects); zero-value transitivity; field composition and embedding; comparability rules; struct tags for metadata; method receiver preview
- [[Arrays]] 🔵 - fixed-size value types vs slices

**Computer Science Fundamentals:**
- [[Cooperative vs Preemptive Scheduling]] - Who decides when to switch (task vs scheduler)
- [[M:N Threading]] - mapping M user threads to N OS threads
- [[Concurrency vs Parallelism]] - Concurrency (structure/dealing with multiple things) vs parallelism (execution/doing multiple things simultaneously); concurrency enables but doesn't require parallelism; 10k goroutines on 8 cores explained
- [[Timer Interrupt]] 🔵 - hardware-triggered scheduling
- [[Assembly Language]] 🔵 - low-level instructions

**Security:**
- [[Hash DOS]] - denial of service via hash collision attacks; predictable hash functions allow precomputed collision payloads; 2011 attacks on PHP/Python/Ruby/Java; Go's defense with random hash seeds per program run; limitations and additional defense layers

**Networking Fundamentals:**
- [[socket]] - network connection endpoint (file descriptor for network I/O); listening vs connection sockets, socket buffers, blocking vs non-blocking behavior
- [[Epoll Kqueue]] - OS APIs (epoll/Linux, kqueue/BSD-macOS) for I/O multiplexing to monitor thousands of file descriptors efficiently without thread-per-connection overhead

## Learning Map

See [[Learning Map]] for:
- What you've completed
- Open questions to explore
- Ultimate goals (Go scheduler internals, blocking problems)
