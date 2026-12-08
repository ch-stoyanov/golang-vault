**What it is:** OS system calls (epoll on Linux, kqueue on BSD/macOS) for I/O multiplexing—efficiently monitoring thousands of file descriptors with a single thread.

## The Problem They Solve

Thread-per-connection doesn't scale. With 10,000 concurrent connections, you'd need 10,000 [[OS Thread|OS threads]], consuming ~10GB of memory just for stacks, plus massive context-switching overhead. Non-blocking mode alone doesn't help—you'd need to constantly poll each [[socket]] in a loop, burning CPU cycles checking sockets that aren't ready (busy-waiting).

What's needed: a way to wait on many sockets efficiently without blocking threads or wasting CPU. That's where epoll/kqueue come in.

## How I/O Multiplexing Works

You register the sockets you want to monitor with the kernel. Then one [[Syscall]] 🔵 waits for ANY of them to become ready. The thread blocks during this wait (no CPU waste), and the kernel wakes it only when at least one socket has data. The syscall returns a list of ready sockets—you read only from those, guaranteed no blocking or EAGAIN errors.

> [!example]- Simple flow
> ```
> 1. Create poller (epoll_create or kqueue)
> 2. Register sockets to monitor (epoll_ctl/EPOLL_CTL_ADD or kevent)
> 3. Call epoll_wait or kevent - thread blocks here
> 4. Kernel wakes thread when any socket becomes ready
> 5. Read from ready sockets only
> 6. Loop back to step 3
> ```

This is how high-concurrency servers like nginx, Redis, and Node.js handle thousands of connections on just a few threads. Go's [[Network Poller]] uses the same mechanism to implement non-blocking network I/O for [[Goroutine|goroutines]].

## Working with Non-Blocking Mode

I/O multiplexing and non-blocking mode are separate pieces that solve the problem together. Setting a socket to non-blocking mode prevents any individual `read()` call from blocking—it returns EAGAIN if no data is available. But that alone would require busy-waiting to check each socket constantly.

Combining them: epoll/kqueue tells you which sockets are ready, then non-blocking mode ensures the `read()` returns immediately (either with data or EAGAIN). In practice, you only call `read()` on sockets that epoll/kqueue reports as ready, so you always get data without blocking.

## Interleaving Tasks

The wait call (`epoll_wait` or `kevent`) is a normal function—your thread executes it directly, not in the background. You control how it fits with other work using timeouts:

- **No timeout**: Thread blocks until a socket is ready. Efficient when you have no other work to do.
- **timeout=0**: Returns immediately with currently-ready sockets. Lets you quickly check for I/O between other tasks on the same thread.

This flexibility lets you mix I/O monitoring with computation on a single thread. The [[Go Scheduler]] and [[Network Poller]] in Go's runtime use this pattern to interleave [[Goroutine|goroutines]] with network I/O checks.

## Platform Differences

epoll is Linux-specific (introduced in kernel 2.6, 2002). kqueue is the BSD/macOS equivalent (introduced in FreeBSD 4.1, 2000). They serve the same purpose with similar concepts but different APIs. Most applications abstract over them—Go's [[Network Poller]] provides a unified interface, as do libraries like libuv (used by Node.js).

Both solve the [[Blocking IO]] scalability problem that made thread-per-connection architectures impractical for high-concurrency servers.
