# Work Stealing

**What it is**: Load balancing mechanism where idle threads take goroutines from busy threads' queues

## When It Happens

Thread's local queue is empty:
1. Check global queue (every ~61 iterations, see [[Scheduler Optimizations]] 🔵)
2. If empty → **steal from random thread**

## How Much Is Stolen

**50% of victim's queue** (~128 goroutines if queue is full at 256)

**Why 50%?** Optimized balance: keeps both victim and thief busy, minimizes repeated stealing attempts. Hardcoded in Go runtime, not configurable.

**Note:** 256 capacity is current Go runtime implementation (verified in Go 1.20+). See [[Queue Implementation Details]] 🔵 for version history.

## Which Victim

**Random** other thread's queue

**Why random (not busiest):**
- Finding busiest = check all queues (expensive)
- Everyone targeting busiest = [[Locks|lock]] 🔵 contention on one victim
- Random naturally distributes stealing across victims
- System balances over time statistically

## Context: Natural Distribution First

**Primary mechanism:** Goroutines creating more goroutines populate their creator's queue

**Stealing is secondary:** Only kicks in when:
- Queue imbalance occurs (one hot, others cold)
- Threads sitting idle while others overloaded

See [[Queue Population]] for how queues naturally fill.

## Queue States

**Before stealing:**
> [!example]- Code Example
> ```text
> Queue 1: [G1, G2, G3, G4, G5, G6, G7, G8] ← HOT (256 goroutines)
> Queue 2: [] ← COLD (empty)
> ```

**After Thread 2 steals:**
> [!example]- Code Example
> ```text
> Queue 1: [G1, G2, G3, G4] ← Half remains
> Queue 2: [G5, G6, G7, G8] ← Half stolen
> ```

## Understanding Work Stealing Mechanics

Thread B's queue can populate either through stealing from Thread A via the [[Go Scheduler]], or by running [[Goroutine|goroutines]] that create more goroutines. This distinction clarifies the difference between natural distribution and the stealing mechanism.

Random victim selection prevents contention. Choosing a random thread rather than always stealing from the same thread provides better overall load balance across [[OS Thread|OS threads]] and naturally distributes [[Locks|lock]] contention 🔵.

Multiple threads cannot steal simultaneously from the same victim. [[Atomic Operations]] and [[Locks]] prevent this. Each queue has protection allowing only one thief at a time. The first thief wins, while others wait and then find less work available.

Work stealing is part of [[Go Scheduler]] load balancing. [[Queue Population]] shows how queues naturally fill. [[GOMAXPROCS]] 🔵 configures P count. [[Go Program Execution Flow]] shows stealing in execution context. The mechanism uses [[Atomic Operations]] for local queues to avoid lock contention while distributing [[Goroutine]] metadata.

