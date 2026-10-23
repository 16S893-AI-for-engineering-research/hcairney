---
id: TASK-94
title: >-
  Diagnose integrated-stress Newton derivative failures in the TASK-90
  frozen-actor assessment
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-23 05:57'
updated_date: '2026-10-23 06:03'
labels: []
dependencies: []
references:
  - TASK-91
  - TASK-92
  - runs/task-90/stage2/w8-tanh-s7600111-integrated-stress-v1/report/report.md
documentation:
  - docs/integrated-stress-solver.md
type: task
ordinal: 96000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Purpose and authorization
Diagnose why the frozen w8-tanh-s7600111 actor stalls in eight integrated-stress cases before deciding whether to improve Newton derivatives or add a safer step. This is a self-contained handoff; no prior chat is needed. User approved diagnostic tooling, tests and a bounded diagnostic run on the eight failures plus two converged controls. Task creation itself does not launch work. No production solver change or new full assessment is approved.

## Existing evidence
Source assessment: runs/task-90/stage2/w8-tanh-s7600111-integrated-stress-v1 (report/report.md). It records 88/96 converged cases. Failures are case IDs 13, 36, 39, 57, 71, 78, 80, 91; directories use case-000013 etc. Every result reason is line-search trial limit exhausted with nonfinite=0, transport=0, decrease=25. Accepted steps shrink and merit plateaus. Final stress errors span about 1.37e-4 to 4.19e-2 and momentum errors 0.0279 to 9.06, far above 1e-9 and 1e-8 tolerances. The shared stopping reason does not establish a shared underlying cause. The older assessment recorded 0/96 convergence, but this task is not a formal cross-method comparison.

Each case request.json retains forcing, settings, initial velocity and actor identity. result.json retains the final accepted 64-cell velocity, associated coefficients, target/model stresses, residuals and scalar trace. This final accepted state is the origin of the failed line search: rejected trials do not replace it. Derivative matrices, directions and individual rejected-trial errors were NOT saved and must be recomputed. Earlier accepted velocity fields are not in the scalar trace; replaying full trajectories is out of scope.

Frozen actor: runs/task-90/stage1-v1/fits/w8-tanh-s7600111/actor.pt; selected.pt also exists. Requests record export_sha256 c8002489c7fb34b2b59b31fcca21c6fdc14c244bd1762633b8734cfecf7656a4 and selected_sha256 5c15ed4453b1316c160c11887ed311c7de116d037dd9a28cd01a52813b9aa317 (selected update 50000). Resolve the production loader and verify identities rather than assuming checkpoint and export formats are interchangeable.

## Numerical context
Read python/channel_rans/steady_solver.py and docs/integrated-stress-solver.md. Production unknowns are x=U/sqrt(G*h); q=(model_stress-target_stress)[:-1]/(G*h); phi=0.5*q dot q. Target stress is integrated from forcing and zero centreline stress. Original derivatives are forward differences with epsilon_k=1e-7*max(1,abs(x_k)), reevaluating the entire actor callback. Newton solves J*d=-q. Armijo uses phi_trial <= phi + 1e-4*alpha*(q dot J*d), alpha=1, halved over 25 trials through 2^-24. The predicted-descent check uses the same approximate J and is not an independent derivative check. Full production feature reconstruction and transport must be retained; feature shear is not momentum face shear. Smaller perturbations are not automatically more accurate; central differences are not ground truth, especially near nonsmooth behaviour.

## Agreed scope and boundaries
Deliver a reusable diagnostic command, focused tests, saved numerical evidence and a concise report. Compare forward and central derivatives at relative steps 1e-4, 1e-5, 1e-6, 1e-7, 1e-8. Use the eight final failure states plus two deterministically selected converged final states from the same assessment; record selection before diagnostics, without cherry-picking outcomes. Controls at roots are useful for derivative comparisons, not evidence about their earlier Newton trajectories; relative slope/error comparisons must handle near-zero residuals honestly.

Write to a new, task-specific sibling directory under runs/task-90/stage2, never inside or over the original assessment. Keep all source artifacts and actor weights unchanged. Reuse production callback and evaluate_transport; do not introduce a second physics implementation. Any small shared-code extraction must preserve existing behaviour and have regression evidence; no derivative-mode/default change in the production solver.

Diagnostic runs require explicit finite evaluation/callback, elapsed-time and output-storage limits, recorded before execution. Worker may choose conservative limits sufficient for this fixed scope and document them in the execution plan; no unlimited work or automatic budget escalation. Reproduction/hash/contract inconsistencies stop the affected investigation and require explanation, not silent substitution. No RL, training, new references, checkpoint reselection, additional actors, full solve replay, assessment retries, tolerance relaxation, trust-region implementation or new convergence claims. Follow-up solver experiments require separate user approval.

