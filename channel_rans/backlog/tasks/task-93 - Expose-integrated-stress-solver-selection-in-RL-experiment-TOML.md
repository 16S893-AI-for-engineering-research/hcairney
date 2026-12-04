---
id: TASK-93
title: Expose integrated-stress solver selection in RL experiment TOML
status: Done
assignee:
  - '@pi'
created_date: '2026-10-23 04:55'
updated_date: '2026-10-23 07:34'
labels: []
dependencies:
  - TASK-92
  - TASK-95
references:
  - TASK-91
  - python/channel_rans/training_config.py
  - python/channel_rans/run_scripted.py
  - python/channel_rans/train.py
  - >-
    configs/task-48-vandriest-initialization/original_best/task48-vandriest-initialization-original_best-s1.toml
  - TASK-95
documentation:
  - docs/integrated-stress-solver.md
type: feature
ordinal: 95000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need the TASK-91 direct steady solver in RL experiments, including the TASK-48 Van Driest-initialized state-dependent configuration. Current TOML resolution and training evidence assume the time-advancement solver. Deliver this after TASK-92 frozen-actor assessment integration, reusing small common solver/control/result contracts where appropriate rather than maintaining conflicting interpretations.

Include the TASK-95 selectable finite-difference scheme for the Newton update: RL experiment TOML must expose fd_scheme = "forward" or "central" and fd_relative_step in the integrated-stress solver section, using the authoritative solver defaults and validation. Omitted settings retain forward differences and fd_relative_step = 1e-7; selecting central alone must not silently change the step size. Central probes must preserve full callback feedback, honest failure handling and work accounting under unchanged explicit budgets. Provide a separate central example selecting fd_relative_step = 1e-8 without implying numerical or physical qualification.

Support both coordinate-only fixed-field actors and state-dependent callbacks, preserving production features, scaling, stencils, bounds, initialization and frozen weights within each solve. Solver choice must be consistent across training, performance checks and selection evaluations. Direct root convergence is not evidence of time-dependent stability or physical validity.

