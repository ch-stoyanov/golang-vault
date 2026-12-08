# Socket

**What it is**: OS abstraction for network communication - a file descriptor that represents a network connection endpoint

## The Telephone Analogy

Think of a socket like a telephone:
- **IP address** = building address
- **Port** = extension number
- **Socket** = full endpoint (IP:port)
- **Connection** = active phone call between two endpoints

## Port vs Socket

**Port**: Just a number (0-65535). One port can handle many connections.

**Socket**: Full network endpoint = IP address + port. One port → many sockets.

Example: Web server on port 80 can have 10,000 connection sockets simultaneously - all using the same port 80, but each socket represents a unique connection to a specific client IP:port.

## Socket Types

**Listening socket** (server only):
- Accepts new connections
- Cannot read/write data directly
- Created by `listen()` [[Syscall]]

**Connection socket** (both sides):
- Actual data transfer happens here
- Created by `accept()` on server, `connect()` on client
- Both sides have one for each connection

## Unix Philosophy: Everything is a File

In Unix systems, sockets are file descriptors. This means you use the same [[Syscall|syscalls]] for network I/O as for file I/O:
- `read()` - read from socket receive buffer
- `write()` - write to socket send buffer
- `close()` - close the connection

## Socket Buffers

Every socket has two kernel buffers:

**Send buffer**: Holds your data waiting to be transmitted over the network.

**Receive buffer**: Holds data received from the network waiting for you to read.

When you read from a socket, you're reading from YOUR receive buffer (not directly from the network). When you write to a socket, you're writing to YOUR send buffer (kernel handles actual network transmission).

## Communication Flow

```
Your code → write() → Your send buffer → Network → Their receive buffer → Their read()
```

Both sides have their own socket with their own send/receive buffers.

## Reading Behavior

When you call `read()` on a socket:

**Data available in receive buffer**: Returns immediately with data.

**No data available**: Behavior depends on blocking mode:
- **Blocking mode** (default): [[OS Thread]] goes into blocked state, sleeps until data arrives
- **Non-blocking mode**: Returns immediately with EAGAIN error ("try again later")

This blocking behavior is the scalability problem that [[Epoll Kqueue]] and [[Network Poller]] solve. With blocking sockets, one [[OS Thread]] per connection wastes memory and creates expensive [[Context Switch|context switches]]. With non-blocking sockets and [[Epoll Kqueue]], one thread can monitor thousands of sockets efficiently.

## Relationship to Go

Go's [[Network Poller]] uses non-blocking sockets with [[Epoll Kqueue]] underneath. When a [[Goroutine]] does network I/O, the goroutine blocks (yielding its [[OS Thread]]), but the OS thread doesn't block - it remains available for other goroutines. The [[Network Poller]] wakes the goroutine when the socket is ready.

This allows Go to handle thousands of concurrent network connections with just a handful of [[OS Thread|OS threads]], avoiding the thread-per-connection model that plagues traditional blocking I/O. See [[Blocking IO]] for why blocking operations are expensive at scale.
