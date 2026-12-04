---
id: TASK-33
title: Implement complete-group evaluation-balanced replay
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 06:13'
labels: []
milestone: m-5
dependencies:
  - TASK-30
references:
  - implementation_guide.md
ordinal: 33000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Section 6.4; DECISIONS.md D11 and D15.

Implement complete-evaluation replay using existing checked, published PersistedEvaluation evidence. Cell count and later ensemble size must not silently change an evaluation's influence. The user approved the admission, compatibility, FIFO eviction, with-replacement sampling, bookkeeping and restoration choices in the task clarification conversation.

A buffer belongs to one compatible experiment setup: fixed mesh, physical case/target, observation definitions/transforms, action mapping, reward settings and replay sampling settings. Different policy snapshots and exploration draws are allowed.

D11 sampling contracts are fixed. Capacity, warmup and batch size are explicit parameters; production calibration belongs to TASK-35 and is not a blocker for implementing TASK-33. No prioritized replay, performance-based eviction, age cutoffs or policy-lag rejection.

Scope boundaries: learner updates TASK-34; numerical calibration TASK-35; training-loop integration TASK-36; full atomic training checkpoints TASK-38; realization-indexed sampling TASK-55. TASK-33 supplies replay-only state export/restoration, not full checkpoint publication. Preserve existing guide contracts; passing software tests is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Admission accepts only checked, published PersistedEvaluation evidence with a complete eligible owned group; bare finalized records, failed/interrupted/incomplete evidence and duplicate evaluation IDs are rejected. Rejected admission leaves retained groups, ID history, counters and sampling state unchanged.
- [x] #2 Compatibility checks enforce one fixed experiment setup (mesh, case/target, observation definitions/transforms, action mapping, reward and sampling settings), while permitting different policy snapshots and exploration draws. Incompatible admission is rejected without mutation.
- [x] #3 Capacity counts complete retained evaluations. Overflow evicts the oldest admitted retained evaluation and all its cells together. Successfully admitted IDs remain recorded after eviction and restoration, preventing readmission within the same run/resume history.
- [x] #4 Each batch item independently samples with replacement: choose a retained evaluation uniformly, then choose a cell uniformly or with probability width/h. Both modes use unweighted sample loss semantics; analytical and seeded statistical tests on nonuniform cells detect double volume weighting. No adaptive priority is used.
- [x] #5 Owned learner-ready batches provide actor and critic observations, executed physical actions, terminal returns and evaluation/cell identities; repeated records and batches larger than the retained row count are supported, without exposing mutable buffer storage.
- [x] #6 Learning readiness requires currently retained eligible evaluations to reach the configured warmup threshold. Capacity, warmup and batch size are validated explicit parameters. Ages use successful admission steps; admission, eviction, sampling-call and sampled-row counters are defined and maintained, with a separate seeded replay generator.
- [x] #7 Versioned validated replay state export/restoration preserves retained groups and order, admitted-ID history, configuration/compatibility definitions, ages/counters and replay generator state. Round-trip tests reproduce subsequent samples and eviction behaviour; malformed or incompatible state is rejected.
- [x] #8 Coordinate-only storage preserves one record per cell per evaluation, including multi-realization evaluations, with no duplicate cell mass. Explicit evaluation/cell identities accommodate later realization-uniform sampling without implementing TASK-55 now.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests verify every acceptance criterion, including rejection without mutation, incompatible groups, eviction/readmission, warmup, ownership and restoration.
- [x] #2 Analytical expected-loss checks and reproducible statistical sampling checks cover equal evaluation mass, both cell sampling modes and double volume weighting on a nonuniform mesh.
- [x] #3 Relevant existing record, experiment and scripted-evaluation tests pass; exact commands and outcomes are recorded in implementation notes.
- [x] #4 Replay API/state documentation defines compatibility fields, age/counter conventions, warmup, with-replacement sampling, unweighted loss semantics and restoration requirements; test settings are not presented as production calibration.
- [x] #5 Implementation notes record agreed decisions and verification evidence; the final implementation plan matches delivered work and deferred task boundaries remain intact.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Re-read guide Section 6.4, D11/D15, and current records, experiment configuration and relevant tests. Specify the replay API, exact compatibility fields, batch schema, age/counter conventions and versioned state format using the approved choices; keep production numerical settings deferred to TASK-35.
2. Add focused tests using checked published evidence for eligible admission, incomplete/failed/interrupted/bare-record rejection, ownership, compatibility and duplicate IDs. Implement replay.py admission with complete validation before any buffer mutation.
3. Add tests and implement evaluation-count capacity, oldest-admitted whole-group eviction, persistent admitted-ID history, retained-count warmup and successful-admission-based ages/counters.
4. Add analytical and seeded statistical tests for evaluation-uniform, equal-cell and width/h sampling on nonuniform cells, including detection of double volume weighting. Implement independent with-replacement batches using a dedicated replay generator, with owned observations/actions/returns and record identities. Do not add loss weighting or priority.
5. Test coordinate-only multi-realization evidence for one row per cell and unchanged evaluation mass; preserve identities for later ensemble work without adding realization-indexed sampling.
6. Add round-trip and invalid-state tests; implement versioned validated replay-only state export/restoration preserving groups/order, compatibility/configuration, ID history, ages/counters and generator state. Verify identical next samples and next eviction after restoration.
7. Run focused replay tests and relevant existing record/configuration/scripted tests. Document API and state semantics, record commands/results and check criteria only against verification evidence. Leave learner, calibration, driver, full checkpoints and realization-indexed sampling to their owning tasks.

