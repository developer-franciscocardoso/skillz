---
name: query-plan-tuning
description: >-
  Optimize slow SQL queries and indexes using actual cardinality and plans.
---

# Choose the query shape

Capture bindings for a common key, a hot key, and an empty result. Record
rows returned, latency, and reads for each. Check the first plan node where
estimated and actual row counts diverge. Distinguish stale statistics from
missing access paths before proposing an index.

Compare the original with a query rewrite and a targeted index when viable.
Run executing plans on disposable data for statements with side effects.
Compare result multiplicities, NULL handling, pagination, and required order.
Include write cost and index bytes. Select by the real parameter mix and flag
any tenant or input size for which the winning plan regresses.

## Check contention under mixed traffic

Replay representative readers and writers against disposable data with the
same isolation level and pool limit as the baseline. Include overlapping hot
keys. Compare tail latency, lock wait time, timeouts, deadlocks, and completed
writes. Separate execution time from time waiting for a connection or lock.
Reject an isolated query win that breaches the workload's write budget.
