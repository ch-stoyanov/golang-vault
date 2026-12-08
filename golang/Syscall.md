**What it is:** A system call to the OS kernel that bridges from user space to kernel space for operations requiring OS help with privileged resources (files, network, processes, memory)

## User Space vs Kernel Space

Modern operating systems separate execution into two privilege levels. User space is where your program runs with limited privileges - it can read RAM allocated to your process and use the CPU for computation, but cannot directly access hardware. Kernel space is where the OS kernel executes with full control over hardware (disk, network, timers, memory allocation).

When your program needs something only the kernel can do (read a file, send a network packet, create a thread), it makes a syscall. The CPU switches from user mode to kernel mode, the kernel performs the operation, and control returns to your program. This boundary crossing is how Go (and any user program) interacts with the OS.

## What Requires Syscalls

Operations that require syscalls involve resources the OS manages:

**Requires syscalls:**
- File I/O - `read()`, `write()`, `open()`, `close()` (disk access)
- Network I/O - `socket()`, `send()`, `recv()`, `accept()` (network hardware)
- Thread management - `clone()`, `pthread_create()` (creating [[OS Thread|OS threads]])
- Time operations - `gettimeofday()`, `nanosleep()` (hardware clock)
- Memory allocation - `mmap()`, `brk()` (requesting RAM from OS)
- Process control - `fork()`, `exec()`, `exit()` (creating/ending processes)

**No syscall needed:**
- RAM access - reading/writing variables in allocated memory
- CPU computation - arithmetic, logic, function calls
- Function calls within your program - pure user-space execution

The OS pre-allocates RAM to your [[Process|process]], and you use it freely without syscalls for each read/write.

## Two Types of Syscalls

### Blocking Syscalls

A blocking syscall causes the [[OS Thread]] (M in Go) to wait in the kernel until the operation completes. The thread transitions from Running → Blocked state, sleeping in kernel space.

Examples include file I/O (`read()` waits for disk), `nanosleep()` (waits for time to elapse), and blocking socket operations. The M cannot do other work while blocked - it sits idle until the kernel returns control.

### Non-blocking Syscalls

Fast syscalls that return immediately without waiting. Examples include `getpid()` (reading process ID from kernel data structure) and `gettimeofday()` (reading hardware clock). These complete so quickly that blocking isn't an issue - the M makes the call and continues immediately.

## How Go Handles Syscalls

Go's runtime handles blocking and non-blocking syscalls differently to maximize efficiency.

### File I/O (Blocking)

When a [[Goroutine|goroutine]] performs blocking file I/O like `file.Read()`:

**1. Syscall begins** - The goroutine running on M1 calls a blocking syscall (e.g., `read()`). The M hands control to the OS kernel.

**2. M blocks in kernel** - The M waits in kernel space for the disk operation to complete. The thread is sleeping, using no CPU but still consuming memory (approximately 1MB stack).

**3. P detaches** - The runtime detects the blocking syscall and detaches the P from M1. The [[G-M-P Model|P]] cannot sit idle - it holds the local run queue with other goroutines waiting to execute.

**4. New M acquires P** - The runtime creates a new M (M2) or reuses one from the idle pool. M2 acquires the now-free P and continues executing other goroutines from the P's local queue.

**5. Syscall completes** - Eventually the disk I/O finishes. M1 wakes from the kernel with the result.

**6. Goroutine resumes** - M1 tries to acquire a P to continue running its goroutine. If a P is available, it reattaches and the goroutine resumes on M1. If no P is available (all Ps are busy), the goroutine goes to the global run queue and M1 goes to the idle M pool to be reused later.

**Key insight:** The goroutine can start on M1, block during the syscall, and resume on M2 when it becomes runnable again. This goroutine mobility between [[OS Thread|OS threads]] is fundamental to Go's scheduling design.

### Network I/O (Non-blocking)

