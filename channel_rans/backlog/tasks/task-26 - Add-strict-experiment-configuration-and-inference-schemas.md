---
id: TASK-26
title: Add strict experiment configuration and inference schemas
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 22:10'
labels: []
milestone: m-4
dependencies:
  - TASK-3
  - TASK-23
references:
  - implementation_guide.md
ordinal: 26000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.1; 6.1; 6.7.

Define the strict Python experiment configuration and coordinate inference contracts, without implementing training. Future critic variants must not overload actor inputs or hide settings in code defaults.

User-approved starting decisions: actor and critic independently select y_plus, y_over_h, or both. Apply log1p to the selected y_plus input; y_over_h is initially untransformed. The initial example selects log1p(y_plus) alone for both networks. Support explicitly incomplete configurations, but never treat them as runnable. Require separate explicit seeds for network initialization, parameter-space exploration and replay sampling.

D8: the initial transform is chosen; no additional scaling is implicit. Any proposed additional fixed scale needs measured-range evidence and user approval. D15: unset learner settings remain explicitly unresolved; production calibration belongs to later tasks.

Scope guard: update the guide and D8 to reflect the approved coordinate choices while preserving other contracts and this milestone gate. Action-map implementation and baseline initialization remain in TASK-27, record ownership in TASK-28, evaluation lifecycle in TASK-29, and networks/replay/learning/calibration in later tasks. Add focused tests; passing tests is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Experiment schema covers target, observations, action map, reward, evaluation, exploration, replay, learner, checkpoint and independent seeds with versioned IDs.
- [x] #2 Actor and critic coordinate builders are distinct and independently support y_plus only, y_over_h only, or both with explicit feature ordering. Target velocities, target errors and reference coefficients are excluded from inference inputs and leakage tests verify this.
- [x] #3 Unknown fields, unsupported versions or modes, invalid/nonfinite values, and inconsistent schema, case, mesh or target identities/hashes are rejected with clear errors, reusing existing identity rules where available.
- [x] #4 Transforms and feature selections are versioned and serializable; save/load reproduces feature ordering and values. Selected y_plus uses log1p; y_over_h is initially untransformed. No running normalization or implicit additional scaling is introduced; additional fixed scaling requires measured-range evidence and approval.
- [x] #5 Explicitly incomplete configurations can be loaded and inspected. Dry-run reports resolved settings, lists unresolved required choices and marks such configurations not runnable. Runnable validation rejects unresolved required choices without inserting proposed network or learner defaults; dry-run performs no solve, training or output-artifact creation.
- [x] #6 Network initialization, parameter-space exploration and replay sampling have separate explicitly supplied seed fields; no hidden seed defaults or automatic master-seed derivation are used. Missing required seeds remain unresolved and prevent runnable validation.
- [x] #7 An initial example explicitly selects log1p(y_plus) alone for both actor and critic and marks uncalibrated required learner settings unresolved. Schema documentation, implementation_guide.md Section 6.1 and DECISIONS.md D8 consistently describe the approved selectable inputs and revised starting example.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests pass for configuration validation, all actor/critic coordinate selections, transform save/load consistency, leakage prevention, identity mismatches, explicit seeds and incomplete-configuration/dry-run behaviour.
- [x] #2 Relevant existing Python tests pass, and implementation notes record the commands and results; no claim of physical-model validation is made.
- [x] #3 Schema reference and example configuration document supported fields, versions, feature ordering/transforms, seed roles, unresolved-value representation and the distinction between inspection and runnable validation.
- [x] #4 implementation_guide.md and DECISIONS.md are reconciled with the approved decisions; no production learner settings are calibrated or silently adopted in this task.
- [x] #5 Implementation notes record remaining unresolved choices and deferred work; the implementation plan matches the delivered scope and acceptance criteria are checked only against recorded verification evidence.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse TASK-21 target projection and canonical mesh hashes; define strict versioned experiment groups and explicit null unresolved values, without downstream implementation.
2. Test first, then implement JSON loading/serialization, identity compatibility, explicit independent seeds, inspection/runnable validation and separate coordinate-only actor/critic builders.
3. Add an inspection-only CLI reporting resolved settings, unresolved paths and measured coordinate ranges without writes or solves.
4. Publish the initial log1p(y_plus)-only example and schema reference; reconcile guide Section 6.1 and D8.
5. Run focused and existing Python tests, record limits/deferred choices, and finalize against verification evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented strict versioned configuration, null unresolved choices, separate actor/critic coordinate builders, canonical case/mesh hashes and TASK-21 projection validation. Test-first coordinate API red/green recorded; focused tests currently pass. Solver settings and initialization remain content-addressed references resolved by the later lifecycle; no action mapping, records, networks, replay or training implementation. Initial baseline rewards tests: 9 passed. Environment discovery: default Python lacks pytest; task25 venv lacks torch; old task4 editable install redirects to a stale extension. Full suite passed with a temporary source package plus existing TASK-25 Release extension and task4 dependency path: 166 passed (one existing CUDA-driver warning). No production settings calibrated.

