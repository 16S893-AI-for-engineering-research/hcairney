---
id: TASK-92
title: Add configurable integrated-stress solves to TASK-90 actor assessments
status: Done
assignee:
  - '@pi'
created_date: '2026-10-23 04:55'
updated_date: '2026-10-23 05:17'
labels: []
dependencies:
  - TASK-91
references:
  - TASK-90
  - python/channel_rans/ensemble_assessment.py
  - scripts/run_task90_assess.py
documentation:
  - docs/integrated-stress-solver.md
  - docs/task-90-stage2.md
  - docs/task-92-direct-assessment.md
type: feature
ordinal: 94000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-91 provides a direct steady solver, but TASK-90 assessment execution and reporting assume timestep advancement. Expose the new method first on frozen pretrained actors so convergence, failures and cost can be reviewed before direct-solver RL experiments. This is the first of two integrations; the later RL task depends on this software delivery, not on experimental success.

Preserve the frozen stage-1 exports, all 96 training cases, matching analytic Van Driest references and fresh owned copies of the same saved unforced Van Driest initial profile. Actor fitting and checkpoint selection are unchanged. The user explicitly deferred cross-solver comparisons: same-method actor comparisons remain supported, but mixed-method comparison inputs must be rejected. Direct convergence establishes equation balance, not time-dependent stability, uniqueness or physical validity.

Creation records future implementation only. No experimental launch, actor selection, new reference generation, final-test access or source edits are authorized by task creation. Experimental controls and budgets require separate inspection, review and launch approval.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A new versioned assessment JSON selects integrated_stress and exposes every TASK-91 numerical control without Python edits; existing assessment configurations and default behaviour retain their meaning. Validation separates protected case/physics/mesh/reference/initialization constraints from configurable numerical controls and resource limits.
- [x] #2 Resolved controls explicitly include stress_tolerance, momentum_tolerance, fd_relative_step, armijo_coefficient, backtracking_factor, max_line_search_trials, relative_update_tolerance, max_newton_updates, max_evaluations and max_callback_calls. Invalid types/ranges and inappropriate zero assessment work limits are rejected. There is one authoritative direct callback limit; the old 100000 limit and TASK-91 default 10000 are not silently interchanged.
- [x] #3 Inspection and retained launch evidence include the method and all resolved controls; changing any control invalidates approval. Core timestep/termination settings required by the transport API are labelled compatibility-only for direct solves, with no claim that they govern convergence. Direct controls and worker/total time/storage limits remain distinct.
- [x] #4 Each selected frozen actor is assessed on all 96 unchanged cases with independent owned initial-state copies, production feature/scaling/stencil inference and unchanged forcing/reference identities. No actor mutation, resampling, fallback, external retry, checkpoint reselection or additional reference solve occurs.
- [x] #5 Reference reconciliation verifies the same physical problem and reference identities while explicitly permitting a different numerical method. Direct success requires its stress and production-momentum tolerances plus final confirmation; no sustained timestep convergence is fabricated.
- [x] #6 Results, histories and reports preserve direct status/reason, associated accepted velocity/coefficients, stress and momentum errors, update/evaluation/callback/line-search counts and scalar trace. Time-advancement diagnostics are not applicable, not invented zeros; missing failure-state coefficients/diagnostics are handled honestly. Feature summaries label derivative probes and rejected trials as solver evaluations.
- [x] #7 Ordinary convergence failures and existing safe worker timeouts are retained and assessment continues to the next case; consistency, callback/input-contract and unsafe/software failures pause under an explicit documented classification. All remaining cases are accounted for; no silent omissions or complete-ensemble scores for incomplete assessments.
- [x] #8 Existing protected outputs, source/input identity checks, finite work/time/storage limits, fitting/validation/all-case summaries and the agreed velocity/coefficient figures remain supported. Historical assessment reports remain readable; convergence and work checks use the recorded method/protocol rather than assuming the current global protocol.
- [x] #9 Actor comparisons require matching solver method, resolved numerical controls and other required assessment identities. Mixed-solver inputs are rejected clearly; no cross-solver comparison tables, plots, rankings or pooling are introduced. Each assessment still compares with its matching analytic references.
- [x] #10 Bounded synthetic and core-backed tests cover solver routing, validation, approval invalidation, independent starts, frozen actors, success/failure/missing-data accounting, trace/work reporting, historical compatibility and mixed-method rejection. No retained-actor experimental assessment is needed to complete software delivery.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Document the new JSON configuration and inspect/approve/launch/report workflow, all control meanings, compatibility-only settings and same-method comparison restriction. Example defaults are explicitly unqualified starting controls, not launch approval.
- [x] #2 Record exact test commands/environment/pass-fail-skip counts; actual core-backed checks must not be represented by unavailable-extension skips. Review historical-path regressions and repository diff checks.
- [x] #3 Retain a handoff distinguishing software delivery from later actor assessment and physical qualification, including separately reviewable numerical and resource budgets. No experimental launch or historical artifact modification is claimed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a versioned assessment protocol with protected identities, configurable direct controls and separate resource limits; preserve v1. Test validation and approval binding first.
2. Route frozen workers to the direct solver and retain method-specific results, traces, missing diagnostics and explicit failure classification.
3. Make reporting and comparisons use recorded protocols; preserve historical reports and reject mixed methods/controls.
4. Add bounded synthetic and real-core integration checks, including owned starts/frozen inference and failure accounting.
5. Document JSON controls and inspect/approve/launch/report commands, run regressions and diff checks, and record software-only handoff.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented v2 integrated-stress JSON resolution with all TASK-91 controls and separate positive resource budgets, protected case/reference/initialization fields and unchanged v1 defaults. Direct workers now retain solver-specific results and scalar traces; reports use recorded protocols, preserve null diagnostics, and reject mixed-method/control comparisons. Added docs/task-92-direct-assessment.md with separate inspect/review/approve/launch/report commands; no experimental launch.
Test-first evidence: baseline test_ensemble_assessment.py was 25 passed. New configuration tests initially failed on intentionally missing resolve_protocol/DIRECT_PROTOCOL; after implementation and expanded real-core/synthetic coverage, focused tests are 79 passed, 0 failed/skipped. Actual core-backed four-cell synthetic frozen actors exercise routing, independent starts, confirmation, result/history retention and unchanged weights. Numerical failures returned safely by TASK-91 continue; identity failures, exceptions, nonfinite retained states and software failures pause, documented explicitly.