This task records future software work only, with no source implementation or experimental launch authorized by creation. Both integrations may be implemented and software-tested without experimental success. Before any direct-solver RL experiment, require separate user review of an approved frozen-actor assessment and explicit RL launch approval with finite controls/budgets. That review need not require all cases to converge. No automatic solver fallback, new reference generation, historical artifact changes or final-test access is in scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 RL TOML accepts an explicit solver method and method-specific numerical controls in a separate solver section. Both coordinate-only prescribed fields and state-dependent callbacks are supported. Omitting solver selection preserves existing behaviour and numerical defaults.
- [x] #2 All TASK-91 controls are configurable and fully resolved, with strict type/range validation and positive usable training work limits. Explicit old-method controls such as velocity_relaxation are rejected for integrated_stress rather than silently ignored. Required core compatibility-only settings are clearly distinguished from active direct controls.
- [x] #3 Solver method and resolved controls are retained in inspection, experiment/solver identities, saved configuration, provenance and checkpoint compatibility checks; incompatible resumes are rejected. New example TOMLs opt in without rewriting historical configurations or initialization packages.
- [x] #4 The selected method consistently governs training, performance-check and selection solves. Each invocation starts from the intended independent owned initial state with the production fixed-field or frozen callback interface; no learning, noise resampling or actor mutation occurs inside a solve.
- [x] #5 Direct success uses both stress and production-momentum tolerances plus final confirmation. Existing final actor/applied-coefficient equality and equilibrium feature reconstruction remain enforced before replay admission. Failed, interrupted or incomplete solves contribute no eligible replay samples or valid scores.
- [x] #6 Training evidence and work accounting retain direct status/reason, accepted-state fields, residuals, Newton updates, evaluations, callback calls and line-search counts. Time/step/interval diagnostics are explicitly not applicable; missing diagnostics remain unavailable rather than zero. Full and compact/checkpoint-only evidence paths preserve the same eligibility and failure semantics.
- [x] #7 Only exploratory training failures with statuses line_search_failure, stagnation, singular_system or budget_exhausted may enter the existing bounded resampling recovery mechanism. This is a fixed documented policy, not a user-configurable status whitelist. Invalid or unusable work limits fail before training, not through repeated budget-failure resampling.
- [x] #8 failed_descent, numerical_failure and internal_consistency_failure do not permit resampling initially. Invalid inputs, callback exceptions, nondeterministic coefficient confirmation and interruptions propagate or stop with honest evidence; they are not relabelled as recoverable convergence failures. No automatic tolerance/budget changes, retries with altered controls or fallback solver is used.
- [x] #9 Recovery honours explicitly configured consecutive/total caps; the supplied TASK-48 example retains its 3 consecutive and 12 total resample limits without changing historical defaults. Every failed solve consumes the attempted-solve allowance and retains reason/residual/work evidence. Performance checks and selection evaluations never replace a failed actor through resampling.
- [x] #10 Existing solver workflows, checkpoint behaviour and reporting remain compatible. Focused tests cover both actor modes, all evaluation paths, identities/resume rejection, successful replay admission, every direct failure class, missing diagnostics, recovery caps/work counts and both full and compact evidence paths.
- [x] #11 RL TOML exposes the TASK-95 fd_scheme (forward or central) and fd_relative_step through shared solver defaults/validation. Omission preserves forward and 1e-7; selecting central alone retains 1e-7. Invalid schemes and invalid step values are rejected before training. Both actor modes and training, performance-check and selection paths use the resolved settings.
- [x] #12 Resolved derivative scheme and step are retained in inspection, experiment/solver identities, saved configuration, provenance and checkpoint compatibility checks; incompatible resumes are rejected. Tests cover omitted/default and explicit forward compatibility, central routing in every solve path, full callback feedback, two-sided probe failures and partial-budget exhaustion, with honest evaluation/callback counts and unchanged recovery rules. Central differences use two probes per differentiated component without automatically increasing budgets or weakening convergence checks.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Document TOML usage, all active controls/defaults, rejected combinations, convergence semantics, recovery policy and launch-review prerequisite; provide a new opt-in example based on the requested Van Driest-initialized configuration.
- [x] #2 Record bounded synthetic and actual core-backed test commands, environment and pass/fail/skip counts, historical-path regressions and diff checks. Do not require or launch retained-actor training or assessment experiments to demonstrate software completion.
- [x] #3 Review all training/performance/selection and checkpoint/evidence consumers for old-solver assumptions; record that no fictitious timesteps, interval streaks or physical-time claims are introduced and that failed solves never enter replay.
- [x] #4 Handoff distinguishes implementation completion from numerical/physical qualification: direct-solver RL launches remain blocked on separate user review of frozen-actor assessment evidence and explicit launch approval, not on an invented all-cases-success gate. Preserve historical artifacts and record no experimental launch.
- [x] #5 Document TASK-95 forward/central TOML selection, unchanged forward/1e-7 defaults, and the doubled derivative-probe work for central differences. Supply a separate central-1e-8 opt-in example alongside the forward example, preserving historical configurations and explicit work/recovery caps (including the TASK-48 3 consecutive/12 total resample limits). No training or assessment launch is part of this update.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a shared resolved solver contract using TASK-91 defaults/validation; preserve omitted and explicit time-advancement identities. Reject inactive direct combinations and unusable training budgets.
2. Route the common training/performance/selection evaluator through the selected method with owned inputs; add direct-specific evidence and honest work/checkpoint accounting without invented time diagnostics. Preserve frozen callbacks, final equality and replay gating.
3. Test configuration, routing, failures/recovery, evidence and resume compatibility with bounded synthetic and core-backed checks; run historical regressions.
4. Document controls, recovery and launch-review restrictions; add separate forward and central-1e-8 TASK-48 examples without changing historical inputs. Record verification and remaining qualification limits.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented shared solver selection and authoritative direct controls, including usable RL work floors (N+3 forward / 2N+3 central; matching callback allowance for state actors), owned common-evaluator routing, a distinct direct feedback protocol/realization format, direct work/history/checkpoint accounting, fixed recovery statuses, and saved-inspection reconstruction without fallback. Added separate TASK-48 forward and central-1e-8 examples with unchanged 3/12 recovery caps. No retained-actor training/assessment experiment or reference-generation launch.
New bounded core-backed/synthetic tests currently pass for both actor modes and schemes, full/compact evidence, performance/paired checks, recovery caps, identities/resume, exceptions and partial central budgets. Broad regression: 584 passed, 111 skipped, 1 deselected (known unrelated historical example mismatch); final verification pending. Initial unrestricted broad run exposed existing test_shipped_configuration_and_default_cli_are_separate: historical TASK-90 central JSON specifies 1e-7, test expects 1e-8. Its config/test/solver/assessment sources are unchanged from HEAD (git diff --quiet verified); historical artifact not edited. Retained TASK-29 inputs absent; marked tests skip honestly.

Final objective verification: focused new suite 81 passed; final stationary broad regression 598 passed, 111 skipped, 1 deselected, one existing CPU-run CUDA-driver warning, 177.29 seconds. The one deselected historical TASK-90 configuration mismatch remains documented and unchanged. A preceding background rerun correctly rejected checkpoint source identity while files were being edited; stationary rerun passed. git diff --check and unchanged historical dependency-source checks passed. Commands, environment, counts, consumer review and acceptance-evidence mapping are recorded in docs/task-93-software-checks.md. Usage and launch restrictions are in docs/rl-integrated-stress-solver.md. All criteria verified with bounded synthetic/core-backed software checks; numerical/physical qualification and retained-actor experiment launch remain explicitly outside completion.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented opt-in integrated-stress RL TOML selection with shared forward/central controls, consistent training/performance/selection routing, distinct direct evidence/work accounting, bounded fixed-policy recovery and checkpoint compatibility. Added separate Van Driest forward and central-1e-8 examples, usage documentation and software-verification report. Verified 81 focused tests and final broad regression: 598 passed, 111 skipped, one known unrelated historical-config test deselected; diff checks clean. No training/assessment experiments launched; any RL launch still requires separate frozen-actor evidence review and explicit user approval.
<!-- SECTION:FINAL_SUMMARY:END -->
