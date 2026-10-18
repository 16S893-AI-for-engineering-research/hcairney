---
id: TASK-79
title: >-
  Assess the best TASK-78 tanh and ReLU stencil actors in four coupled N64 flow
  solves
status: To Do
assignee: []
created_date: '2026-10-18 20:03'
labels: []
dependencies:
  - TASK-78
references:
  - TASK-77
  - TASK-78
  - python/channel_rans/coupled_assessment.py
  - scripts/run_task77_coupled.py
  - scripts/report_task77_coupled.py
documentation:
  - docs/task-77-readiness.md
  - docs/task-78-readiness.md
  - runs/task-78/pretrain-v1/report/report.md
ordinal: 78000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-78 preliminarily succeeded at coefficient fitting: its frozen tanh and ReLU activation winners pass the N64 and previously inspected N128 coefficient gates, but neither has been tested in coupled flow. TASK-77 scalar actors failed to converge in all 12 cases; that motivates this assessment but predicts neither stencil success nor failure. Determine whether the two existing winners reach a steady N64 flow and agree with the retained Van Driest reference when coefficients respond to evolving velocity. Keep convergence, velocity agreement and coefficient accuracy separate.

Agreed scope: exactly four cases, using tanh seed 7600111/update 17700 and ReLU seed 7600131/update 11400, each from the retained N64 converged Van Driest reference velocity and the standard production starting velocity. Preserve TASK-78 selection freeze SHA256 8e85e10f1b01fe9b70249a95df951712e06a41f0d6592f2e6360130c6d509a6e and verify actual checkpoint/export hashes before launch. N64 only; no N128 solves, new references, replacement checkpoints, all-seed sweep, refitting, RL, critic changes or outcome-driven solver tuning.

Use unchanged TASK-77 physics, mesh, action bounds and solver controls, including 20000 step attempts, 600 seconds per case and existing callback/physical-time/convergence limits. Agreed task-specification caps: 3600 seconds total including execution/reporting overhead and 1073741824 bytes (1 GiB) storage. Ordinary nonconvergence and per-case timeout do not block independent cases. No automatic reruns; internal solver retries remain part of the unchanged controls. Pause on software errors, invalid/nonfinite values or storage breaches; stop at the total time limit and retain partial evidence. Finite input excursions alone are not failures.

Authorization: user approved task creation and this scope only. IMPLEMENTATION NOT APPROVED. EXPERIMENTAL LAUNCH NOT APPROVED. TASK-78 final review/closure remains a dependency. Obtain explicit implementation approval before code work; after implementation, present and obtain separate approval of a frozen prelaunch record before any experimental solve. Record the researched implementation plan when the task is activated, as required by the project workflow. A successful assessment applies only to these four declared cases, not general stability, physical validation or RL readiness.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Before launch, verify and freeze the two TASK-78 activation-winner checkpoint/export hashes, selection provenance, retained N64 reference and production initial-state identities, and exactly four declared cases. No flow-result-based reselection or replacement is permitted.
- [ ] #2 Normal production inference recomputes ordered adjacent-cell stencil inputs and coefficients from every evolving velocity callback with frozen weights. Preserve TASK-78 independent centre substitution for missing neighbours, fixed TASK-75 scaling, feature identity, architecture, physics and action bounds. No exploration, learning, input clipping or rescaling occurs.
- [ ] #3 A separately approved prelaunch record freezes source/software/input identities, exact commands, exclusive output location, all four cases, unchanged TASK-77 solver controls and convergence/comparison rules, 20000 step attempts and 600 seconds per case, 3600 seconds total including execution/reporting overhead, 1 GiB storage, and pause/continue rules. Implementation and launch approvals are recorded separately; task creation is neither approval.
- [ ] #4 All four case slots are accounted for, including failed, incomplete and unattempted cases. Retain available residual/convergence histories, accepted/rejected steps, callback counts, elapsed time, termination reasons and partial failure evidence. Continue independent cases after ordinary nonconvergence or per-case timeout, pause for software errors/invalid or nonfinite values/storage breaches, and stop at the total time limit. No undeclared reruns or outcome-driven tuning occur.
- [ ] #5 Convergence requires steady_converged and final maximum cell residual/G <=1e-8 with unchanged TASK-77 steady controls. For converged cases, report width-weighted whole-channel velocity RMSE <=0.1 U+ and maximum error <=0.5 U+ as separate velocity gates. Report near-wall errors, bulk velocity, U+ profiles and paired-start final-state differences descriptively, without extra thresholds. Nonconverged final profiles are diagnostic only and cannot pass flow-agreement checks.
- [ ] #6 Report final raw/applied coefficient whole/near RMSE and maxima, turbulent viscosity, action-bound clipping and coefficient changes from reference-state predictions. Preserve TASK-78 coefficient gates (all four RMSEs <=0.005 and corresponding maxima <=0.02) as an outcome separate from convergence and velocity agreement.
- [ ] #7 Monitor each of the three stencil components separately throughout inference, including rejected solver candidates, and provide a separate final-state summary. Retain component minima/maxima and cell fractions outside both [-1,1] and exact corresponding augmented N256 training-component bounds, with documented aggregation. Do not flatten away component identity, clip/rescale inputs or treat finite excursions alone as failure.
- [ ] #8 Bounded automated checks cover retained stencil winner loading, evolving-state production inference, adjacent order and boundary substitution, component-wise monitoring, velocity/coefficient metrics, separate outcome gates, approval refusal and pause/continue/no-rerun accounting. Preserve historical scalar compatibility and TASK-76/77/78 artifacts and selections.
- [ ] #9 Publish a reproducible all-four-case report with convergence and budget accounting, separate velocity/coefficient outcomes, velocity/coefficient profile plots, input coverage, paired-start comparisons and limitations. Failures and incomplete cases remain visible. No RL, N128 solve, new reference, refit or physical-validation/RL-readiness claim occurs under this task.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Before implementation, review TASK-78 completion evidence and current production paths, obtain explicit implementation approval, activate the task and record the researched implementation plan. Obtain separate prelaunch approval before any experimental solve.
- [ ] #2 Retain reproducible source/software/configuration/input identities, commands, winner provenance, initial-state identities, frozen approval and complete attempt accounting in a new exclusive task-specific output location; preserve TASK-76/77/78 evidence unchanged.
- [ ] #3 Focused software and relevant compatibility checks pass, with commands and results retained separately from experimental evidence. No experimental solve is launched as an approval-free test.
- [ ] #4 Account for actual cases, elapsed time and storage against agreed limits, including partial/failed attempts and reporting overhead. Document missing evidence, cap breaches or unattempted cases without inventing terminal counters or deleting evidence to continue.
- [ ] #5 Review the four-case report against acceptance criteria and record success, failure or inconclusive findings separately for convergence, velocity and coefficients. Document limitations and any proposed follow-up without automatically expanding scope or launching further work.
<!-- DOD:END -->
