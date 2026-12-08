# OS Scheduler

**What it is**: OS component that assigns [[OS Thread|threads]] to [[CPU Core|cores]]

## How It Works
1. Maintains list of all [[OS Thread|OS threads]] (from all [[Process|processes]])
2. Tracks thread states: Running, Ready, Blocked
3. Every ~10ms: [[Timer Interrupt]] fires
4. OS scheduler runs, picks next thread
5. [[Context Switch]] happens

## Time Slicing
- Each thread gets ~10ms "time slice"
- When expired → switch to different thread
- Creates illusion of simultaneity
- Reality: Only 8 things truly running (8 cores)

## Thread States
- **Running**: On a [[CPU Core]] right now
- **Ready**: Waiting for core assignment
- **Blocked**: Waiting for IO (disk, network, user input) - see [[Blocking IO]]
  - When IO completes → moves to Ready

## What Triggers It
- [[Timer Interrupt]] 🔵 (~10ms intervals)
- Thread blocks on IO
- Thread terminates
- New high-priority thread created

## Key Properties
- Works independently of programmers
- You can't control it directly
- All [[Process|processes]] compete equally
- ~500 threads → 8 cores = lots of switching

## Compared To
- [[Go Scheduler]] - manages [[Goroutine|goroutines]], not OS threads
- [[User Thread]] schedulers - program-level, OS doesn't see them

## Cost
Each [[Context Switch]]:
- Save/restore [[CPU Registers]]: ~1-2μs
- [[Cache]] pollution: ~10-100μs (real cost)

With 500 threads: ~1-10% CPU time lost to switching overhead.

The OS scheduler operates independently from [[Go Scheduler]], which manages [[Goroutine|goroutines]] on [[OS Thread|threads]]. While OS scheduler uses [[Timer Interrupt]] 🔵 for preemption, Go uses [[Yield Points]] for cooperative switching. [[User Thread]] schedulers like Go's operate at a different level. See [[Scheduling Algorithms]] 🔵 for how OS picks next thread. [[CPU Core|Cores]] receive thread assignments from OS scheduler, and [[Blocking IO]] causes threads to enter Blocked state.
