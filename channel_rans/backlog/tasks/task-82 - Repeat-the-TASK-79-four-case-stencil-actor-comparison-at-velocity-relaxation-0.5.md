---
id: TASK-82
title: >-
  Repeat the TASK-79 four-case stencil-actor comparison at velocity relaxation
  0.5
status: Done
assignee:
  - '@pi'
created_date: '2026-10-18 23:49'
updated_date: '2026-10-19 00:18'
labels: []
dependencies:
  - TASK-79
  - TASK-80
references:
  - TASK-81
  - runs/relaxation-sweep-v2/summary.json
  - runs/relaxation-sweep-v2/manifest.json
  - scripts/run_task79_coupled.py
  - scripts/report_task79_coupled.py
  - scripts/run_task80_coupled.py
  - configs/task79-coupled-v1.json
  - runs/task-82/coupled-v1/report/comparisons.json
documentation:
  - docs/task-79-readiness.md
  - docs/task-80-results.md
  - docs/task-82-readiness.md
  - docs/task-82-results.md
ordinal: 81000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-79 reference starts converged at velocity relaxation 0.7, but its production starts did not; doubling callbacks in TASK-80 still did not converge. The exploratory relaxation-sweep-v2 used the same two actor exports and original production velocity: at 0.5 both actors converged in 16 accepted steps with zero rejections (tanh 560 callbacks, residual/G 7.46e-10; ReLU 476 callbacks, 8.55e-10). Both also converged at 0.4; 0.7 exhausted 200000 callbacks and 0.2 exhausted retries. This motivates a formal four-case comparison at the fixed setting 0.5, not a claim of general robustness or monotonic benefit from lower relaxation.

Agreed scope: repeat exactly TASK-79 tanh seed 7600111/update 17700 and ReLU seed 7600131/update 11400, each from the retained N64 reference and original production starting velocity. Change only velocity relaxation 0.7 to 0.5 in scientific controls; retain TASK-79 100000 callbacks (not TASK-80 200000), 20000 step attempts, 600 seconds/case, 3600 seconds launch-through-report and 1 GiB monitored storage across a new task-specific root. Keep all original independent outcome checks. Historical artifacts and the exploratory sweep remain unchanged. No N128 solves, new reference, refit, reselection, RL, critic changes, continuation from stopped states or outcome-driven tuning.

Authorization: user approved task creation and requested acceptance criteria, completion checks and an implementation plan only. Planning is active; implementation and experimental launch are NOT approved. Return for implementation approval; after implementation, obtain separate approval bound to a frozen prelaunch record before any solve. Neither this task nor closure of TASK-79/80 grants launch permission.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Freeze exactly four cases in TASK-79 order (tanh reference, tanh production, ReLU reference, ReLU production), using the same selected checkpoints/exports, selection provenance and exact original initial velocities; verify actual bytes and checkpoint/export parity without reselection.
- [x] #2 Configuration comparison proves velocity relaxation 0.7 to 0.5 is the only scientific-control change from TASK-79. Retain N64 physics/mesh/action bounds, dt 40, Picard tolerance 1e-9, 100 iterations, 12 internal retries, unchanged termination tolerances/streak, 100000 callbacks, 20000 attempts, time limits and outcome rules. Only task identity/output/commands and required evidence metadata differ otherwise.
- [x] #3 Frozen-weight production inference recomputes ordered adjacent stencil inputs on every evolving velocity callback, preserving boundary centre substitution, fixed TASK-75 scaling and action mapping, without exploration, learning, clipping or input rescaling. Component-aware monitoring includes rejected candidates and a separate final-state summary, with unchanged training bounds and aggregation.
- [x] #4 Separate implementation and identity-bound launch approvals are recorded. Prelaunch record freezes sources/build/software, inputs, checkpoint/export identities, exact commands, four cases, controls/checks, exclusive output and budgets: 600 seconds/case, one 3600-second launch-through-report deadline, 1 GiB monitored task-root storage. Launch refuses changed identities, missing approval or existing output.
- [x] #5 Every case slot and attempt is accounted for exactly once, preserving histories, accepted/rejected counts, callbacks, reasons, elapsed time and partial evidence. Continue independent cases after ordinary nonconvergence/per-case timeout; pause on software/identity errors, invalid/nonfinite values or storage breach; stop total deadline. No automatic rerun, continuation or evidence deletion to continue; finite input excursions alone do not fail.
- [x] #6 Convergence requires steady_converged and final maximum cell residual/G <=1e-8 under unchanged steady controls. Only converged cases can pass width-weighted whole-channel velocity RMSE <=0.1 U+ and maximum <=0.5 U+. Report near-wall errors, bulk velocity and paired-start differences descriptively; nonconverged profiles remain diagnostic.
- [x] #7 Report separate raw/applied whole/near coefficient errors and gates (all four RMSE <=0.005, corresponding maxima <=0.02), viscosity, action clipping and coefficient changes from reference-state predictions. Publish independent convergence, velocity and coefficient outcomes, component coverage, all four profiles and missing evidence without equating coefficient success with flow agreement.
- [x] #8 Bounded software tests cover four-case scope, exact control delta and callback allowance, retained input/actor identities, evolving inference/monitoring, independent outcomes, approval/identity refusal, budget supervision and no-rerun accounting. Historical TASK-79/80 and sweep evidence stays byte-identical; no experimental solve is used as an approval-free test.
- [x] #9 Publish a reproducible all-four-case report and machine-readable metrics with profiles, histories, paired-start comparison, budgets and descriptive comparisons to retained TASK-79/80 outcomes. Identify the exploratory sweep as the reason for selecting 0.5 and distinguish software/build changes from the intended control change. Negative/incomplete results are valid assessment outcomes; conclusions apply only to these declared N64 cases, not general stability, physical validation or RL readiness.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Review current production/runner/report/test paths before implementation; retain researched plan and explicit implementation approval. Present a separately frozen prelaunch record for launch approval.
- [x] #2 Retain exact test commands/results and collection limits; focused and relevant compatibility checks, compilation and diff checks pass without launching experimental solves. Tests must remain safe to rerun after experimental output exists.
- [x] #3 Retain reproducible source/config/build/input identities, exact commands, approvals, attempt records and report in an exclusive task-specific location; verify historical TASK-79/80 and sweep hashes unchanged.
- [x] #4 Review all four slots, independent outcome checks and actual time/storage against limits, disclosing failures, missing data and any cap breach without invented counters or erased evidence.
- [x] #5 Present results for user outcome review and record limitations and follow-up suggestions without automatically launching further work; close only after evidence-backed criterion review.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
## Planning-only authorization and research
User requested this plan, not implementation or launch. In Progress denotes active planning only. Reviewed TASK-79/80 outcomes, sweep manifest/summary, current TASK-79 configuration/runner and TASK-80 task-specific reuse/identity gate. Retained historical source/input hashes match; TASK-80 preserves all 211 historical TASK-79 files. Current bounded checks: 48 passed; one historical prelaunch-only test assumes output absence after launch, so new tests must avoid that assumption. No code changes or new solves under this planning step.

