---
name: ci-critical-path
description: >-
  Reduce CI feedback time while preserving required test and release coverage.
---

# Measure time to actionable feedback

Trace recent comparable runs from enqueue to the last required check. Separate
queue time, setup, execution, and artifact transfer. Identify the longest
chain of dependent jobs. Improving work outside it may save runner minutes
without getting a result to the developer sooner.

Compare scheduling changes, balanced shards, or dependency caching. Include
cold and warm runs. Key caches by toolchain, platform, and dependency inputs.
Keep untrusted changes from writing caches consumed by privileged jobs.
Compare collected test IDs and required gates before and after. On an isolated
branch, confirm a known failing test still blocks success. Select by elapsed
time and runner cost over repeated runs.

## Distinguish a faster build from a quieter runner

Interleave baseline and candidate runs on the same runner class and revision
of the application. Pair cold with cold and warm with warm. Inspect paired
time differences alongside queue delay and runner minutes. Decide the smallest
worthwhile gain before sampling. If plausible timing variation spans both a
worthwhile gain and a regression, report the comparison as inconclusive.
