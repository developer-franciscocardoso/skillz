---
name: backend-performance
description: >-
  Engineer and optimize backend code for measurable latency, throughput,
  memory, security, and minimal code and deployment size. Use for efficient,
  secure backend implementation, bottleneck investigation, footprint reduction,
  and optimization reviews, including competing rewrites in isolated branches.
  Ordinary edits do not require a full audit.
---

# Backend Performance, Security, and Minimal Size

Pursue exceptional measured efficiency, not conventional implementations by
default. Treat unnecessary work as a design defect. Maximize useful work per
unit of time and resources within the user's correctness, cost, compatibility,
and maintenance constraints. Do not promise universal or unmeasured speedups.

Treat security and correctness as constraints, then actively search for the
strongest performing implementation with the smallest practical footprint.
Meeting an ordinary performance target is a milestone, not the default finish.
When latency, memory, size, and maintenance conflict, report the tradeoff and
follow the user's priorities. Never claim all dimensions can be minimized at
once or that a theoretical minimum has been proved.

## Choose the experiment depth

For a small change, name one bottleneck, one observable contract, and one
representative end-to-end measurement. Read the technique section matching
that bottleneck. Use competing implementations when a design choice could
materially change the outcome. Keep the baseline eligible to win throughout.

## Establish the performance contract

- Inspect the actual request path, data model, dependencies, and conventions.
  Follow repository instructions and preserve public behavior.
- Identify the workload: data sizes, distribution, request mix, concurrency,
  tenant skew, bursts, and expected growth. Distinguish facts from assumptions.
- Use existing targets for latency percentiles, successful throughput, memory,
  error rate, and cost. If none exist, state provisional goals and proceed with
  a useful baseline; ask only when the missing target changes a major decision.
- Identify invariants: authorization, isolation, ordering, consistency,
  precision, durability, idempotency, and observable response semantics.
- For new code, choose efficient algorithms and bounded resource use from the
  start. Measure a minimal complete path before adding speculative machinery.

## Find the limiting work

Trace an actual operation through queries, network calls, serialization,
computation, queues, and storage. Measure where time and resources accumulate.
Use the project's profiler, tracing, query plans, and benchmark tools first.
Keep secrets and personal data out of profiles and benchmark fixtures.

Rank candidates by measured contribution, workload frequency, expected gain,
and implementation risk. Use the fraction of total runtime affected to bound
the possible end-to-end gain. Repeated small costs can dominate a hot path.
Distinguish CPU work, allocation pressure, I/O waits, and queueing delays.

Prefer eliminating work before accelerating it:

1. Remove redundant operations and improve algorithmic complexity.
2. Reduce rows scanned, data transferred, round trips, and repeated queries.
3. Bound memory, concurrency, queues, and expensive input dimensions.
4. Optimize representations and allocations on demonstrated hot paths.
5. Add caching, parallelism, or specialized code when evidence justifies it.

This is a prioritization guide, not a mandatory sequence. Follow the measured
bottleneck. Do not privilege the existing design merely because it exists.
Compare a focused fix with a rewrite when evidence suggests the current design
limits achievable gains. Let measured results justify the scope of replacement.

## Apply the relevant techniques

### Database and storage

- Inspect query counts and execution plans with realistic cardinality and
  selectivity. Treat plan commands that execute writes as mutations.
- Address N+1 access, unnecessary columns, unbounded results, and repeated
  scans. Compare joins, batching, and eager loading against actual row counts.
- Design indexes for filters, joins, and ordering. Account for write cost,
  storage, locks, and deployment impact; more indexes are not always better.
- Use stable pagination and deterministic ordering. Consider keyset pagination
  for deep traversal when the public contract permits it.
- Keep transactions focused without weakening atomicity. Measure contention
  and pool waits before raising connection limits.

### CPU, memory, and data movement

- Choose algorithms and structures for realistic and worst-case input sizes.
  Avoid repeated parsing, sorting, copying, and serialization in hot loops.
- Stream or chunk large data when semantics permit. Bound batch sizes and
  buffering; include downstream backpressure and partial-failure handling.
- Consider allocation rates, retained memory, and garbage collection as well
  as peak memory. Do not introduce pooling or low-level tricks without evidence.

### I/O, concurrency, and background work

- Batch independent remote operations when supported. Reuse connections and
  propagate deadlines and cancellation through the request path.
- Bound concurrency by downstream capacity. Async does not make CPU work free.
  Include queue depth, pool saturation, and overload behavior in evaluation.
