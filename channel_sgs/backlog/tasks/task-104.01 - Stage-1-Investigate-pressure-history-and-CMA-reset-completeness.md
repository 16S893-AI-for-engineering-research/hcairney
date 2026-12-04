---
id: TASK-104.01
title: 'Stage 1: Investigate pressure history and CMA reset completeness'
status: Done
assignee:
  - '@pi'
created_date: '2026-11-14 01:28'
updated_date: '2026-11-14 18:20'
labels: []
dependencies: []
references:
  - docs/task027-pressure-history-gap.md
  - native/include/channel_sgs/solver_cma.inc
  - charles/src/BFM_RL_HC_TEST/cti_solver_ig_gpu.cu
  - docs/build-charles.md
  - docs/task074-stage3.md
  - docs/task104-stage1-reset-audit.md
parent_task_id: TASK-104
type: spike
ordinal: 101000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Before introducing independent flow resets, investigate the current source against the documented TASK-027 pressure-history finding. That finding described pressure history read before initialization and incomplete owned-plus-ghost coverage; it was source-level evidence, not a measured failure, and prior work explicitly preserved the existing numerical behaviour. Establish the current facts and the required reset contract without silently correcting numerical behaviour. No solver execution is authorized by this task. Any tests must run on default_group/debug-gpu, including CPU-only tests, following the project allocation/environment guidance.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Current startup and reset paths are audited for pressure-history initialization order, full required extent, ghost handling, and potential previous-rollout state; source evidence and conclusions are retained.
- [x] #2 The investigation identifies flow fields, wall/pressure history, forcing state, prepared time-stepping fields, and caches that must be restored or rebuilt for independent rollouts with monotonic step/time.
- [x] #3 Absolute step/time dependencies in forcing, boundary conditions, and model behaviour are audited; any conflict with the agreed monotonic-clock reset semantics is returned for review.
- [x] #4 CONDITIONAL_PROBE, WRITE_FORCE, and WRITE_IMAGE are audited for naming, open streams, scheduling, and accumulated state; required changes preserve current directories, unique outputs, and separated candidate statistics.
- [x] #5 Findings distinguish restoring configured flow and eliminating candidate carry-over from exact fresh-launch equivalence; no fresh-launch comparison is required.
- [x] #6 Any proposed correction changing numerical behaviour is presented for explicit approval before implementation; the handoff records the approval or unresolved gate and does not silently expand scope.
- [x] #7 No unapproved solver run occurs; any investigation tests execute only in documented debug-gpu allocations with retained commands and results.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read the prior pressure-history findings, parent reset contract, and environment guidance.
2. Trace startup, CMA candidate transitions, flow/history/forcing preparation, clock dependencies, and diagnostic outputs in the current source.
3. Retain source-backed findings and a reset handoff, explicitly separating unresolved numerical approvals from implementation scope. No solver runs or tests are planned.
4. Verify the investigation against each acceptance criterion and report findings and approval gates.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Completed source tracing and retained docs/task104-stage1-reset-audit.md plus source hashes/locations in artifacts/task104-stage1/source-audit.txt. Pressure-history order/coverage finding persists; reset helper rebuilds RHS before pressure initialization, allowing previous-rollout history. Inventoried restart/default/BC/forcing/prepared-field/cache/collection/diagnostic state and clock-sensitive modes. Numerical pressure scheme and optional clock-sensitive support remain explicit unresolved review gates. No implementation, build, tests, allocation, GPU query or solver execution; 0 started steps / 0 solver seconds.

Manual final verification against all seven investigation criteria is retained in artifacts/task104-stage1/verification.md. Read the full report and checked source-path conclusions against the cited allocation, kernels, restart hooks, candidate lifecycle, forcing and diagnostic code. git diff --check passed. This verifies the audit deliverable only, not solver behaviour. Stage 2 remains unstarted pending user review of Gates P and C.

Subsequent user decision (after this completed audit): TASK-104 now uses one fresh solver process per candidate, ordinary restart initialization of step/time, and evaluation subdirectories. The in-process reset handoff and monotonic-clock support proposal in this historical audit are superseded. Pressure-history initialization/filter modifications are explicitly deferred to separate investigation and correction; preserve current numerics in TASK-104 and document risks. This deferral resolves the implementation scope decision without correcting or dismissing the source findings. No numerical repeatability/A-B-A equality claim is required. See revised parent and Stage 2/3 tasks for the current contract; this completed audit and its acceptance evidence remain unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed the source-only reset audit in docs/task104-stage1-reset-audit.md, with source identity/location receipts and manual acceptance review in artifacts/task104-stage1/. Confirmed startup pressure-history use-before-initialization and incomplete launch coverage remain; existing reset RHS can consume previous-rollout pressure history. Retained required flow/BC/history/forcing/prepared-field/cache/collection/diagnostic reset contract, monotonic-clock conflicts, output-boundary requirements and Stage 2 handoff. Pressure numerical changes and clock-sensitive support choices remain unresolved approval gates returned to the user. No production source changes, builds, automated tests or solver runs; 0 steps / 0 solver seconds. git diff --check passed.
<!-- SECTION:FINAL_SUMMARY:END -->
