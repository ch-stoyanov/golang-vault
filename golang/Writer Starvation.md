# Writer Starvation

**What it is:** Concurrency problem where an endless stream of readers prevents a writer from ever acquiring a lock

## The Problem

In a naive read-write lock implementation, readers get priority. If new readers continuously arrive and acquire read locks before the existing readers finish, a waiting writer never gets its turn. The writer "starves" - blocked forever despite being ready to execute.

This is a general concurrency problem that occurs in any system with shared resources and unfair scheduling that favors one type of access over another. It's not specific to Go, but rather a classic challenge in concurrent systems design.

## Concrete Example

```
Time  State
----  -----
0     Reader1 acquires RLock
1     Writer calls Lock(), waits for Reader1
2     Reader2 acquires RLock (writer still waiting)
3     Reader1 releases, but Reader2 still holding
4     Reader3 acquires RLock (writer still waiting)
5     Reader2 releases, but Reader3 still holding
6     Reader4 acquires RLock (writer still waiting)
...   Pattern continues forever - writer never runs
```

New readers keep arriving faster than existing readers finish. The writer perpetually waits, never getting the exclusive access it needs.

## How RWMutex Prevents It

Go's [[rwmutex]] solves writer starvation by blocking new readers when a writer is waiting. When `Lock()` is called:

1. **Phase 1:** Immediately sets "writer waiting" flag
2. **Effect:** New `RLock()` calls now block (queued behind the writer)
3. **Phase 2:** Wait for existing readers to finish their `RUnlock()` calls
4. **Result:** Writer acquires lock, no new readers jumped ahead

This ensures writers don't starve even under heavy read traffic. The writer waiting flag effectively gives writers priority over new readers, while still allowing current readers to finish their work (no forced preemption).

The fairness mechanism is built into [[rwmutex]] itself through [[Atomic Operations]] 🔵 and semaphore 🔵 coordination, not a [[Go Scheduler]] decision. The scheduler determines which [[Goroutine]] runs on which thread, but [[rwmutex]] determines which goroutine gets the lock.
