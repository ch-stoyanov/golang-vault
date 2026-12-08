# Go Program Execution Flow

**What it is**: Step-by-step breakdown of what happens when you execute a Go program

## Phase 1: Process & Thread Creation

| Step | What Happens | Details |
|------|--------------|---------|
| 1 | Process created | OS registers new [[Process]] |
| 2 | RAM allocated | Code loaded, heap reserved, stack reserved |
| 3 | Main thread created | OS creates main [[OS Thread]] |
| 4 | Entry point set | [[Program Counter]] → Go runtime start |
| 5 | Thread scheduled | [[OS Scheduler]] assigns to [[CPU Core]] |
| 6-7 | Runtime starts | CPU executes runtime instructions |

## Phase 2: Go Runtime Initialization

| Step | What Happens | Details |
|------|--------------|---------|
| 8 | Initialize main thread | 1 M (m0) - the main [[OS Thread]] that started the program |
| 9 | Create Ps | N Ps (N = GOMAXPROCS, typically = cores) - just data structures, not threads |
| 10 | Create sysmon | 1 dedicated [[OS Thread]] for [[Sysmon]] (runs outside G-M-P) |
| 11 | Create CGO extra (conditional) | IF using [[CGo]] OR on Windows: 1 extra M for callbacks (see issue #6751) |
| 12 | Create main goroutine | [[Goroutine]] with 2KB stack, metadata (ID=1) |
| 13 | Create queues | 1 global + N local queues (in Ps) in heap |
| 14 | Queue main goroutine | Metadata added to P's queue (PC=main start, stack pointer, state=runnable) |

**Initial thread count:** 2 threads (m0 + sysmon), or 3 if using CGo/Windows (adds extra M for callbacks)

**Note:** More Ms created lazily as needed (when M blocks, global queue has work, etc.). See [[G-M-P Model]] for M creation details.

## Phase 3: Goroutine Execution

| Step | What Happens | Details |
|------|--------------|---------|
| 15 | Execute main | Main thread (m0) picks main goroutine from queue, starts executing<br>**Note:** At this point, 2-3 threads exist: m0 + sysmon (+ CGo extra on Windows/CGo builds) |
| 15 | Create new goroutine | `go taskA()` → allocates stack, metadata (ID=2), adds to current P's queue<br>Main continues (no immediate switch)<br>**Note:** Still only 2 Ms unless blocking occurs |
| 16 | Queue distribution | As goroutines create more → added to creator's P queue<br>Empty queue: check global (every ~61 iter) → steal 50% from random P<br>Overflow (256+) → half to global<br>**M creation:** When M blocks on syscall or global has work → create new M<br>See [[Work Stealing]] and [[G-M-P Model]] |
| 17 | Goroutine completes | Final return → yield point → scheduler marks `_Gdead` → deallocate stack/metadata → pick next |

## Key Insights

**Queue mechanics:**
- Local: 256 capacity, owned by P (see [[G-M-P Model]])
- Global: unlimited, checked periodically
- Stealing: random victim, takes 50%

**Thread creation:**
- OS creates 1 initially
- Go runtime creates ~N more (N ≈ cores)
- All point to scheduler loop code

**Your Questions:**
- **"Does OS load thread instructions or binary?"** → Binary loaded to [[RAM]], thread points via [[Program Counter]]
- **"Why not check global directly?"** → [[Locks]] are slow; every ~61 iterations balances performance/fairness

Step-by-step execution involves [[Process]] creation, [[OS Thread|OS threads]], [[Goroutine|goroutines]], [[Go Scheduler]], [[Go Runtime]], [[Queue Population]], [[Work Stealing]], and [[Yield Points]] working together.
