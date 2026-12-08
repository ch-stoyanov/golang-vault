# Interview-Style Questions

#meta

**Purpose:** Self-testing questions - NOT for Claude to read during testing sessions

**Instructions:** Add questions here as you learn. Use checkboxes to track what you've practiced.

---

## Concurrency Fundamentals (50% of senior interviews)

### Goroutines & Scheduling
- [ ] Goroutines vs OS threads - explain the difference
- [ ] What happens when you spawn 1M goroutines?
- [ ] Explain the G-M-P scheduler model
- [ ] Why does P exist in the G-M-P model?
- [ ] How does work stealing work?
- [ ] What is M:N threading?

### Channels
- [ ] Explain buffered vs unbuffered blocking behavior
- [ ] What happens with nil channels?
- [ ] When are channels a BAD choice? (vs mutex)
- [ ] FIFO ordering guarantees
- [ ] Design patterns: fan-in/fan-out, worker pools
- [ ] Design a bounded worker pool with backpressure

### Synchronization & Safety
- [ ] Mutex vs Channels - when to use each?
- [ ] What causes race conditions?
- [ ] Explain deadlock, livelock, starvation
- [ ] How does Go detect deadlock?
- [ ] How would you debug a goroutine leak?
- [ ] How would you debug a memory leak despite GC?

### Context & Cancellation
- [ ] Context cancellation patterns
- [ ] Timeout propagation
- [ ] When to use context.WithCancel vs context.WithTimeout?

### Select Patterns
- [ ] Select statement behavior with multiple ready cases
- [ ] Non-blocking select with default
- [ ] Timeout patterns with time.After
- [ ] Done signal patterns

---

## Runtime Internals (Senior-level filter)

### Memory & Allocation
- [ ] Stack vs heap - what goes where?
- [ ] What is escape analysis?
- [ ] Why did this variable escape to heap? (example needed)
- [ ] How to minimize heap allocations?
- [ ] Memory layout of structs

### Garbage Collection
- [ ] GC behavior and phases
- [ ] How to reduce GC pressure?
- [ ] What causes stop-the-world pauses?

### Scheduler Deep Dive
- [ ] How does the Go scheduler switch goroutines?
- [ ] Yield points and async preemption
- [ ] GOMAXPROCS - what does it control?
- [ ] Sysmon - what does it do?

---

## Performance & Profiling

- [ ] How to use pprof for CPU profiling?
- [ ] How to use pprof for memory profiling?
- [ ] Find the bottleneck in this code (need examples)
- [ ] Why is this allocating? (need examples)
- [ ] Slice capacity optimization
- [ ] Map pre-allocation patterns

---

## Idiomatic Go & Design

### Language Philosophy
- [ ] Interfaces over inheritance - explain
- [ ] Composition patterns
- [ ] Error handling philosophy (no exceptions)
- [ ] "Don't communicate by sharing memory, share memory by communicating"

### API Design
- [ ] Design a clean Go API (need examples)
- [ ] How do you structure large Go services?
- [ ] Package design & boundaries

---

## Systems & Architecture (Very important at senior level)

### Distributed Systems
- [ ] Design a high-throughput API in Go
- [ ] How do you prevent cascading failures?
- [ ] Timeouts, retries, circuit breakers
- [ ] Rate limiter design

### Production Issues
- [ ] Service memory keeps growing - what do you check?
- [ ] Goroutine leak detection
- [ ] Deadlocks in production - how to diagnose?
- [ ] Logging and tracing strategies

---

## Coding Challenges (Real-world, not LeetCode)

- [ ] Thread-safe cache implementation
- [ ] Rate limiter implementation
- [ ] Worker queue with bounded concurrency
- [ ] HTTP handler with context cancellation
- [ ] Fix non-thread-safe code (need examples)

---

**Note:** This file is prefixed with `_` to signal it's private and should not be referenced in other vault files.
