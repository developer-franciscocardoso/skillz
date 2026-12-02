---
name: test-suite-optimization
description: >-
  Audit redundant or slow tests, consolidate overlapping cases, and verify
  that the remaining suite still detects the regressions each case protects.
---

# Optimize the test suite

Start with the exact CI selection and runner settings. Record collected test
IDs, retries, skips, runtime, and fixture setup time. Group candidate tests by
observable contract, input partition, entry point, test layer, and failure
mode. Shared lines of coverage or similar names only identify leads.

For each proposed removal, name the surviving test and the fault both should
catch. Look up the original regression when possible. Check boundaries, roles,
side effects, real dependency wiring, and platform-specific behavior. A mock
and an integration test can assert the same result and protect different paths.

In an isolated checkout, replay the historical bug or make a small deliberate
logic error corresponding to the contract. Run each candidate individually.
Check that both fail at the intended assertion, then that the proposed suite
still fails with the redundant case excluded. Restore the correct code and
require a green run. A crash during setup gives no evidence about the contract.
One seeded fault verifies only that failure mode. Keep any case whose distinct
protection remains uncertain; document the evidence needed to revisit it.

If setup dominates, share immutable fixtures or narrow expensive setup before
dropping cases. Use named parameterized cases where inputs vary under one
contract. Preserve per-case reporting and state isolation. Re-run affected
tests alone and together, including the supported parallel mode.

Report a retain, consolidate, or remove decision per candidate group with
surviving test IDs and evidence. Compare repeated wall times and runner cost
under the same conditions. Flag losses of coverage or diagnostic precision.

## Challenge the removal decision

Map each distinct assertion, fixture state, and execution boundary to a
surviving case. Choose a discriminating fault for each plausible difference,
such as a lost ordering guarantee or a missing rollback. Run the reduced suite
with all proposed deletions applied together so two candidates cannot silently
serve as each other's replacement. Retain the smallest set that still exposes
every checked regression. Preserve uncertain cases and report the uncertainty.

## Scope and release evidence

Use this to review test cost or redundancy. When feedback is slow despite a
fast suite, check runner queues and pipeline dependencies first.

Before removing a test, inspect how CI selects it by name, marker, platform,
and permissions. Preserve a restricted-role or denial-path test when the
proposed replacement only exercises success. Replay from a fresh checkout
with the original and reduced test selections. Record test IDs, runner flags,
seed, and the fault diff. Keep the case when savings are negligible and its
removal makes future failures harder to diagnose.
