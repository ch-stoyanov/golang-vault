# Cache

**What it is**: Small, fast memory on [[CPU Core]] for recently accessed data

**Hierarchy**:
- **L1 Cache**: ~32KB, fastest, per-core
- **L2 Cache**: ~256KB, fast, per-core
- **L3 Cache**: ~8MB, slower, shared across all cores

## Key Property
**Cache belongs to core, NOT to [[OS Thread|threads]]**

Threads don't "own" cache. Cache just holds whatever was recently accessed.

## How It Works
1. [[OS Thread]] needs data from [[Stack]] (in [[RAM]])
2. [[CPU Core|CPU]] checks cache → miss (not there)
3. CPU fetches from RAM → copies to cache
4. Thread uses it (fast, from cache)
5. Next access → already in cache (fast)

Cache is automatic - CPU manages it, not programmer.

## Why [[Context Switch]] is Expensive

See [[Cache Pollution and Context Switching]] 🔵 - to explore how cache behavior affects context switch performance.

Multi-core systems need [[Cache Coherency]] 🔵 to keep caches synchronized.

## Your Realization
**Initial thought**: "Does thread have cache?"
→ No! Core has cache. Thread benefits when its data is there.

**To explore**: [[Cache Pollution and Context Switching]] 🔵 - how cache behavior makes context switching expensive.
