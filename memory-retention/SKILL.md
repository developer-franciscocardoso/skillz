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

## Distinguish slow leaks from cache warmup

Bound the input working set and fill legitimate caches before sampling.
Estimate retained bytes per completed cycle across equal post-warmup windows.
Use the remaining memory headroom and required uptime to derive a tolerable
growth rate. Extend or repeat the run if measurement noise hides growth at
that rate. Confirm suspected growth with an owner or allocation trace. Report
the smallest slope the run could distinguish when the evidence is ambiguous.

## Scope and release evidence

Use this when memory grows with time or completed operations. For a stable
but high peak, first establish whether live data explains the peak.

Treat dumps as sensitive: prefer aggregate counters and sanitized ownership
traces. Repeat the finalist from a fresh process with a held-out input mix.
Record runtime and allocator settings, sample interval, warmup criterion,
load command, and slope range. When evidence supports a bounded cache, keep
its retention policy and report the observed plateau and tested working set.