## Starting references and environment
Inspect python/channel_rans/snapshots.py, python/channel_rans/ensemble_assessment.py and scripts/run_task90_assess.py for the authoritative frozen-actor loading and residual-evaluation context. Relevant existing tests: tests/python/test_steady_solver.py, test_steady_solver_contract.py and test_direct_assessment.py. Prior work used /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python with the actual compiled core, and OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1; verify current environment rather than assuming it is unchanged. Related completed work: TASK-91 and TASK-92. Read task-execution instructions and record a current implementation plan when picking up this task.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A documented diagnostic command loads all eight specified failures and two deterministically selected converged controls, records selection and saved-state provenance, and performs only bounded residual/derivative/trial evaluations rather than new iterative solves.
- [ ] #2 Before derivative work, actor/input identities are verified and coefficients, target/model stress, stress residual and production momentum residual are reproduced at the saved velocity. Explicit justified comparison tolerances and measured discrepancies are recorded; mismatches or invalid inputs produce a clear stop without silently changing states, artifacts or tolerances.
- [ ] #3 The original forward-difference matrix, Newton direction, predicted slope and all 25 original backtracking trial outcomes are reconstructed at each failure state using recorded controls. Each trial records alpha, actual merit, Armijo threshold, actual/predicted change and rejection/error reason; non-reproduction of the historical failure is reported explicitly.
- [ ] #4 Forward and central matrices are compared at relative steps 1e-4 through 1e-8 using the same dimensionless variables and full production actor feedback. Outputs quantify matrix differences across methods/steps, singular values or equivalent conditioning evidence, linear solve residuals and direction sizes, with explicit handling of singular/nonfinite cases and near-zero denominators.
- [ ] #5 For each valid candidate Newton direction, direct residual probes measure predicted versus actual merit/residual change across recorded step sizes, including the original backtracking schedule. At least one independent directional derivative check does not simply reuse J*d as its reference. The report distinguishes truncation/cancellation sensitivity, possible nonsmoothness and near-singularity without treating central differences as exact truth.
- [ ] #6 A separate protected output directory contains machine-readable per-case diagnostics, compact arrays of matrices/directions, detailed trial records, resolved settings/budgets, actual work counts and provenance (input hashes, code revision/dirty state, environment and command). Existing output is not silently overwritten; budget exhaustion and partial results are explicit.
- [ ] #7 The completed bounded run and Markdown report account for all ten selected cases, including any blocked or inconclusive cases. The report answers whether states/failures reproduce, whether original derivatives are reliable, whether central-difference directions improve local decrease, and whether near-singularity/large steps better explain failures; recommends the next separately approved experiment with supporting evidence and limitations. No particular diagnosis or successful convergence is required.
- [ ] #8 Focused automated tests verify production residual/original-derivative parity, an independent known-derivative fixture, full callback feedback, input/actor immutability, identity/reproduction mismatch handling, singular/nonfinite matrices, near-root comparisons, budget limits and output protection. Relevant existing core-backed solver/callback/assessment regressions pass without weakening tests or changing production numerical behaviour.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record exact build/test/diagnostic commands, environment, finite budgets, test pass/fail/skip counts and diagnostic work/runtime/storage in task notes; actual compiled-core execution must not be replaced by skipped checks.
- [ ] #2 Link concrete evidence for every acceptance criterion, including the report and numerical output paths. Explain unresolved inconsistencies and limitations; do not mark blocked diagnostic execution complete merely because the tool exists.
- [ ] #3 Confirm source assessment and actor hashes are unchanged after execution; review code diffs and whitespace checks for unintended production solver, feature, tolerance or historical-artifact changes.
- [ ] #4 Document command usage, output schema/units, selection rule, reproduction tolerances, budget/error behaviour and how to reproduce the diagnostic report from retained inputs.
- [ ] #5 Final handoff summarizes the supported diagnosis or remaining ambiguity and the recommended next experiment, explicitly distinguishing local derivative evidence from full convergence, stability, uniqueness, physical validity or actor robustness. No follow-up solver work or assessment is launched without separate approval.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a standalone diagnostic module/command; reuse the production zero-update residual path (max_newton_updates=0, no iterative solves), production frozen callback and original Jacobian routine. Do not alter production numerical code. Test against independent derivatives and core-backed parity first.
2. Select failures 13,36,39,57,71,78,80,91 and the two lowest-ID converged cases (expected 0,1), before derivative evaluation. Verify requests against manifest/data and authoritative selected_actor loader; hash all source assessment files and actor artifacts before/after. Stop affected cases on identity, contract or reproduction discrepancy.
3. Record strict reproduction tolerances before evaluation: coefficients atol=2e-14 rtol=2e-13; stress arrays atol=2e-13*(G*h) rtol=2e-13; normalized momentum atol=2e-10 rtol=2e-12 (roundoff amplified by smallest cells). Record actual errors; never adjust tolerances after results.
4. Compare forward/central 1e-4..1e-8 matrices, SVD/solve evidence, all 25 original trial alphas for every valid direction, and independent central directional probes at normalized displacements 1e-4..1e-8. Save JSON and NPZ with explicit near-root denominator handling.
5. Bounded run in new sibling task94-derivatives-v1: hard limits 20000 production transport evaluations AND 20000 callbacks total, 600 seconds elapsed, 64 MiB output. Reserve work before calls, persist partial cases, never escalate or overwrite. External wall timeout 660 seconds. Selection, tolerances, budgets and provenance written before diagnostics.
6. Run focused and relevant core-backed regressions, retain exact commands/counts, generate concise report from saved diagnostics, verify immutable hashes and review diff. Read finalization guide before checking criteria or completing task.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline actual-core command: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_steady_solver.py tests/python/test_steady_solver_contract.py tests/python/test_direct_assessment.py -q: 220 passed, 0 skipped, 10.48s. First test-first diagnostic run failed on deliberately absent channel_rans.stress_diagnostics module; implemented slice then passed 5 tests in 2.56s. Production residual reuse is via max_newton_updates=0 (with possible root confirmation counted), not a second physics implementation; production files unchanged. Next command executes only the authorized ten-state local diagnostics with recorded finite defaults and external 660s timeout; output task94-derivatives-v1 is new/protected.
<!-- SECTION:NOTES:END -->