- Use bounded retries only for appropriate failures and safe operations, with
  backoff and jitter. Avoid retry amplification and duplicate side effects.
- Move work to jobs only when delayed completion is acceptable. Include job
  completion time, delivery semantics, failures, and total resource cost.

### Caching

- Establish reuse and a tolerable staleness policy before adding a cache.
- Define keys, authorization and tenant scope, invalidation, expiration, size
  bounds, and behavior on cache failure. Prevent stampedes where relevant.
- Measure hits, misses, cold starts, and invalidation costs. Never hide an
  inefficient unbounded path behind a warm-cache-only benchmark.

## Engineer security into the changed path

Identify trust boundaries, sensitive data, and plausible abuse of the affected
feature. Apply controls relevant to that path; do not expand a small task into
an unrelated system audit.

- Enforce authentication and server-side authorization for each operation and
  object, including tenant ownership. Deny by default and use least privilege.
- Validate input types, ranges, lengths, and allowed fields at boundaries.
  Parameterize queries; avoid constructing commands from external input.
  Constrain file paths, uploads, and outbound destinations where applicable.
- Bound payloads, decompressed size, parsing work, pagination, and execution
  time. Apply appropriate abuse controls before expensive work. Include
  adversarial inputs when assessing resource exhaustion.
- Reuse maintained framework security and cryptographic primitives. Never
  replace authentication, cryptography, or parsers with smaller homemade code.
  Preserve transport verification and relevant session and CSRF protections.
- Keep secrets outside code and artifacts. Redact sensitive logs and return
  safe errors while retaining useful internal diagnostics.
- Inspect relevant dependency advisories using available current sources and
  project tooling. Minimize dependencies without sacrificing maintained fixes.
  Distinguish confirmed vulnerabilities from unavailable or incomplete scans.
- Test affected denial paths, cross-tenant access, malformed inputs, and
  failure behavior. Report actual coverage; never claim invulnerability.

## Minimize code and shipped bytes

Aim for the smallest complete, readable solution. Default to reducing source
complexity, dependency footprint, and deployment bytes; distinguish these from
wire size and runtime memory. Identify which size actually matters before
making a change that trades one dimension against another.

- Remove proven dead code, redundant layers, duplicated work, and unused
  dependencies within scope. Check dynamic loading, reflection, plugins, and
  external entry points before declaring something unused.
- Reuse existing capabilities before adding packages. Compare transitive
  dependency cost and maintenance burden, not just direct package size.
- Keep abstractions only when they simplify the actual implementation. Do not
  compress source into one-liners, obscure names, or code-golfed expressions.
  Preserve useful types, tests, error handling, and explanatory comments.
- Use supported release builds, dead-code elimination, tree shaking, or symbol
  stripping when applicable. Retain needed diagnostic symbols separately and
  verify runtime discovery and startup behavior after trimming.
- Exclude development tools, caches, fixtures, and unnecessary build inputs
  from production artifacts. Use multi-stage builds where useful. Preserve
  required certificates, runtime libraries, licenses, and operational assets.
- Apply payload or artifact compression only where supported and beneficial.
  Measure CPU cost, latency, compressed and unpacked bytes. Avoid recompressing
  compressed data; account for secret-dependent compression leaks when relevant.
- Measure artifact and dependency size before and after with equivalent build
  settings. Smoke-test the actual trimmed artifact, not only the source tree.

## Search competing implementations

For substantial optimization requests, explore materially different approaches
instead of stopping at the first improvement. Include the unchanged baseline,
a focused optimization, and a plausible redesign when justified by the problem.
Do not manufacture candidates for trivial edits or run experiments without a
credible mechanism for improvement.

- Define the primary objective and admissible limits before comparing results:
  for example, maximize successful throughput within latency, memory, size,
  and error budgets. Use the user's priorities; state provisional assumptions
  when absent. Never silently redefine success to favor a candidate.
- Inspect Git status and repository rules. Use separate branches and worktrees
  for conflicting experiments when useful. Preserve user changes and establish
  a common baseline, including relevant uncommitted changes without losing them.
  If Git is unavailable, use isolated copies and record the baseline instead.
- Keep candidate data, caches, ports, and generated artifacts isolated. Do not
  benchmark competing candidates concurrently on shared resources. Branches
  do not isolate databases or external services; use disposable test resources.
