---
id: TASK-027.01
title: Preserve exact solver tail timing in versioned checkpoints
status: Done
assignee:
  - '@openai'
created_date: '2026-10-31 20:13'
updated_date: '2026-10-31 21:05'
labels:
  - stage-6
milestone: m-5
dependencies: []
references:
  - docs/task027-progress.md
  - docs/checkpoints.md
  - docs/checkpoint-solver-audit.md
parent_task_id: TASK-027
type: bug
ordinal: 37000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-027 restore work found a continuation input missing from TASK-026 checkpoints. In runIgGpu(), the local double time_prev holds the simulation time at the previous host-sync/processStep call. Capture pauses before the current step tail calls processStep(time-time_prev), then updates time_prev. Ordinary restart startup instead initializes time_prev to current TIME and calls processStep(0.0,true). Reusing startup would not reproduce the pending tail, including its statistical weight. TIME advances through multiple Runge–Kutta additions, so subtracting DT is not a general exact reconstruction. Existing schema-1 companion metadata does not record time_prev.

Scope: correct the saved continuation contract with explicitly versioned metadata and validation, preserving the exact original loop value rather than guessing. Older checkpoints lacking the required value must remain distinguishable/readable for integrity inspection but must fail clearly if requested for production resume. Coordinate the saved value and its restore interface with TASK-027 pending-tail re-entry; the full solver restore/launcher and uninterrupted-versus-resumed CFD qualification remain parent-task work. Review nearby loop bookkeeping for other required numerical continuation inputs and document the supported limits; do not broaden support for unaudited statistics or diagnostics.

Source evidence: build/task026-solver/src/BFM_RL_HC_TEST/cti_solver_ig_gpu.cu around 5954, 6279–6280 and 6396–6397; cti_solver_charlesCommon.cpp around 2035–2069. The approved smoke uses SYNC_INTERVAL 1 and no explicit statistics requests. This finding is a source-level capture gap, not an observed numerical mismatch. Existing CPU restore work and publication-retry changes are retained separately under TASK-027.

Keep changes project-local; reference solver projects and legacy smarties remain inspection-only. This task creation does not start implementation or authorize additional solver runs. CPU/build limits and any shared CFD accounting/review constraints remain those of TASK-027; do not consume a separate CFD budget or add an extra solver scenario.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 New completed-boundary checkpoints save the exact time_prev value from before the captured pending tail, associated with the same step/time, solver position and checkpoint integrity manifest; capture does not update statistics or advance the flow.
- [x] #2 The extended format is explicitly versioned. Missing, corrupt, nonfinite, inconsistent or unsupported tail-timing metadata is rejected clearly before continuation. Older checkpoints remain available for integrity inspection but cannot silently resume with inferred or default timing.
- [x] #3 The restored pending-tail interface reproduces the saved statistical weight from the original TIME and time_prev without a new initial processStep call, duplicate tail processing, or changes to the already-prepared RHS. Full solver re-entry remains coordinated with TASK-027.
- [x] #4 Bounded CPU/native tests verify exact timing-value round trips and original-versus-restored pending-tail call ordering and weight, including a floating-point case where subtracting DT is not an exact reconstruction, malformed/older formats, and capture without side effects. CPU substitutes are not reported as CFD equivalence.
- [x] #5 Checkpoint documentation and the TASK-027 handoff record the format/compatibility decision, required continuation inputs, supported statistics/diagnostic limits, changed paths and exact bounded test results. Actual solver qualification remains explicitly pending under the parent task and its existing aggregate budget.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review capture, validation, local solver loop and parent restore interfaces; retain project-local and bounded CPU-only scope.
2. Add failing tests for version-2 exact time_prev capture, legacy inspection/resume rejection, malformed timing and native one-shot pending-tail handoff.
3. Thread the original loop time_prev through the capture ABI; version prepared metadata and validate timing before publication/resume. Provide a C++11 one-shot saved timing handoff for parent tail re-entry, without implementing full solver startup.
4. Run focused native/CPU checks and full CPU regressions with CUDA hidden, one numerical thread, <=300 seconds per command and <=2 GiB target RSS; no solver execution.
5. Document nearby loop audit, compatibility/statistics limits, exact results and changed paths; hand full solver qualification back to TASK-027.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Scope clarification: TASK-027.01 must implement and test the saved timing handoff needed by pending-tail restoration; it need not implement the complete solver restore path. A CPU/native test of that interface does not establish actual solver continuation. Full solver re-entry and uninterrupted-versus-resumed solver qualification remain TASK-027 work. This clarification does not start implementation or authorize solver runs; status remains To Do.

Implemented prepared schema 2 with exact JSON binary64 time_prev, capture ABI forwarding of the untouched loop value, strict new-publication validation, legacy schema-1 integrity inspection and fail-closed resume checks in latest_checkpoint and restore_service. Added C++11 noncopyable one-shot timing handoff and native metadata reader; full tail/solver startup remains parent work. First focused CPU/native check: 68 passed in 41.00s, peak370884KiB; expected pre-implementation format/handoff red logs retained in evidence/task027.01. No solver executable invocation/GPU/CFD; aggregate parent usage remains0 steps/0s.

Closeout evidence: final full CPU suite1474 passed/182 optional skips in219.18s, peak392184KiB (evidence/task027.01/full-cpu.log), including all new timing/legacy/publication tests and exact learner continuation regressions. Intermediate focused68 passed40.71s/370744KiB. Adapter compile/link10.26s/427228KiB; project-local solver compile/link18.04s/435124KiB with <=2 jobs, no executable invocation. Build trees14MiB+210MiB; patch reverse dry-run and before/after hashes verified; git diff --check clean. Changed paths, commands, binary SHA256, format2/outer1 compatibility, required inputs and nearby bookkeeping/statistics limits recorded in docs/{checkpoints,checkpoint-solver-audit,task027-progress}.md. AC1-4 verified by real native serialization/handoff, C++11 bridge forwarding/failure-consumption and CPU full-checkpoint integrity/resume rejection tests; this is NOT actual CFD continuation. Full native allocation/restore/tail startup, launcher and matching solver qualification remain pending under TASK-027. No solver/GPU execution; aggregate parent usage0 steps/0s; existing budget/scenario unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented prepared schema2 saving exact loop time_prev under the existing step/time/position/policy integrity binding; schema1 remains inspectable but cannot resume. Added validated C++11 one-shot pending-processStep timing handoff, capture ABI/local-mirror patch, malformed/legacy/side-effect/order/exact-weight tests and updated checkpoint/audit/parent handoff docs. Verified1474 CPU tests passed,182 optional skips; adapter and project-local solver compile/link pass; no GPU/CFD execution. Full solver re-entry and numerical qualification remain TASK-027 work.
<!-- SECTION:FINAL_SUMMARY:END -->