API detail: ReplayBuffer takes resolved replay settings and a dedicated seed. Bind compatibility on first checked admission using mesh faces/ID, case/target IDs, physics, observation definitions, action map and reward; replay settings belong to the buffer. State stores owned record snapshots and publication paths; restoration rechecks published files and snapshots and requires the original evidence. Use PCG64, successful-admission steps starting at 1, age = admissions minus admitted step, and exact admission/eviction/sample counters.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline: existing built package plus TASK25_RUN_SOLVER=build/task29-release/run_solver passed 151 record/experiment/scripted tests. Initial source-only run could not collect scripted tests because it lacked the compiled binding; corrected to built-package environment. First replay test failed on missing channel_rans.replay, then passed after admission/FIFO implementation. Published evidence is reloaded and compared before mutation; all retained state is owned.

Delivered python/channel_rans/replay.py (ReplayBuffer/ReplayBatch), tests/python/test_replay.py and docs/task-33-replay.md, with README link. Admission rechecks the complete published evidence and rejects without replay mutation. Compatibility binds exact mesh/case/target/physics/observations/action-map/reward definitions; replay settings are fixed independently. Policy versions, behavior snapshots and exploration draws may differ. FIFO evicts whole groups; admitted IDs survive eviction/resume. Coordinate-only multi-realization evidence retains exactly one row per cell. Dedicated PCG64 draws with replacement; no priorities or loss weights. Ages use successful admissions; all counters and readiness are explicit. Replay state contains owned record snapshots, original publication paths, full ID history, order/steps, settings/compatibility and generator cache; restoration checks original evidence and canonical JSON equality (including rejecting boolean-for-number substitutions). Full checkpoints and learner/calibration/driver/realization-indexed work remain deferred to TASK-34/35/36/38/55.

Verification commands and outcomes:
1. PYTHONPATH=python build/task-4-dev-venv/bin/python -m pytest tests/python/test_replay.py -q -> 61 passed. Covers AC1-3 rejection/compatibility/history; AC4 independent analytical losses 7.5 (cells) and 9.375 (volume), 100,000 seeded samples on widths [1/8,7/8], double-weighting detection; AC5 owned exact batch fields/repeats; AC6 configuration/readiness/ages/counters/separate randomness; AC7 state round-trip next samples/eviction and malformed/incompatible state; AC8 one-vs-three realization equal evaluation mass and unique coordinate rows.
2. Built test package prepared with mkdir -p build/task33-check/package; cp -r python/channel_rans build/task33-check/package/; cp build/task31-check/package/channel_rans/_channel_rans*.so build/task33-check/package/channel_rans/ (replay.py recopied after final edits). PYTHONPATH=$PWD/build/task33-check/package TASK25_RUN_SOLVER=$PWD/build/task29-release/run_solver build/task-4-dev-venv/bin/python -m pytest tests/python -q -> 462 passed. Includes record, storage-failure, experiment, scripted and failure regressions. One existing PyTorch CUDA-driver warning; computations/tests use CPU.
3. git diff --check -> clean.
Documentation reviewed for all compatibility fields, state prerequisites, age/counter conventions, readiness, unweighted loss semantics and scope boundaries. Numeric fixtures are software verification, not production calibration or physical-model validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented complete-evaluation balanced replay with checked publication admission, fixed compatibility, whole-group FIFO eviction, permanent ID history, owned with-replacement equal-cell/volume batches, readiness/counters and validated replay-only state restoration. Documented API and original-evidence restoration requirements. Verified 61 replay tests and all 462 Python tests; diff check clean. Learner updates, calibration, training-loop integration, full checkpoints and realization-indexed sampling remain out of scope.
<!-- SECTION:FINAL_SUMMARY:END -->
