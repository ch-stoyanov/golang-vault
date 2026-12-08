# Process

**What it is**: Isolated program instance with own memory space

## Properties
- **Own memory space**: Can't access other processes' memory (see [[Virtual Memory]] 🔵)
- **Heavy to create**: ~100ms, lots of OS setup
- **Contains threads**: At least 1 [[OS Thread]] (main thread)
- **Isolated**: Security boundary between programs (see [[Memory Protection]] 🔵)

## Examples
- Notepad = 1 process
- Chrome = 1 process (or multiple for tabs)
- Your terminal = 1 process
- Go program = 1 process

## What It Contains
- At least 1 [[OS Thread]] (main thread)
- Usually 5-20 [[OS Thread|threads]] for different tasks
- Code (the program's instructions)
- [[Memory Space]] 🔵 (heap, stacks for all threads)
- [[File Handles]] 🔵, [[Network Connections]] 🔵

## Process vs Thread
- **Process**: Program instance, isolated
- **[[OS Thread]]**: Execution unit within process

## When You Open a Program
1. OS creates new process
2. OS creates main [[OS Thread]]
3. OS loads binary into RAM (all code at once)
4. Main thread starts executing (runtime → your main())
5. Program creates more [[OS Thread|threads]] as needed

Example: Open Notepad
- 1 new process
- ~5-10 new threads
- Added to ~500 existing threads competing for [[CPU Core|cores]]

## Why Processes Are Isolated
- Safety: Chrome crash doesn't kill Notepad
- Security: Notepad can't read Chrome's memory
- [[OS Thread|OS threads]] belong to one process
- Can't mix [[User Thread|user threads]] from different processes

## How Processes and Threads Work Together

You cannot mix goroutines and Erlang processes on the same OS thread because [[OS Thread|OS threads]] belong to a single process. A Go program runs as one process, while an Erlang program runs as a different process, each with its own memory space. Since processes cannot share threads, [[Goroutine|Goroutines]] remain managed by the [[Go Scheduler]] within the Go process boundaries.

The OS loads the entire binary into memory when creating a process. The OS creates the main [[OS Thread|thread]] first, then loads the complete binary into [[RAM]]. A thread doesn't "contain" instructions - it just points to them via the [[Program Counter]]. All code loads at once (runtime plus main plus all functions), and threads function as pointers and state rather than containers of code.

Processes provide isolation (see [[Virtual Memory]] 🔵) and contain [[OS Thread|threads]] that may use [[Thread Pool]] 🔵 pattern. Communication between isolated processes requires [[Inter-Process Communication]] 🔵 mechanisms.
