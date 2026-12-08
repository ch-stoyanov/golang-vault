# CPU Core

**What it is**: Physical worker that executes instructions

## Key Properties
- Physical cores: 8 in your system
- Each has own [[Cache|L1 and L2 caches]] 🔵
- Shares [[Cache|L3 cache]] 🔵 with other cores
- Can have [[Logical Cores]] 🔵 ([[Hyper-Threading]] 🔵) - extra efficiency, not extra workers

Multi-core systems need [[Cache Coherency]] 🔵 to keep caches synchronized.

## What It Does
- Executes instructions from [[OS Thread|OS threads]]
- [[OS Scheduler]] assigns threads to cores
- Loads [[Program Counter]] to track which instruction to run
- Works with [[CPU Registers]] for immediate data

## Critical Understanding
**Core = worker (cook), NOT container**
**[[OS Thread]] = work (recipe), NOT worker**

This distinction is fundamental to understanding concurrency.

## How Many Actually Run?
- 8 cores → maximum 8 things executing simultaneously
- ~500 [[OS Thread|threads]] exist → only 8 run at any moment
- [[OS Scheduler]] rotates threads → creates illusion of simultaneity
- [[Context Switch]] happens when core switches between threads
- [[User Thread|User threads]] (like [[Goroutine|goroutines]]) never directly touch core, go through [[OS Thread]]
- Core's fast [[Cache]] memory is affected by thread switching
