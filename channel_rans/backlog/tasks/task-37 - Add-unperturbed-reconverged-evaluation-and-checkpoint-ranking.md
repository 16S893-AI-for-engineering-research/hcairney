---
id: TASK-37
title: Add unperturbed reconverged evaluation and checkpoint ranking
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-13 03:48'
labels: []
milestone: m-5
dependencies:
  - TASK-35
references:
  - implementation_guide.md
ordinal: 37000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 6.6; 6.8; actor-artifact/checkpoint boundary in Section 6.9.

Purpose: add operational noise-free policy evaluation, best-policy selection and a complete performance history to the existing training loop. Exploring behavior rewards and base-actor outputs on behavior-produced flows are not deployed-policy performance. A separate fresh steady solve under a frozen unperturbed actor measures that performance. Select with common training-case E_volume independently of training reward and replay weights.

User-approved rules:
- Cadence is an explicit configurable positive interval in completed training evaluations, after their associated learner updates, not actor optimizer steps. Evaluate the initial actor at boundary 0 and the final actor on normal completion. Reuse a scheduled result at the same final boundary rather than solve twice. Initial, periodic and final evaluations are all eligible for selection.
- No separate run-level selection-evaluation budget or cap. Selection solves do not consume the training collection cap. Existing per-solve convergence/work limits remain in force. Report selection attempts/work separately and combined total cost, including failures and unavailable work.
- Any valid strictly smaller E_volume replaces the best; an exactly equal score also replaces it, keeping the later actor. No tolerance or secondary metric influences ranking.
- Any selection failure stops training with a clear error and retained diagnostics, without promotion, retries or recovery. Final evaluation is required on normal completion only; do not launch it after training/evaluation/storage failure or interruption.
- Selection is measurement only: no exploration draws, replay admission/sampling or optimizer work.
- Preserve every scheduled evaluation result, not merely improvements, so both actual performance changes and best-so-far performance are inspectable. Keep latest evaluated policy and best evaluated policy distinct.
- Save actual evaluated actor weights, feature transformations, action map and compatibility/provenance metadata sufficient for safe reload and potential use as the starting policy of a future fresh training run. These actor-only artifacts are not resumable checkpoints. Fresh-run initialization/loading and full consistent checkpoints/exact resume belong to TASK-38; fresh-run replay, optimizers, counters and RNG streams are not restored from an actor-only artifact.

Scope: initial unforced coordinate-only training case using the existing shared evaluation/scoring path, target and saved unforced C=kappa baseline. No held-out data enters selection. Flow-dependent callbacks and forcing ensembles remain later-task work. Operational cadence is not inherited from TASK-35's offline every-16 calibration diagnostics; later compared configurations use a common declared cadence. Study sizes, training budgets and seed counts remain later study-design decisions, not blockers to this capability.

