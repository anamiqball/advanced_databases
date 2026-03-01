# Advanced Database Systems (CS 6530)

Projects from CS 6530 — Advanced Database Systems at the University of Utah. Implemented in C++.

## Projects

### Project 2 — Buffer Manager with LRU Eviction
A buffer manager (swap space) built on top of a Bε-tree key-value store. Manages datasets larger than main memory by transparently moving objects between memory and disk.

Key contributions:
- Implemented disk-backed smart pointers (`swap_space::pointer`) that fetch objects from disk on demand and write updates back using a serialization layer
- Built an LRU eviction policy to bound the number of objects kept in memory to N, evicting the least recently used object when the cache is full
- Benchmarked read/write throughput under varying swap space sizes to characterize the memory/disk trade-off

### Project 3 — Write-Ahead Logging and Crash Recovery
Extended the Bε-tree KV store with write-ahead logging (WAL) and checkpointing to support crash consistency.

Key contributions:
- Logged all updates before applying them and tracked dirty state to support crash consistency
- Flushed modified pages to persistent storage before checkpoint finalization
- Recovered by replaying the log from the latest valid checkpoint after a crash
- Benchmarked recovery correctness and performance across different persistence and checkpoint granularities

## Structure

```
CS6530-P2/       # Buffer manager / swap space (Project 2)
project3/        # Write-ahead logging and crash recovery (Project 3)
```

## Language

C++17