FINAL SOFTWARE VERIFICATION
Environment: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python; Python 3.11.15, NumPy 2.4.6, PyTorch 2.14.1+cu130, pytest 9.1.1; Linux x86_64/glibc 2.28. CPU synthetic actors; actual loaded core /home/hcairney/miniforge3/envs/channel-rans-dev/lib/python3.11/site-packages/channel_rans/_channel_rans.cpython-311-x86_64-linux-gnu.so. Core/C++ sources were not changed or rebuilt.
Final broad command: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 TASK25_RUN_SOLVER="$PWD/build/python/cp311-cp311-linux_x86_64/Release/run_solver" /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_direct_assessment.py tests/python/test_ensemble_assessment.py tests/python/test_ensemble_pretrain.py tests/python/test_coupled_assessment.py tests/python/test_stencil_coupled_assessment.py tests/python/test_steady_solver.py tests/python/test_steady_solver_contract.py tests/python/test_binding_contract.py tests/python/test_flow_callback.py tests/python/test_callback_spike.py tests/python/test_forced_solver.py tests/python/test_solver.py -q
Result: 404 passed, 0 failed, 12 skipped, one CUDA-driver initialization warning, 29.29s. Tests execute on CPU; warning did not affect results. Skip reasons confirmed using the same suite with -q -rs: all 12 are pre-existing missing retained TASK-76/TASK-78 study inputs (including TASK-43 range); none are unavailable-extension skips. No reviewed artifacts were regenerated to remove skips.
Focused documented command: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_direct_assessment.py tests/python/test_ensemble_assessment.py tests/python/test_steady_solver.py tests/python/test_steady_solver_contract.py -q
Result: 245 passed, 0 failed, 0 skipped, 20.76s. New test_direct_assessment.py contributes 61 tests. Final broad rerun also passed after the historical-initialization description check was added.
Additional checks passed: python -m compileall -q python/channel_rans/ensemble_assessment.py scripts/run_task90_assess.py scripts/report_task90_assess.py scripts/compare_task90_assess.py tests/python/test_direct_assessment.py; runner --help; git diff --check; git diff --no-index --check /dev/null for the three new files (ordinary exit 1 accepted only with no diagnostics).
Acceptance evidence: AC1-3 versioned JSON roundtrip/default separation, invalid controls/resources/protected fields, all-control approval invalidation and read-only inspection with 96 synthetic reference identities. AC4-5 real-core frozen production inference and independent discrete-root expectations, owned starts across two worker cases and 96-request synthetic no-retry accounting, reference reconciliation and dual tolerance/fresh-confirmation checks. AC6-7 result/history equality, all work counters, null missing coefficients and feature diagnostics without replacement inference, ordinary-failure continuation, timeout/software pause/remaining-case coverage, contract-error propagation and explicit status mapping. AC8 historical v1 reports/metrics/comparisons continue after current global stage1/DNS/termination changes; archived-input/overwrite protections and figures covered by unchanged regression tests; new direct report exports only successful case IDs. AC9 same-method comparison succeeds, mixed method and changed controls fail before output creation. AC10 bounded real-core and synthetic coverage above; existing tests were not edited or loosened.
Handoff: configs/task90-stage2-integrated-stress-v2.json is an unqualified starting configuration; docs/task-92-direct-assessment.md documents all controls, separately reviewable resource budgets and exact inspect/review/approve/launch/report commands. Direct scalar history is available on solver return, not streamed during the solve; killed workers can lack final counters/history and are reported honestly. No retained actor was selected or assessed, no experimental launch/reference generation/final-test access/RL integration occurred, and no historical artifact was modified. Software delivery is not actor robustness, stability, uniqueness or physical qualification.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented opt-in versioned integrated-stress frozen-actor assessments with explicit resolved controls, separate resource budgets and approval binding; method-aware routing, results/traces, honest failure/missing-data accounting, historical reporting and strict same-method comparisons. New launch guide: docs/task-92-direct-assessment.md; starting JSON: configs/task90-stage2-integrated-stress-v2.json. Verification: 404 passed, 12 existing missing-retained-input skips; focused direct/assessment/core checks 245 passed with zero skips. No retained-actor experiment, reference generation, RL integration or historical-artifact modification performed. Numerical settings/resource budgets and each future actor launch still require separate review and approval.
<!-- SECTION:FINAL_SUMMARY:END -->
