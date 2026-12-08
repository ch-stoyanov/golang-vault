# GOMAXPROCS

**What it is**: Sets the number of Ps (logical processors) created at startup - controls maximum parallelism

**Default**: `runtime.NumCPU()` (number of [[CPU Core|CPU cores]])

## How to Set

### Environment Variable

> [!example]- Setting via Environment Variable
> ```bash
> GOMAXPROCS=4 go run main.go  # Set before command
> ```

### In Code

> [!example]- Setting in Code
> ```go
> runtime.GOMAXPROCS(4)      // Set to 4 Ps
> old := runtime.GOMAXPROCS(8)  // Set to 8, returns old value
> current := runtime.GOMAXPROCS(0)  // Query without changing (pass 0)
> ```

**Best practice**: Set in `main()` or `init()` if needed at all

## When to Change From Default

### Decrease (Common Use Cases)
- **Limit CPU usage**: `GOMAXPROCS=2` on 8-core machine leaves cores for other processes
- **Debugging**: `GOMAXPROCS=1` makes [[Race Conditions]] easier to reproduce (forces sequential execution)
- **Shared systems**: Leave resources for other applications
- **Container environments**: See container gotcha below (IMPORTANT!)

### Increase (Never Useful)
- **Don't increase beyond cores**: Default = cores is optimal
- More Ps than cores = worse performance (context switching overhead)

## Container/VM Gotcha (CRITICAL!)

**The Problem:**

Go detects **host CPU count**, not **container limit**!

**Example:**
```
Container: 2 CPU limit
Host machine: 32 CPUs
Go detects: 32 CPUs → creates 32 Ps (BAD!)
```

**Why this is bad:**
- Excessive [[Context Switch|context switching]]
- Wasted memory
- Poor performance
- 32 [[G-M-P Model|Ps]] competing for 2 cores

**The Solution:**

Manually set GOMAXPROCS to match container limit:

> [!example]- Container GOMAXPROCS Configuration
> ```bash
> # Dockerfile or K8s manifest
> ENV GOMAXPROCS=2
> ```

Or use **automaxprocs library** (Uber):

> [!example]- Automaxprocs Library
> ```go
> import _ "go.uber.org/automaxprocs"  // Auto-detects container limits
> ```

**Critical for production**: Always set GOMAXPROCS in containerized apps (Docker, Kubernetes)

## Performance Characteristics

| GOMAXPROCS | Result |
|------------|--------|
| > cores | **Worse** - excessive [[Context Switch|context switching]] overhead |
| = cores | **Optimal** - default, just right |
| < cores | **Underutilized** - wasted CPU capacity |

**Sweet spot**: GOMAXPROCS = number of cores (default)

## Dynamic Changes (Not Recommended)

> [!example]- Dynamic GOMAXPROCS Change
> ```go
> runtime.GOMAXPROCS(4)  // Can call anytime during execution
> ```

**What happens:**
- Runtime adjusts P count dynamically
- Destroys/creates Ps as needed
- Causes disruption to [[Go Scheduler]]

**When to use:**
- Testing/benchmarking only
- NOT for production

**Why not recommended:**
- Disrupts running goroutines
- Rarely useful
- Just set once at startup

## Historical Context

### Pre-Go 1.5 (Before August 2015)

**Default was 1!** (Single-threaded by default)

> [!example]- Pre-Go 1.5 Manual Configuration
> ```go
> // Pre-Go 1.5 - developers had to write this:
> runtime.GOMAXPROCS(runtime.NumCPU())
> ```

**Why default was 1:**
- Scheduler was immature
- Safety over performance
- Exposed bugs in early scheduler
- Parallel GC didn't exist yet
- [[Race Conditions]] detector wasn't robust

### Go 1.5 (August 2015) - HUGE Milestone

**Changed default to `NumCPU()`** - automatic parallelism!

**Why the change:**
- Scheduler matured
- Parallel [[Garbage Collector]] implemented
- Better [[Race Conditions]] detector
- Safer to enable parallelism by default

**Legacy today:**
- Most developers never touch GOMAXPROCS now
- Default "just works" for most cases
- Still exists for containers, debugging, special cases

## What GOMAXPROCS Controls

**Sets P count** in [[G-M-P Model]]:
- P = execution context (queue + scheduling state)
- Controls maximum [[Goroutine|goroutines]] running simultaneously
- Does NOT directly control [[OS Thread|M count]] (threads created as needed)

**Typical setup (8-core machine):**
```
8 CPU cores
8 Ps (GOMAXPROCS default)
~10-20 Ms (created on demand)
10,000+ goroutines
```

## Understanding GOMAXPROCS Behavior

GOMAXPROCS defines the number of Ps created at startup, with the default set to the CPU count. This setting controls the maximum parallelism available to your Go program. You can set it either via the environment variable (`GOMAXPROCS=n go run main.go`) or through a function call in your code (`runtime.GOMAXPROCS(n)`). Note that it's not a command-line flag.

Best practice suggests setting GOMAXPROCS in the main function if needed at all. While you can change it mid-execution, doing so causes disruption to the [[Go Scheduler]] and is rarely useful in practice. Most applications should simply use the default value.

The container detection issue is critical for production deployments. Go detects the host machine's CPU count rather than container resource limits, which can lead to excessive P creation in containerized environments. For example, a container with a 2-CPU limit on a 32-core host will create 32 Ps, causing excessive [[Context Switch|context switching]] and poor performance. You must manually set GOMAXPROCS or use the automaxprocs library (from Uber) for production containers in Docker or Kubernetes.

Historical context explains why GOMAXPROCS exists. Before Go 1.5 (August 2015), the default was 1, meaning Go programs ran single-threaded by default. The change to NumCPU() in 2015, when the scheduler matured, represented a massive improvement for Go's parallelism capabilities.

More Ps doesn't mean better performance. Setting GOMAXPROCS higher than your core count leads to worse performance due to excessive [[Context Switch|context switching]] overhead. Setting it lower than your core count underutilizes your [[CPU Core|CPU]] resources. The sweet spot is GOMAXPROCS equal to your core count, which is why the default works well for most applications.

This setting affects the [[G-M-P Model]] by determining P count. [[Go Scheduler]] uses these Ps to schedule [[Goroutine|goroutines]] on [[OS Thread|OS threads]]. [[Work Stealing]] balances load across Ps, and [[Sysmon]] monitors the system regardless of GOMAXPROCS setting.

