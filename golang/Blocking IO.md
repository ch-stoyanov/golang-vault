**What it is:** When an operation cannot complete immediately and must wait for external resources (network data, disk I/O), causing the calling thread to pause execution.

## What Makes I/O Blocking

I/O operations wait for external events like network packets arriving or disk reads completing. Without special handling, the [[OS Thread]] performing the operation sits idle, burning roughly 1MB of memory per thread. The thread transitions from Running → Blocked state - it sleeps (no CPU usage) but still holds resources.

Traditional thread-per-connection servers face a scalability problem. With 10,000 concurrent connections, you'd need 10,000 threads consuming approximately 10GB of memory plus context switching overhead. This is why older servers like early Apache struggled with high concurrency.

## Two Types of Blocking I/O in Go

Go handles network and file I/O differently, with dramatically different scalability characteristics.

### Network I/O

Network operations include `http.Get()`, `conn.Read()`, `conn.Write()`, and `net.Dial()`. Go uses non-blocking [[Syscall|syscalls]] combined with the [[Network Poller]] to handle these efficiently.

From the [[Goroutine|goroutine's]] perspective, the operation appears to block (simple synchronous API). However, the underlying M ([[OS Thread]]) never actually blocks. When a network operation would block, the runtime parks the goroutine and the M moves on to execute other goroutines. The [[Network Poller]] uses [[Epoll Kqueue]] to monitor many [[socket|sockets]] simultaneously, waking the appropriate goroutine when data becomes available.

This approach scales to millions of concurrent connections because Ms remain active and goroutines are lightweight.

### File I/O

File operations like `os.Open()`, `file.Read()`, and `ioutil.ReadFile()` use blocking [[Syscall|syscalls]]. When a file operation blocks, both the goroutine and its M block together - this is unavoidable because regular files don't support non-blocking mode on most operating systems.

However, Go compensates by spawning or reusing another M to keep other [[Goroutine|goroutines]] running. While file I/O is less scalable than network I/O, the runtime ensures one blocked file operation doesn't stop the entire program.

## Blocking Mode Details

When a [[socket]] is in blocking mode and its receive buffer is empty, a `read()` syscall blocks. The [[OS Thread]] changes state from Running to Blocked, and the OS puts it to sleep (not consuming CPU). When the network hardware receives data and triggers an interrupt, the OS wakes the thread.

The thread sleeps instead of busy-waiting to avoid wasting 100% CPU constantly checking for data.

## Non-Blocking Mode

Setting a socket to non-blocking mode makes `read()` return immediately with an EAGAIN error when no data is available, preventing thread blocking. However, this creates a busy-waiting problem if you check constantly.

The solution is I/O multiplexing via [[Epoll Kqueue]], which efficiently monitors thousands of sockets and notifies your program when any become ready. This is what Go's [[Network Poller]] does internally.

## Why Go Scales

Network I/O (the common bottleneck in most services) never blocks Ms - the [[Network Poller]] handles thousands of connections efficiently with just a few threads in the [[G-M-P Model]]. File I/O does block Ms, but it's typically less common in hot paths, and the runtime compensates by managing the thread pool dynamically. The result is handling 100,000+ concurrent operations with minimal thread overhead.
