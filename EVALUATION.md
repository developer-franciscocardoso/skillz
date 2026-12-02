# Evaluating engineering skills

Use this standard when changing a skill or deciding whether to adopt it.
Keep the rubric outside the skill prompt so routine tasks pay no token cost.
A score applies to the named revision, model, tools, and tested workloads.

| Points | Dimension | Evidence for full credit |
|---:|---|---|
| 10 | Discovery | Natural requests select it; neighboring tasks route correctly. |
| 10 | Usability | A fresh session can start and finish from the instructions. |
| 15 | Correctness | Independent checks confirm behavior and public contracts. |
| 10 | Security | Relevant access, isolation, and sensitive-data checks pass. |
| 20 | Task outcome | Delivered changes meet the declared workload objective. |
| 10 | Comparative value | A material benefit repeats against ordinary prompting. |
| 10 | Robustness | Edge cases, failures, and keep-baseline cases are handled. |
| 5 | Efficiency | Time, tokens, compute, and dependencies fit the budget. |
| 5 | Reproducibility | Another evaluator can rebuild and verify the result. |
| 5 | Maintainability | A reviewer can understand, update, and retest the work. |

## Run a fair comparison

1. Select an authorized project snapshot. Include a realistic improvement
   opportunity, a case with no worthwhile change, and an ambiguous case.
   Reserve a fresh workload or revision for confirmation. Keep expected
   answers and independent acceptance tests outside the agent workspace.
2. Before running, define observable checks for each dimension, its success
   threshold, the smallest useful gain, and resource limits. For discovery,
   enable normal selection and record which skill actually loads.
3. For effectiveness, start fresh sessions from identical snapshots with the
   same task, model, tools, and budget. Enable only the candidate skill in
   the treatment and disable it in the control. Give the agent the problem;
   let it collect measurements and decide whether to change the project.
4. Alternate run order. Repeat pairs on independent tasks and rerun noisy
   cases. Record candidate failures, timeouts, user interventions, costs,
   outputs, and the final integrated benchmark. Blind reviewers to the arm
   where feasible. Compare uncertainty with the declared meaningful gain.
5. Award each dimension its weight times the fraction of predefined checks
   passed. Show raw counts per dimension. Mark missing evidence untested and
   withhold an overall rating until every dimension has been evaluated.
   A reproducible advantage is required for full comparative-value credit.
   Report a critical correctness or security failure as a release blocker
   regardless of the total. Preserve commands and sanitized evidence.

## Starting tasks for this collection

| Skill | Give the agent | Independently verify |
|---|---|---|
| backend-performance | A service with a slow request path | Tail latency under mixed load, responses, memory limit |
| build-footprint | A bloated production release | Fresh and upgrade bytes, startup and runtime assets |
| ci-critical-path | A slow pipeline and job history | Paired elapsed times, runner cost, failing gate |
| memory-retention | A long-running service with rising RSS | Retained growth after warmup and cleanup on cancellation |
| query-plan-tuning | A slow query and skewed database | Result equivalence, read throughput and write latency |
| serialization-performance | A slow streamed response | First usable record, completion, old-client compatibility |
| test-suite-optimization | A suite with overlap and costly setup | Historical fault detection after all deletions together |
| worker-throughput | A queue with bursts and retries | Unique completions, oldest age, recovery after interruption |

Report the strongest alternative, conditions where the winner changes, and
any remaining uncertainty. A perfect score means all declared checks passed
within this evaluation's scope. Re-evaluate after material changes to the
skill, model, tools, or workload.