1. After explicit implementation approval, re-read current paths and agree exclusive new task-specific config, runner/reporter, readiness/prelaunch documents and output/storage root. Reuse TASK-79 inference, monitoring, worker and supervision through a narrowly tested task-specific adapter; preserve historical scripts/configs and evidence. Do not copy TASK-80 two-case/200000-callback scope.
2. Add bounded tests first for four-case order, original starts/winners, unchanged scientific controls except relaxation=0.5, and max_callback_calls=100000. Check actual source/entrypoint identities and inspect/CLI parity to avoid the TASK-80 initial preflight bookkeeping refusal. Inspection must not create output or solve; test safely with output already present.
3. Implement only the necessary adapter/config and solver-free comparative reporting. Reverify TASK-78 selection freeze, checkpoint/export bytes and parity, retained reference/training bounds and original production velocity. Preserve all production inference and separate outcome gates. Test approval/identity refusal, budgets, continue/pause rules, no reruns and all-slot reporting using bounded inference, fake workers/clocks and fixtures only.
4. Run focused tests and explicitly bounded compatibility checks, compilation and diff checks; retain commands/results outside experimental output. Hash historical TASK-79/80 and sweep files before work and verify unchanged. Freeze source/build/software/thread/input identities, controls, case arrays, commands, exclusive root, shared reporting deadline and storage rules. Report any build/source difference from historical runs rather than silently claiming an exact matched control.
5. Present readiness and frozen prelaunch record, then STOP for separate identity-bound launch approval. No real solve before that approval; changed identities require reinspection/review.
6. Only after approval, reinspect, reserve exclusive output and execute the four original-start cases once within original TASK-79 budgets. Monitor periodically, continue ordinary nonconvergence/timeouts, pause software/invalid/nonfinite/storage problems and preserve partial/unattempted evidence. No tuning, relaunch or extra solve.
7. Produce solver-free report within the same launch-through-report deadline. Show independent convergence/velocity/coefficient outcomes, component coverage and final summaries, profiles, paired-start differences, original 0.7 comparison and TASK-80 context; disclose missing evidence and budget issues. Verify historical bytes unchanged, review criteria with evidence and return for user outcome review before closure.

Implementation detail: add TASK-82-only runner/config/reporter/tests and readiness records. Reuse retained inspection, worker and supervision without changing historical scripts; use a task-specific launch accounting function so the correct prelaunch record is copied. Keep historical byte inventory outside the experimental root.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User instruction received: “go ahead and implement and launch backlog task 82. return to me once the task is complete”. Implementation is now authorized. The existing acceptance criterion requires a separate approval bound to the completed frozen prelaunch record; this cannot yet be recorded because that record does not exist. Implement and freeze first; retain the separate identity-bound approval gate.

