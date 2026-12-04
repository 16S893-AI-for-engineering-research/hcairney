---
id: TASK-77
title: Assess all six TASK-76 scalar networks in 12 coupled N64 flow solves
status: Done
assignee:
  - '@pi'
created_date: '2026-10-18 17:40'
updated_date: '2026-10-18 18:30'
labels: []
dependencies:
  - TASK-76
references:
  - scripts/run_task76_pretrain.py
  - scripts/run_task77_coupled.py
  - scripts/report_task77_coupled.py
  - python/channel_rans/coupled_assessment.py
documentation:
  - docs/task-76-results.md
  - docs/task-76-readiness.md
  - docs/task-77-readiness.md
ordinal: 76000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-76 produced six diagnostic scalar-input networks but no coefficient-qualified winner, so no coupled flow solves ran. The largest coefficient errors were near the low-shear centreline; their effect on velocity remains unmeasured. The user agreed to test all six retained diagnostic checkpoints on N64 from both the converged Van Driest reference velocity and the standard production starting velocity (12 solves), with fixed weights and coefficients recomputed from the evolving flow. This is a new diagnostic investigation, not a change to TASK-76 qualification or selection. Evaluate convergence, velocity agreement and coefficient accuracy separately.

Confirmed operating choices: retain existing solver settings, with 20000 step attempts and 600 seconds per solve. Ordinary nonconvergence, per-solve timeout and budget exhaustion are recorded and do not block other independent cases. Pause for software errors, invalid inputs or nonfinite outputs; no automatic retries. Whole-channel velocity gates are width-weighted RMSE <=0.1 U+ and maximum error <=0.5 U+; near-wall velocity errors are descriptive, not additional gates. Comparison of final solutions from the two starts is descriptive only, without an agreement threshold.

Report input excursions against both the nominal fixed-scaling range [-1,1] and the observed N256 training-input range (approximately [-0.99216,0.99964]; use exact retained data for bounds). Monitor throughout each solve and provide a separate final-state summary: input minimum/maximum and fraction of cells outside each range. Excursions alone are not failure or pause conditions; do not clip or rescale inputs. Report coefficient clipping at the existing action bounds separately.

The overall time budget and storage cap remain to be proposed and explicitly frozen in the approved prelaunch record. Authorization covers task creation and this specification update only: no implementation or experimental launch is authorized. Obtain separate implementation and launch approvals. Review these results with the user before beginning the stencil follow-up. No RL training is in scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 All six retained best-overall diagnostic checkpoint identities and both N64 initial-state identities are recorded before launch; the matrix contains exactly 12 declared solves without outcome-driven checkpoint selection.
- [x] #2 Normal coupled inference recomputes state inputs and coefficients as velocity evolves, with fixed actor weights, no exploration or learning, and unchanged physics, mesh, scaling, action bounds and declared solver controls.
- [x] #3 An approved prelaunch record freezes commands, source and input identities, output location, convergence criteria, velocity comparison criteria, the confirmed 20000 step attempts and 600 seconds per solve, total budget, storage cap, and failure/pause rules; implementation and launch approvals are recorded separately. The total time budget and storage cap require explicit agreement before launch.
- [x] #4 Every attempted solve has retained status, convergence history, steps, elapsed time and failure accounting. Ordinary nonconvergence, per-solve timeout and budget exhaustion do not block other independent cases; software errors, invalid inputs and nonfinite outputs pause execution. Failed or incomplete runs are not represented as converged and no undeclared retries occur.
- [x] #5 For converged runs, report whole-channel and near-wall width-weighted velocity errors, maximum error, bulk velocity and U+ profiles against the matching Van Driest reference. Apply velocity gates only to whole-channel RMSE <=0.1 U+ and maximum error <=0.5 U+; near-wall errors and comparison of final solutions from both starts for each checkpoint are descriptive only, with no additional agreement threshold.
- [x] #6 Report final coefficients and turbulent viscosity, coefficient changes from reference-state predictions, and coefficient clipping at existing action bounds. Monitor input excursions throughout each solve against both [-1,1] and the exact observed N256 training-input range, retaining input minima/maxima and fractions of cells outside each range, with a separate final-state summary. Do not clip or rescale inputs or treat finite excursions alone as failure/pause conditions. Convergence, whole-channel velocity agreement and coefficient gates have separate outcomes.
- [x] #7 Automated checks cover diagnostic checkpoint loading, evolving-state inference, metric calculations, failure reporting and retained TASK-76 compatibility; historical artifacts, frozen selections and qualification rules remain unchanged.
- [x] #8 Publish all 12 case outcomes and limitations for user review without declaring coefficient-failing actors RL-ready or claiming physical validation; no RL or stencil experiment is launched under this task.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse and verify all six retained TASK-76 best-overall checkpoints, N64 reference and production starts; declare a fixed 12-case matrix in read-only inspection.
2. Add separate TASK-77 monitoring/metrics and approval-bound subprocess runner with 600-second solve guards, unchanged controls, no retries, retained partial histories and pause/continue accounting. Propose 10800 seconds total and 1 GiB storage; require explicit approval before launch.
3. Add read-only all-case reporting and a prelaunch review document with exact commands and implementation/launch approval boundary.
4. Test metrics, evolving frozen inference, checkpoint compatibility, approval refusal and failure accounting using software fixtures only. Run relevant existing regressions; leave TASK-77 in progress without launching experimental solves.