- Rewrites may replace internal algorithms, data structures, query strategies,
  or implementation structure within authorized scope. Preserve public
  contracts. Prepare concrete evidence before requesting approval for any
  otherwise unauthorized breaking or major architectural adoption.
- Maintain a shared correctness and security suite for all candidates. Add
  differential, property-based, or concurrency tests where they meaningfully
  verify equivalence, invariants, and edge cases. A faster invalid candidate
  is disqualified, regardless of its benchmark score.
- Screen candidates cheaply, then benchmark promising finalists across normal,
  peak, skewed, cold, warm, and failure workloads relevant to actual use.
  Alternate or randomize run order to reduce environmental bias. Keep unseen
  validation workloads for finalists to reduce benchmark-specific overfitting.
- Record candidate revisions, hypotheses, raw results, resource costs, and
  rejection reasons. Distinguish reliable wins, tradeoffs, and statistical ties.
  Prefer the smaller, simpler implementation when measurements are tied.
- If no candidate dominates across metrics, report the alternatives that offer
  real tradeoffs and select using the declared objective. Ask only when an
  unresolved priority materially changes the winner. Never label one metric's
  winner universally superior.
- Integrate the best eligible measured candidate within authorized scope, then
  rerun relevant tests and benchmarks on the integrated revision and artifact.
  Do not assume isolated gains survive integration or combine additively.
  Retain useful evidence; do not delete user branches or unrelated work.

## Run a trustworthy optimization loop

For each material change, state the bottleneck, hypothesis, expected effect,
and correctness risks. Keep experiments focused enough to explain their effect;
allow substantial rewrites when they test a credible better design. Compare
each candidate with the baseline under equivalent conditions.

- Record revision, runtime configuration, hardware or resource limits, dataset,
  load pattern, warmup, duration, repetitions, and relevant cache state.
- Use representative fixtures without live sensitive data. Test meaningful
  size and concurrency boundaries, not only tiny or evenly distributed inputs.
- Measure end-to-end latency percentiles, successful throughput, errors, and
  resource use as applicable. Include queueing and timeouts in the accounting.
- For capacity tests, distinguish offered from completed load. Avoid load
  generators that hide overload by waiting for slow responses before sending
  more work. Check that the generator itself is not the bottleneck.
- Repeat noisy results and report variability. Do not report a small unstable
  difference as a proven gain or infer reliable tails from too few samples.
- Run relevant behavior tests, including failure and concurrency cases touched
  by the change. Compare observable outputs and side effects where practical.
- Use microbenchmarks to isolate mechanisms, then verify end-to-end impact.
  Reject wins that merely reduce validation, drop work, or move costs elsewhere.

If execution is unavailable, deliver justified improvements and a reproducible
validation plan. Label performance gains as unverified. Do not invent results.

## Bound the effort and protect the system

Continue beyond initial targets while credible candidates offer meaningful
gains within scope and available time and compute. Agree or state a reasonable
experiment budget before expensive searches; respect explicit user limits.
After selecting a provisional winner, inspect its new bottleneck and test the
strongest remaining plausible challenger when resources permit.

Stop when credible alternatives have been evaluated, further experiments show
diminishing returns below a stated meaningful threshold, the budget is spent,
or progress needs unavailable evidence or a scope decision. Report remaining
untested ideas and why work stopped. Say "best measured candidate under these
conditions," never "absolute best" without an actual proof over a defined space.

Never trade away security, correctness, data integrity, or required durability
for benchmark results. Ask before destructive, breaking, or major architectural
changes. Run load tests locally or in an authorized test environment; production
load and infrastructure changes require authorization for that specific action.

## Deliver evidence

Report the changed bottleneck and why the solution helps. When measured, give
before/after values, units, workload, variability, and relevant tradeoffs.
For footprint work, include the relevant source, dependency, artifact, or wire
sizes. For security work, state controls changed and checks actually performed.
For competing implementations, include a compact comparison and explain why
the selected candidate won under the declared objective and constraints.
Separate demonstrated gains from expectations. State tests actually run,
remaining constraints, and any deployment or rollback considerations introduced
by the change. Retain useful benchmark commands or fixtures in the project when
they make future regressions reproducible; avoid unrelated benchmark scaffolds.

## Scope and release evidence

Use this for end-to-end decisions across components. When tracing identifies
a single dominant subsystem, narrow the experiment to that subsystem.

Replay a held-out request mix after integrating the winning revision.
Compare response semantics, errors, resource limits, and tail latency with
the baseline. Record the workload seed, release flags, exact run command,
and the result that would cause a rollback.
