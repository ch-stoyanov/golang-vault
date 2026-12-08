# RWMutex

**What it is:** Read-write lock from [[Sync Package]] allowing multiple concurrent readers OR one exclusive writer

## Core Behavior

RWMutex provides four methods for different access patterns:
- `RLock()` / `RUnlock()` - Shared read access (multiple [[Goroutine|goroutines]] simultaneously)
- `Lock()` / `Unlock()` - Exclusive write access (blocks all other access)

Multiple [[Goroutine|goroutines]] can hold `RLock()` at the same time, enabling concurrent reads. When a goroutine calls `Lock()` for write access, it waits for all current readers to finish, then acquires exclusive access that blocks all other readers and writers.

The critical insight: once a writer starts waiting, **new readers also block**. This prevents [[Writer Starvation]] where a continuous stream of readers would prevent the writer from ever acquiring the lock.

## When to Use vs Regular Mutex

RWMutex has overhead compared to regular [[Mutex]] because it must track the reader count, manage a writer waiting flag, and coordinate between readers and writers using [[Atomic Operations]] 🔵 and semaphores 🔵. Regular [[Mutex]] is just a simple on/off flag.

**Use RWMutex when:**
- Reads vastly outnumber writes (10:1+ ratio)
- Frequently-read but rarely-updated data (config, caches, sessions)
- Read operations take non-trivial time (enough to justify overhead)

**Don't use RWMutex when:**
- Balanced read/write ratios
- Very quick operations (overhead not worth it)
- Write frequency is significant

## Example: Configuration Manager

> [!example]- Config Manager with RWMutex
> ```go
> type ConfigManager struct {
>     mu      sync.RWMutex
>     timeout time.Duration
>     apiURL  string
> }
> 
> // Called 1000s/sec - many goroutines can execute simultaneously
> func (c *ConfigManager) GetTimeout() time.Duration {
>     c.mu.RLock()
>     defer c.mu.RUnlock()
>     return c.timeout
> }
> 
> func (c *ConfigManager) GetAPIURL() string {
>     c.mu.RLock()
>     defer c.mu.RUnlock()
>     return c.apiURL
> }
> 
> // Called 1/hour - exclusive access, blocks all readers
> func (c *ConfigManager) UpdateTimeout(d time.Duration) {
>     c.mu.Lock()
>     defer c.mu.Unlock()
>     c.timeout = d
> }
> ```

**Pattern:** High-frequency reads (1000s/second) with rare updates (1/hour). RWMutex allows all those read calls to proceed concurrently rather than blocking each other like [[Mutex]] would.

## Example: Session Cache

> [!example]- Session Cache with RWMutex
> ```go
> type SessionCache struct {
>     mu       sync.RWMutex
>     sessions map[string]*Session
> }
> 
> // Called ~100/sec - multiple validation requests simultaneously
> func (s *SessionCache) ValidateSession(id string) bool {
>     s.mu.RLock()
>     defer s.mu.RUnlock()
>     session, exists := s.sessions[id]
>     return exists && !session.Expired()
> }
> 
> // Called ~5/sec - exclusive write access
> func (s *SessionCache) AddSession(id string, session *Session) {
>     s.mu.Lock()
>     defer s.mu.Unlock()
>     s.sessions[id] = session
> }
> 
> // Called ~5/sec - exclusive write access
> func (s *SessionCache) RemoveSession(id string) {
>     s.mu.Lock()
>     defer s.mu.Unlock()
>     delete(s.sessions, id)
> }
> ```

**Pattern:** Read operations (ValidateSession) happen 10x more frequently than writes (Add/Remove). Readers can run concurrently, dramatically improving throughput.

## Internal Mechanism

`Lock()` operates in two phases:

**Phase 1: Signal Writer Waiting**
- Immediately sets "writer waiting" flag using [[Atomic Operations]] 🔵
- New `RLock()` calls now block (prevents [[Writer Starvation]])
- Current readers continue executing

**Phase 2: Wait for Readers**
- Blocks until all current readers call `RUnlock()`
- Uses semaphore 🔵 for efficient blocking
- Acquires exclusive lock when reader count reaches zero

`Unlock()` releases the write lock and wakes **all** waiting readers simultaneously. `RUnlock()` decrements the reader count atomically and may wake the waiting writer if this was the last reader.

The implementation uses [[Atomic Operations]] 🔵 for the reader counter (lock-free fast path) plus semaphores 🔵 for blocking when contention occurs. It's not based on WaitGroup - it's a specialized concurrent data structure optimized for this specific reader/writer pattern.

## Zero Value Ready

Like all [[Sync Package]] primitives, RWMutex follows the [[Zero Value Pattern]]:

> [!example]- Zero Value Usage
> ```go
> var mu sync.RWMutex  // Ready to use, no initialization needed
> mu.RLock()           // Works immediately
> ```

No `make()` or initialization required - just declare and use.