5. Launch approved fixed 12-case matrix with 10800 seconds total and 1073741824 bytes storage; retain frozen inspection/approval, monitor for pause, and report all outcomes for user review.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implementation approved by user: "Go ahead and implement the infrastructure needed to complete task 77 but do no launch the runs until I review". Launch remains unapproved; total time and storage limits remain proposals.

Infrastructure implementation ready for user review; launch remains unapproved. Added fixed six-checkpoint/two-start identity inspection, separate approval and explicit budget/storage binding, evolving frozen inference, callback excursion/clipping logs, scalar iteration histories, 600-second watchdogs, exclusive attempts/no retry, pause/continue accounting, separate convergence/velocity/coefficient outcomes and read-only all-12-case reporting. Proposal: total 10800 seconds and 1073741824 bytes across runs/task-77, requiring explicit agreement before launch.
Verification: 393 focused tests passed in 48.71 s; Python compilation and git diff --check passed. Tests include real retained diagnostic loading, exact 12-case matrix, hand-computed metrics, separate gates, approval refusal, subprocess software-error pause vs ordinary-nonconvergence continuation, no relaunch, partial history reporting and nested numerical-failure pause. Only test subprocesses and safe inspection ran, not experimental solves. Existing CUDA-driver warning only. Safe final inspection saved to /tmp/task77-inspection-final.json (temporary, not an approved launch record). runs/task-77/coupled-v1 does not exist. No launch approval file was created. Review docs/task-77-readiness.md before deciding budgets and granting launch approval. Task remains In Progress; execution-dependent criteria remain unchecked.

User separately authorized launch: "go ahead and launch the task 77 runs", then explicitly approved the proposed 3-hour total and 1 GiB storage limits: "yes both limits are fine". Fresh inspection passed; exact 12-case source/input identity frozen in runs/task-77/inspection.json and approval.json. Launch command and controls are as documented in docs/task-77-readiness.md. No RL or stencil runs authorized.

Approved matrix launched in background using nohup, launcher PID 115609. Output reservation and manifest created at runs/task-77/coupled-v1; first case tanh-s7600111-reference started. Logs: runs/task-77/launch.stdout.log and launch.stderr.log. No retries or follow-up experiments launched.

All 12 declared cases have terminated; matrix_completed in 381.788 seconds (~6 min 22 s). No case converged. All six reference-start cases ended retries_exhausted; all six production-start cases ended callback_budget_exhausted. No pause, automatic relaunch, RL or stencil runs. Read-only all-case reporting generated at runs/task-77/coupled-v1/report/report.md and all-cases.json. Nonconverged final-state comparisons do not qualify as passing velocity results. Task remains In Progress pending user review and acceptance review.

Final acceptance review: verified manifest identity equals explicit approval, all 12 report entries have attempt/completion/result/metrics/history/input evidence, and all convergence gates are false. Re-ran TASK-77 automated checks: 16 passed in 3.19 s. Earlier compatibility suite: 393 passed. Criterion 5 is conditional on convergence: no converged cases exist, so no passing velocity comparisons or paired converged-state comparisons are claimed. User reviewed the all-case outcome and requested closure. No follow-up experiment started.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed all 12 approved N64 diagnostic solves using six fixed TASK-76 networks and two starts, within the approved 3-hour/1-GiB limits. None converged: six reference starts exhausted solver retries; six production starts exhausted callback budgets. All outcomes, histories, input excursions and final diagnostics retained under runs/task-77/coupled-v1; report/report.md and report/all-cases.json publish all cases and limitations. Verified frozen approval and complete 12-case evidence; 16 TASK-77 checks passed at closure, with 393 focused checks passed before launch. User reviewed outcomes and authorized closure. No actors declared RL-ready, no physical validation claimed, and no RL/stencil experiments launched.
<!-- SECTION:FINAL_SUMMARY:END -->