Dependency gate: TASK-35 must finish freezing initial learner/exploration settings before implementation begins. Preserve fixed solver, physical-fit and failure contracts. Tests establish software behavior, not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 An explicitly configured positive cadence schedules checks every N completed training evaluations after associated learner updates. Boundary-0 and normal-completion final actors are always evaluated and eligible for selection; a scheduled check at the same final boundary is reused without a duplicate solve. Cadence is not measured in actor steps or inherited silently from calibration.
- [x] #2 Each check freezes and persists the actual unperturbed actor, resets a fresh solver to the saved unforced C=kappa baseline, reconverges on the training case and reports E_volume, E_cells, E_volume_abs, E_cells_abs, stress diagnostics, bulk error, coefficient/action saturation and success/failure evidence through the shared physical evaluation/scoring path.
- [x] #3 Only finite valid reconverged training-case E_volume selects the best policy, independently of training reward/replay weights. Any strictly smaller score replaces the best; exact equality keeps the later actor. Initial and final checks use the same rule. No tolerance, secondary metric or held-out dataset affects selection.
- [x] #4 No separate run-level selection cap is imposed and selection solves do not consume the training collection cap. Existing per-solve limits remain enforced. Selection and training attempts/work, failed attempts and unavailable work are reported separately, with combined totals that do not fabricate missing work as zero.
- [x] #5 Any invalid, failed or incomplete selection evaluation, or evaluation/artifact/history persistence failure, stops training with a clear error and available diagnostics. No invalid result promotes a policy, no successful-only fallback or retry occurs, and no final evaluation is launched after failure/interruption. Preserve prior best policy and prior history without presenting them as successful run completion.
- [x] #6 Selection checks do not draw exploration noise, admit or sample replay, step optimizers, modify live actor/critic parameters or advance training counters. Behavior-flow base outputs remain separately labelled and cannot substitute for reconverged performance.
- [x] #7 An append-only machine-readable performance history retains every scheduled initial/periodic/final evaluation, including non-improvements and failures/incomplete checks where recording is possible. Records identify completed training boundary, actor version/artifact hash, phase, metrics or explicit unavailability, status/reason, solver work and promotion outcome. Best-so-far and latest evaluated references remain distinct and performance regressions are visible.
- [x] #8 Every evaluated actor is retained as an identifiable reloadable actor-only artifact with weights, model/feature/action-map schemas, physical input identities and boundary/version metadata. Best-policy and latest-policy references link to the corresponding evaluation evidence. Artifacts preserve raw/executed action parity on reload and are clearly labelled non-resumable; full training state and fresh-run loading support are deferred to TASK-38.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests cover cadence validation, boundary-0 checks, post-update scheduling, replay-warmup boundaries, cadence measured in completed evaluations rather than actor steps, mandatory final evaluation and final/scheduled deduplication.
- [x] #2 Ranking/history tests prove strict improvement and exact-tie replacement, rejection of worse/invalid/nonfinite/incomplete results, initial/final eligibility, independence from reward/replay weights, and retention of non-improving results with distinct latest/best references.
- [x] #3 Isolation and cost-accounting tests prove unchanged live parameters, RNG streams, replay and optimizer/training counters; selection does not reduce the training collection cap; existing per-solve limits, failure counts and honest missing-work accounting remain intact.
- [x] #4 Failure-injection tests cover solve rejection/exception/interruption, invalid scoring and actor/history/reference persistence failures; verify immediate stop, clear diagnostics, no promotion/retry/final-check-after-error, retained prior evidence and honest incomplete status.
- [x] #5 Actor-artifact tests verify actual saved weights, owned frozen storage, metadata/hash validation, safe reload and raw/executed action parity; demonstrate the artifacts cannot be represented as exact-resume checkpoints.
- [x] #6 A short real-solver integration check and relevant training/failure/snapshot/model/replay/learner/scripted/evidence regressions pass in a matched CPU-float64 binding/build environment. Exact commands, environment and results are recorded; checks are not claimed as physical validation or study evidence.
- [x] #7 Documentation and example configuration describe cadence, initial/final timing, exact ranking/ties, unbudgeted but accounted selection cost, full performance-history inspection, failure behaviour and actor-only versus TASK-38 resume/fresh-run boundaries. Implementation notes and plan match delivered behaviour; all acceptance/Done items remain unchecked until objective implementation evidence exists.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Delivered plan:
1. Confirm TASK-35 frozen settings and existing training/failure contracts; preserve legacy provisional/calibration runs.
2. Add explicit selection-integration-check configuration with positive completed-evaluation cadence, separate from unsupported full-checkpoint controls.
3. Use independently owned frozen actual actor weights with the existing shared evaluate/scoring/baseline-reset path; no exploration/replay/optimizer access.
4. Retain every result/failure in append-only performance history; rank finite valid E_volume exactly, including later exact ties; publish exclusive latest/best reference generations requiring a matching fsynced success record.
5. Save/reload actor-only artifacts with schemas, transforms/action map, weights, hashes and physical/input/boundary identities. Full checkpoints, exact resume and fresh-run loading remain TASK-38.
6. Integrate boundary-0, post-update periodic and normal-final checks with same-boundary reuse; account uncapped selection and training work separately and combined, retaining missing-work/failure counts.
7. Test real-solver scheduling/reload/isolation and injected initial/periodic/final failure paths plus training/storage failures; run regressions and document example/settings and handoff.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Sequencing updated by user approval: TASK-34 -> TASK-36 (loop with provisional settings) -> TASK-35 (calibration and freeze) -> TASK-37. Loop availability remains a transitive dependency.

Planning-only update approved by the user: configurable completed-training-evaluation cadence; mandatory initial and normal-completion final checks with same-boundary deduplication; no separate selection budget, but separate/combined cost reporting and existing per-solve limits; exact E_volume ranking with later actor winning exact ties; stop on failure; measurement-only isolation; full performance history including non-improvements; reloadable actor-only artifacts with resume and fresh-run loading deferred to TASK-38. Replaced acceptance criteria, added Definition of Done and implementation plan. Operational decisions in this task are resolved; removed decision-needed label. TASK-37 remains To Do, dependent on completion of TASK-35, with every checklist item unchecked. No source edits, implementation tests or runs performed for this update. Existing unrelated working-tree changes were left untouched.

