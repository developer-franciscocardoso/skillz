---
name: worker-throughput
description: >-
  Tune background worker batching, concurrency, and backpressure against
  completed jobs, queue delay, downstream capacity, and recovery time.
---

# Tune background workers

Replay a representative arrival pattern against disposable dependencies.
Measure unique successful completions, oldest pending job age, retry volume,
and downstream saturation. Include mixed job sizes and hot tenants. Measure
time to drain a burst after arrivals return to normal.

Sweep concurrency first with a fixed batch size, then vary batch size near the
best concurrency level. Hold resource limits constant. Find where additional
workers increase waiting or retries faster than useful throughput. Check tail
completion time and starvation of low-volume tenants at each finalist.

Interrupt a worker between committing a side effect and acknowledging a job.
Verify recovery follows the queue's delivery contract, preserves ordering
where required, and avoids duplicate effects. Count successful retries once.
Select the fastest sustainable setting within delay and resource budgets.
Record the first saturated dependency and the tested operating range.

## Check interacting settings

Use the staged sweep to narrow the range. Cross lower and higher concurrency
with smaller and larger batches around the finalists. Include combinations
outside the initial neighborhood if the best batch changes with concurrency.
Confirm the winner on a fresh burst followed by sustained arrivals. Reject a
setting if pending job age keeps growing during the sustained phase.
