# Network Poller

**What it is:** A Go runtime component that uses OS I/O multiplexing mechanisms (epoll on Linux, kqueue on BSD/macOS) to manage non-blocking network I/O, allowing millions of [[Goroutine|goroutines]] to wait on network operations without blocking [[OS Thread|OS threads]]

## Architecture

The network poller consists of three integrated parts:

**1. Netpoller thread** - A dedicated [[OS Thread]] (outside the [[G-M-P Model]]) that continuously calls `epoll_wait()`/`kevent()` to monitor file descriptors. Similar to [[Sysmon]], this thread operates independently of the standard scheduler infrastructure.

**2. Data structures** - The runtime tracks which [[goroutines]] are waiting on which file descriptors. When a goroutine parks on network I/O, the runtime maps socket fd → parked goroutine, storing this information in internal structures.

**3. Runtime integration code** (runtime/netpoll.go) - Handles parking goroutines when they would block, registering sockets with the OS poller, and waking goroutines when network events occur.

## How Network Read Works

When a goroutine performs `conn.Read()`, the following sequence occurs:

**1. Socket configuration** - Go automatically sets the socket to non-blocking mode when it's created. The application code remains simple and synchronous-looking.

**2. Non-blocking read attempt** - The runtime immediately tries a non-blocking `read()` [[Syscall]]. If data is ready in the kernel buffer, it returns immediately and the goroutine continues.

**3. Parking on EAGAIN** - If the read returns EAGAIN (no data available), the runtime calls `gopark()` to park the goroutine. This removes it from the M's run queue, saves its state, and adds it to the parked goroutines structure. The runtime also registers the socket file descriptor with the netpoller's epoll/kqueue instance.

**4. M stays productive** - The [[OS Thread]] (M) that was running the now-parked goroutine immediately picks up a different runnable goroutine from the [[Go Scheduler|scheduler]]'s queues. The M never blocks waiting for network I/O.

**5. Network event arrives** - When a network packet arrives, the OS kernel processes the hardware interrupt and the netpoller thread wakes from its `epoll_wait()`/`kevent()` call with information about which file descriptors have events.

**6. Goroutine waking** - The netpoller finds which goroutine was waiting on that socket, marks it as runnable, and adds it to the global run queue (or a P's local queue).

**7. Resumption** - Some M picks up the woken goroutine from the run queues and resumes execution. The `conn.Read()` call completes successfully now that data is available.

## Goroutine Mobility

A goroutine that parks on network I/O does not remain pinned to the same [[OS Thread]]. The goroutine might start execution on M1, park when it reaches the blocking network call, then wake up and resume on M2 (a different OS thread). This mobility is fundamental to Go's scheduler design - [[goroutines]] migrate between Ms as needed to keep all threads productive.

## Parking vs Blocking

The term "parking" describes the runtime's specific mechanism for waiting. When a goroutine reaches runtime code that needs to wait (network I/O, channel operations, etc.), it calls `gopark()`, which removes the goroutine from the run queues and saves its state. The goroutine voluntarily parks itself - it's not the [[scheduler]] scanning for goroutines to park. Parked goroutines sit in special waiting structures, not in any run queue, until something explicitly wakes them.

## Why This Scales

Consider 10,000 concurrent TCP connections:

**With network poller:**
- 10,000 [[goroutines]] (approximately 20MB for stacks)
- Most parked waiting on network I/O
- 8 Ms on 8-core machine (approximately 8MB)
- 1 netpoller thread watching all sockets via epoll/kqueue
- Ms stay busy running goroutines with actual work
- **Total: approximately 28MB**

**Without network poller (thread-per-connection):**
- 10,000 [[OS Thread|OS threads]] (approximately 10GB for stacks)
- Most blocked in kernel waiting on I/O
- Massive [[Context Switch]] overhead
- **Total: approximately 10GB**

The network poller enables massive scalability by decoupling goroutine count from thread count.

## Integration with Scheduler

The netpoller thread doesn't run application code - it only monitors file descriptors and wakes goroutines. When it detects network events, it adds woken goroutines to the global run queue. The [[Go Scheduler|scheduler]]'s [[Work Stealing]] mechanisms help distribute these newly-runnable goroutines across all Ps, ensuring even load distribution.

[[Sysmon]] also periodically polls the netpoller as a backup mechanism. This redundancy ensures that if the netpoller thread is somehow delayed, goroutines waiting on network I/O won't be lost. Every 10ms, sysmon checks the netpoller for ready file descriptors and wakes any waiting goroutines.

## Contrast with File I/O

The network poller only works for network operations (TCP, UDP, Unix domain [[socket|sockets]]). Regular file I/O cannot use this mechanism because most filesystems don't support non-blocking reads via epoll/kqueue - this is an OS limitation, not a Go limitation.

When a goroutine performs file I/O that blocks, the [[OS Thread]] (M) actually blocks in the kernel. The runtime detects this and spawns a new M to keep running other goroutines. See [[Blocking IO]] for details on how the runtime handles blocking operations.

## Programmer Perspective

From application code, network I/O appears simple and blocking:

> [!example]- Network Read
> ```go
> conn, _ := net.Dial("tcp", "example.com:80")
> data := make([]byte, 1024)
> n, _ := conn.Read(data)  // Appears to block
> fmt.Printf("Read %d bytes\n", n)
> ```

But underneath this simple API: the goroutine parks when no data is ready, the M stays free to run other goroutines, the netpoller watches the socket, and the goroutine wakes when data arrives - all invisible to the programmer. This abstraction is what makes Go's concurrency model both powerful and easy to use.
