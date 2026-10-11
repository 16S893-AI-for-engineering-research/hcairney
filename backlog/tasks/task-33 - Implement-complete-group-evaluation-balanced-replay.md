---
id: TASK-33
title: Implement complete-group evaluation-balanced replay
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 06:07'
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
- [ ] #1 Admission accepts only checked, published PersistedEvaluation evidence with a complete eligible owned group; bare finalized records, failed/interrupted/incomplete evidence and duplicate evaluation IDs are rejected. Rejected admission leaves retained groups, ID history, counters and sampling state unchanged.
- [ ] #2 Compatibility checks enforce one fixed experiment setup (mesh, case/target, observation definitions/transforms, action mapping, reward and sampling settings), while permitting different policy snapshots and exploration draws. Incompatible admission is rejected without mutation.
- [ ] #3 Capacity counts complete retained evaluations. Overflow evicts the oldest admitted retained evaluation and all its cells together. Successfully admitted IDs remain recorded after eviction and restoration, preventing readmission within the same run/resume history.
- [ ] #4 Each batch item independently samples with replacement: choose a retained evaluation uniformly, then choose a cell uniformly or with probability width/h. Both modes use unweighted sample loss semantics; analytical and seeded statistical tests on nonuniform cells detect double volume weighting. No adaptive priority is used.
- [ ] #5 Owned learner-ready batches provide actor and critic observations, executed physical actions, terminal returns and evaluation/cell identities; repeated records and batches larger than the retained row count are supported, without exposing mutable buffer storage.
- [ ] #6 Learning readiness requires currently retained eligible evaluations to reach the configured warmup threshold. Capacity, warmup and batch size are validated explicit parameters. Ages use successful admission steps; admission, eviction, sampling-call and sampled-row counters are defined and maintained, with a separate seeded replay generator.
- [ ] #7 Versioned validated replay state export/restoration preserves retained groups and order, admitted-ID history, configuration/compatibility definitions, ages/counters and replay generator state. Round-trip tests reproduce subsequent samples and eviction behaviour; malformed or incompatible state is rejected.
- [ ] #8 Coordinate-only storage preserves one record per cell per evaluation, including multi-realization evaluations, with no duplicate cell mass. Explicit evaluation/cell identities accommodate later realization-uniform sampling without implementing TASK-55 now.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests verify every acceptance criterion, including rejection without mutation, incompatible groups, eviction/readmission, warmup, ownership and restoration.
- [ ] #2 Analytical expected-loss checks and reproducible statistical sampling checks cover equal evaluation mass, both cell sampling modes and double volume weighting on a nonuniform mesh.
- [ ] #3 Relevant existing record, experiment and scripted-evaluation tests pass; exact commands and outcomes are recorded in implementation notes.
- [ ] #4 Replay API/state documentation defines compatibility fields, age/counter conventions, warmup, with-replacement sampling, unweighted loss semantics and restoration requirements; test settings are not presented as production calibration.
- [ ] #5 Implementation notes record agreed decisions and verification evidence; the final implementation plan matches delivered work and deferred task boundaries remain intact.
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
<!-- SECTION:NOTES:END -->