Go uses non-blocking syscalls combined with the [[Network Poller]] to handle network operations like `conn.Read()`:

**1. Non-blocking socket** - Go automatically sets network sockets to non-blocking mode. From the programmer's perspective, the API looks synchronous.

**2. Immediate syscall** - The runtime tries a non-blocking `read()` syscall. If data is ready in the kernel's socket buffer, it returns immediately and the goroutine continues.

**3. EAGAIN handling** - If no data is available, the syscall returns immediately with EAGAIN (not blocking the M). The runtime parks the goroutine - removing it from run queues and saving its state.

**4. M stays productive** - The M never blocked. It immediately picks up another goroutine from the scheduler's queues and keeps executing.

**5. Network Poller monitors** - A dedicated netpoller thread uses [[Epoll Kqueue]] to monitor thousands of sockets simultaneously. When the network hardware receives data and triggers an interrupt, the OS wakes the netpoller thread with information about which sockets have data ready.

**6. Goroutine wakes** - The [[Network Poller]] finds the goroutine waiting on that socket and marks it runnable, adding it to a run queue.

**7. Goroutine resumes** - Some M (possibly different from the original) picks up the now-runnable goroutine and completes the `conn.Read()` call successfully.

**Result:** Network I/O achieves massive scalability because Ms never block - they remain free to execute other goroutines while the Network Poller efficiently monitors network events.

## Many Concurrent Blocking Syscalls

What happens when 1000 goroutines all perform blocking file I/O simultaneously?

**Thread explosion:**
- Each blocking file I/O blocks an M in the kernel
- Runtime creates approximately 1000 Ms (one per blocked syscall)
- Only [[GOMAXPROCS]] Ps exist (e.g., 8 on an 8-core machine)
- **Only approximately 8 Ms actively running** at any time (limited by P count)
- Other approximately 992 Ms blocked in kernel waiting for disk I/O

**Memory overhead:**
- Each M has approximately 1MB stack
- 1000 Ms × 1MB = approximately 1GB memory
- Blocked Ms consume no CPU (they're sleeping in kernel)
- But they do consume memory

**This is a problem!** Too many concurrent blocking syscalls can exhaust memory. The runtime reuses idle Ms when possible to mitigate this, but the fundamental issue remains: blocking file I/O doesn't scale like network I/O.

**Mitigation strategies:**
- Use a worker pool pattern to limit concurrent file operations
- Keep file I/O out of hot paths when possible
- Network I/O doesn't have this problem - the [[Network Poller]] handles millions of concurrent connections without creating Ms

## Why This Matters for Go

Understanding syscalls explains several key aspects of Go's runtime:

The [[G-M-P Model|G-M-P Model's]] P detachment mechanism exists specifically to handle blocking syscalls - when an M blocks, the P detaches and finds another M to keep goroutines running. Network I/O scales massively better than file I/O because the [[Network Poller]] avoids blocking Ms entirely. [[GOMAXPROCS]] limits parallelism (how many goroutines run simultaneously) but not thread count - blocking syscalls can create many Ms. Goroutine mobility between Ms is essential for the scheduler - a goroutine can block on M1 and resume on M2. [[Sysmon]] monitors for Ms blocked in syscalls too long and may steal their P to prevent work starvation.

## Key Takeaways

File I/O blocks Ms - when a goroutine does file I/O, its M blocks in the kernel, the P detaches and moves to another M, and the goroutine can resume on a different M when the syscall completes.

Network I/O doesn't block Ms - Go uses non-blocking syscalls with the [[Network Poller]], goroutines park when data isn't ready, Ms stay free to execute other goroutines, and the netpoller wakes goroutines when network events occur.

P count determines parallelism (how many goroutines run simultaneously), but M count grows with blocking syscalls. Many concurrent blocking operations create many Ms, consuming memory but not CPU.

Goroutine mobility is fundamental - goroutines migrate between Ms as needed to keep the scheduler flexible and efficient.
