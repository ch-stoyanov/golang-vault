# Channel Patterns

**What it is:** Common idioms and design patterns for using [[Channels]] in Go programs

## Core Patterns

### Completed
- [[Timeout Pattern]] - limit wait time for channel operations using timers
- [[Done Cancellation Pattern]] - signal multiple goroutines to stop gracefully
- [[Worker Pool Pattern]] - N workers processing from shared task queue

### To Explore 🔵
- [[Pipeline Pattern]] 🔵 - chain of processing stages (common in data processing, ETL pipelines)
- [[Fan-out Fan-in Pattern]] 🔵 - distribute work to many workers, collect results back (testing channel coordination, backend interviews)
- [[Rate Limiting Pattern]] 🔵 - throttle operations to N per time period (practical for APIs, backend roles)
- [[Semaphore Pattern]] 🔵 - limit concurrent access to resources (overlaps with sync.Semaphore, more niche)