Implementation completed without experimental solves. Added configs/task82-coupled-v1.json, scripts/run_task82_coupled.py, scripts/report_task82_coupled.py, tests/python/test_task82_followup.py and docs/task-82-readiness.md. Exact four original starts/actors, retained identities/parity and training bounds verified; only intended scientific delta is velocity_relaxation 0.7 -> 0.5 with 100000 callbacks. Reuses unchanged TASK-79 worker/monitor/supervisor and four-slot reporting; task-specific launch copies TASK-82 prelaunch and preserves single-deadline/no-rerun accounting. Comparisons include retained TASK-79/80 outcomes; missing TASK-80 reference slots remain absent by design. Bounded checks: 454 passed, 32 deselected, one existing old-NVIDIA-driver CPU-fixture warning; collection 454/486. Exact command/exclusions/results in docs/task-82/software-check-command.sh, software-tests.txt, software-collection.txt; Python compilation, tracked diff and explicit new-file whitespace checks pass. No C++ source/build change; software identity equals historical TASK-79. Historical bytes verified against docs/task-82/historical-sha256.json. Separate frozen prelaunch record docs/task-82/prelaunch.json SHA256 8475b407b736a7d7b481a20f1b513c853a4293dde1ae2f32900af2a4114e1292; fresh direct inspection equals frozen CLI identity. Unapproved template launch refused before creating runs/task-82. Approval template under docs/task-82 has launch_approved=false and grants nothing. Remaining blocker: task explicitly requires separate user approval bound to this now-existing frozen record and budgets (600s/case, 3600s launch-through-report, 1 GiB root). Remain In Progress; no attempt, experimental result or outcome review is claimed. AC1/2/3/8 checked on bounded software evidence; experimental/report/budget/approval criteria remain pending.

Separate launch approval received verbatim: “yes I approve, go ahead and launch the runs. probe the runs periodically and return to me once they are complete”. Approval recorded at runs/task-82/approval-launch.json, bound to the unchanged docs/task-82/prelaunch.json SHA256 8475b407b736a7d7b481a20f1b513c853a4293dde1ae2f32900af2a4114e1292 and exact freshly verified identity. All 540 historical files match. Authorized four original-start cases once, 600 seconds/case, 3600 seconds launch-through-report, 1 GiB monitored storage; no tuning or automatic rerun. Frozen readiness document remains unchanged as historical prelaunch evidence; this note and approval supersede its pending-approval wording.

Approved launch completed successfully, with periodic probes retained at runs/task-82/agent-probes.jsonl. All four slots attempted exactly once and steady_converged, zero rejected steps, all independent convergence/velocity/coefficient gates pass. TASK-79 order: tanh reference 12 accepted/326 callbacks/residual 8.30775e-10/whole U+ RMSE 0.0139175621; tanh production 16/560/7.45958e-10/0.0139175623; ReLU reference 11/227/6.88087e-10/0.00223619726; ReLU production 16/476/8.54592e-10/0.00223619725. All raw/applied whole/near coefficient gates pass, zero action clipping. Small finite nominal/training excursions disclosed, complete component aggregates and separate final summaries retained. Paired-start U+ RMSE 1.58555e-10 tanh and 1.56984e-11 ReLU. Total launch-through-report 27.0488344/3600 seconds; case wall times 5.37,5.48,5.10,5.33/600 seconds; post-probe storage 5357699/1073741824 bytes. No timeout, cap breach, partial slot, rerun, continuation, tuning or missing terminal counters. Timed report and all four profile PNG/JSON files exist; report process returned 0. Later independent read-only audit docs/task-82/verify-results.py -> results-verification.txt confirms copied/current identities, approval/record bytes, all 540 historical files unchanged, gates recalculated from profiles/retained reference, complete histories and component aggregates. Postlaunch focused safe software tests: 61 passed in 20.53 seconds, no experimental solves. Full outcome review and limitations: docs/task-82-results.md. All acceptance criteria evidence reviewed; DoD5/task terminal closure remains pending user outcome review per retained plan. No follow-up work launched.

User outcome review and explicit closure approval received: “I have reviewed, go ahead and close task 82”. All nine acceptance criteria and five completion checks are satisfied using the retained results, bounded tests and final read-only evidence audit. Updated docs/task-82-results.md to record reviewed closure; frozen prelaunch and experimental evidence remain unchanged. No additional runs or follow-up work launched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented and executed the four original N64 stencil-actor cases at velocity relaxation 0.5, changing no other scientific controls from TASK-79. All four converged with zero rejected steps and independently passed velocity and raw/applied whole/near coefficient gates; callbacks in declared order: 326, 560, 227, 476. Launch-through-report completed in 27.05 seconds with about 5.11 MiB storage, within approved limits. Evidence: docs/task-82-results.md and runs/task-82/coupled-v1/report/; 454 prelaunch software checks and 61 postlaunch focused checks passed. Final read-only audit verified independent metrics, complete accounting and all 540 historical files unchanged. User reviewed outcomes and approved closure. Conclusions remain limited to these four N64 cases; no general stability, physical validation or RL-readiness claim, and no further runs authorized.
<!-- SECTION:FINAL_SUMMARY:END -->
