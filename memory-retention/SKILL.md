---
name: memory-retention
description: >-
  Diagnose growing service memory and verify bounded retention under load.
---

# Separate retention from transient demand

Replay a fixed unit of work repeatedly in one process. Track live heap after
quiescence, resident memory, allocation rate, open handles, and in-flight work.
Compare snapshots at equivalent points after warmup. If live heap plateaus
while resident memory grows, inspect native buffers and allocator behavior
before changing object lifetimes.

Trace growing objects to their owners. Exercise cancellation, exceptions, and
slow consumers as well as successful completion. Compare cleanup, eviction,
or backpressure according to ownership. Verify memory stabilizes over repeated
cycles and that retained state still meets freshness and isolation rules.
Report peak memory, steady-state growth per cycle, and throughput together.
