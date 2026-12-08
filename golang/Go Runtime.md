# Go Runtime

**What it is**: Code compiled into every Go binary that provides Go's features

## Key Insight
- **Compiler** = translator (Go → machine code)
- **Runtime** = library code included in binary
- **Runtime runs when program runs**

NOT the compiler. Compiler translates; runtime makes features work.

## What's Inside

**Core Components:**
- [[Go Scheduler]] - manages [[Goroutine|goroutines]]
- **Memory Allocator** - manages [[Heap]] 🔵 allocations (mcache, size classes, mmap for large objects)
- [[Garbage Collector]] - frees unused memory
- [[Network Poller]] - handles non-blocking network I/O
- [[Sysmon]] - system monitor (preemption, netpoller polling, scavenging)

**Memory Management:**
- [[Goroutine]] creation/management
- [[Stack Growth]] - grows/shrinks [[Stack|stacks]]

**Language Features:**
- [[Channels]] - communication
- [[Panic and Recover]] 🔵 - error handling
- [[Interface]] 🔵 - dynamic dispatch
- [[Type Information]] 🔵 - reflection

All these features are compiled into every Go binary and available at runtime.

## Why "Hello World" is 1-2MB

Entire runtime included, even for simple programs.

Compare: C "Hello World" = ~10KB (no runtime)

## How Runtime Becomes First Instructions

Binary entry point → runtime initialization → user's `main()`

The runtime must initialize before user code runs. [[Program Entry Point]] 🔵 details this initialization sequence, including how [[Go Scheduler]] and [[Goroutine]] management start.

## Understanding the Runtime

The [[Go Scheduler]] is part of the runtime, not the compiler. The runtime is compiled into your binary and executes when your program runs, while the compiler only translates your source code. This distinction clarifies how components like the [[Go Scheduler]] and [[Garbage Collector]] operate - they're runtime features, not compile-time transformations.