Implemented explicit selection-integration-check cadence, isolated FrozenActor-based selection, actual actor-only artifacts with safe tensor-only reload/compatibility checks, exact E_volume ranking, append-only performance history and exclusive reference generations requiring a successful history commit. Initial/periodic/final checks share evaluate/scoring and baseline reset; no exploration/replay/optimizer access. Separate unlimited selection work plus combined returned/unavailable/failure accounting. Existing provisional/calibration inputs remain unchanged. Baseline training suite passed (23); initial ranking test failed on missing API, then focused training/failure/selection tests passed (72). Expanded selection suite passed 35 after fixing nonfinite failure logging. Real frozen-settings example completed 9 training + 4 selection solves (0/4/8/9), 2 actor/16 critic steps, 146 accepted steps/1549 nonlinear iterations; this is software evidence only.

Final objective verification (CPU float64; Python 3.11.15, NumPy 2.4.6, Torch 2.14.1+cu130; existing Release C++17 binding, no fast math; OMP/MKL/OPENBLAS=1): PYTHONPATH=$PWD/build/task34-check/package TASK25_RUN_SOLVER=$PWD/build/task34-check/run_solver /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python -q: 729 passed in 484.16s. ctest --test-dir build/task34-check --output-on-failure: 29/29 passed in 4.70s. Added six further selection checks after full suite; final test_selection.py: 41 passed in 16.43s. Relevant training/failure/snapshot/model/replay/learner/scripted/evidence regressions: 393 passed in 55.14s (before last two selection-only checks). Existing CPU-autograd CUDA-driver warning only. No production source changed after full suite. Exact commands/environment/limits documented in docs/task-37-selection.md; logs/dry-run/real output retained in runs/task-37/checks-v1 and actual actor/history/solver evidence in runs/task-37/integration-check. git diff --check passed.

Acceptance evidence: AC1/DoD1 scheduling tests cover explicit invalid/missing cadence, 0/everyN/final/reuse, warmup, post-update versions and 6 actor steps over 3 boundaries; real frozen-settings example checks 0/4/8/9. AC2 shared real-solver tests verify baseline reset, four metrics, bulk/balance/saturation and saved actor parity. AC3/DoD2 ranking tests demonstrate exact nextafter improvement/worse distinctions, later ties, non-improving retention/distinct latest-best, and unchanged scores under local vs global cells reward and cells vs volume replay. AC4/DoD3 costs prove selection does not consume the training cap; real exhausted solver limits count returned failure, exceptions/interruption count unavailable work, exact noise/RNG/replay/update results remain unchanged. AC5/DoD4 injected solve rejection/exception/interruption, NaN/incomplete, actor/history/reference failure at 0/2/3 stop without promotion/retry/final fallback; training solve/storage failure does not launch final checks. AC6 isolation comparison proves unchanged global RNG, exploration states, replay generator/counters/arrays and optimizer results. AC7 history/reference tests retain regressions, tie/improvement and failed/incomplete records; orphan reference generations require history commit and cannot substitute for completion. AC8/DoD5 artifact checks verify actual nonbaseline saved weights, frozen ownership, schema/purpose/nonfinite rejection, hashes, compatibility and raw/executed parity; resume loader rejects actor-only schema. DoD6 full software/regression/CTest and short real run passed, without scientific-validation/study claims. DoD7 docs/README/guide and explicit frozen-settings example updated; example settings mechanically verified identical to frozen settings except run ID/seeds. TASK-38 was not started.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Delivered noise-free reconverged training-case selection with explicit completed-evaluation cadence, mandatory initial/final timing and deduplication, exact E_volume ranking/later ties, append-only full performance history, separate latest/best evidence and reloadable non-resumable actor artifacts. Selection is isolated from learning/exploration/replay, uncapped independently of training collection, honestly cost-accounted, and stops on any solve/scoring/persistence failure. Added frozen-settings software example and documentation; TASK-38 checkpoint/resume/fresh-run support remains deferred. Verified 729 full Python checks, 41 final selection checks (including six added after the full run), 393 relevant regressions, 29/29 CTest checks, git diff --check and a real 9-training/4-selection example. Exact commands/environment/evidence and per-criterion mapping are recorded in notes and docs/task-37-selection.md. Software verification only, not physical validation or study evidence.
<!-- SECTION:FINAL_SUMMARY:END -->