Final verification:
- PYTHONPATH=python build/task25-venv/bin/python -m pytest tests/python/test_experiment.py tests/python/test_rewards.py -q: 82 passed (73 focused schema/input tests plus 9 existing reward tests). Covers all versioned groups, unknown/missing/duplicate fields, modes and values, coordinate selections/orders, parity, leakage, valid-hash case/physics/mesh mismatches, independent seed fields, nulls, and complete/incomplete/invalid dry-run exit and no-write behavior.
- Full tests/python suite with existing TASK-25 Debug and Release extensions: 168 passed each; one pre-existing CUDA-driver warning each. Reproduction: for mode in Debug Release; do stage=$(mktemp -d /tmp/channel-task26.XXXXXX); cp -r python/channel_rans "$stage/"; cp build/task25-python-${mode}/_channel_rans*.so "$stage/channel_rans/"; PYTHONPATH="$stage:$PWD/build/task-4-dev-venv/lib/python3.11/site-packages" TASK25_RUN_SOLVER="$PWD/build/task25-core-${mode}/run_solver" build/task25-venv/bin/python -m pytest tests/python -q; done. Staging avoids the old task4 editable import redirect; task25 supplies current pytest/NumPy and the task4 path supplies torch. Earlier wrong-environment attempts failed collection or loaded the old extension, not a code regression.
- PYTHONPATH=python RUN_SOLVER="$PWD/build/task25-core-Release/run_solver" build/task25-venv/bin/python -m pytest tests/test_physical_target.py tests/test_baselines.py tests/test_action_sensitivity.py -q: 18 passed, 9 subtests passed.
- git diff --check: passed.
- Explicit example inspection verified both builders select y_plus/log1p only; 30 required choices remain unresolved; all network and learner settings except the fixed terminal mode are null; solver-settings and initialization hashes match the recorded TASK-22 package. Confirmed inspection imports neither the compiled extension nor torch. Measured transformed N64 centre range is [0.49792738050142166, 6.28949362310811] for both builders; no scale added.
- Manually reconciled schema tables and example with implementation_guide.md Sections 5.1/6.1, the D8 table entry, DECISIONS.md D8 and README usage. Preserved state-only decisions and milestone gates.

Acceptance evidence: AC1/3 are exercised by complete/incomplete parsing and per-group rejection tests; AC2/4 by all independent feature selections, analytical transform expectations, owned serialization and leakage tests; AC5/6 by inspection/CLI/runnable/seed tests; AC7 by example assertions and documentation review. DoD1/2 use the recorded test runs; DoD3/4 use the schema/reference and reconciled decisions; DoD5 uses this scope/verification record and the delivered plan.

Remaining explicit choices: target projection/ID, TASK-27 kink convention, reward scope, exploration sigma, replay sampling/capacity/warmup/batch size, all network/optimizer/learner settings, checkpoint directory/interval and all three seeds. Solver settings and fixed initialization are hash references, not resolved by inspection; artifact integrity/compatibility validation stays with later lifecycle work. Action map/baseline implementation is TASK-27, record ownership TASK-28, lifecycle TASK-29; networks/snapshots/replay/learning/calibration/checkpoints/state-only/forcing stay deferred. These are software checks, not physical-model validation; no production learner calibration or defaults were adopted.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
created: 2026-10-10 21:34
---
User-approved starting decisions from design discussion:
- Support coordinate input choices y_plus only, y_over_h only, or both; actor and critic select independently using distinct builders.
- Initial example uses log1p(y_plus) alone for both actor and critic. This changes the guide's current two-coordinate starting example; reconcile implementation_guide.md Section 6.1 and DECISIONS.md D8 during implementation. No automatic additional scaling; any proposed fixed scale requires measured-range evidence and approval.
- Support explicitly incomplete configurations. Dry-run reports unresolved choices and marks them not runnable; execution rejects missing required settings. Do not silently insert proposed learner defaults.
- Require separate explicit seeds for network initialization, parameter-space exploration, and replay sampling; forcing seeds belong to later forcing support.
This discussion records starting decisions only; implementation has not begun.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented strict versioned Python experiment configuration, explicit unresolved settings and independent seeds, owned JSON serialization, target/case/mesh identity checks, separate selectable coordinate builders and side-effect-free dry-run inspection. Added the intentionally incomplete log1p(y_plus)-only example and schema documentation, and reconciled the guide/D8. Verified 82 focused+reward tests, 168 full Python tests in each Debug/Release environment, and 18 related tests plus 9 subtests. Training and production calibration remain deferred; no physical-model validation claim.
<!-- SECTION:FINAL_SUMMARY:END -->
