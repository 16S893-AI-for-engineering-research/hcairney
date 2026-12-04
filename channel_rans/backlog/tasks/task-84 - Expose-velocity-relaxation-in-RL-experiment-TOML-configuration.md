---
id: TASK-84
title: Expose velocity relaxation in RL experiment TOML configuration
status: Done
assignee:
  - '@pi'
created_date: '2026-10-19 03:18'
updated_date: '2026-10-19 03:32'
labels: []
dependencies: []
references:
  - TASK-82
  - TASK-75
  - python/channel_rans/training_config.py
  - python/channel_rans/train.py
  - python/channel_rans/scripted.py
  - python/channel_rans/state_protocol.py
  - python/channel_rans/experiment.py
  - python/channel_rans/records.py
  - python/channel_rans/checkpoint.py
documentation:
  - docs/training-toml.md
  - docs/task-82-results.md
type: feature
ordinal: 83000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-82 found that velocity relaxation 0.5 allowed all four declared N64 stencil-actor cases to converge with zero rejected steps, including production starts that failed at 0.7 in TASK-79. This motivates an explicit experiment setting, not a claim of general robustness during RL. The solver already supports the setting, but RL TOML loading, state-dependent protocol checks and recorded input identities currently fix it to 0.7.

Agreed interface: optional [numerics] velocity_relaxation, default 0.7. Expose only this numerical control, consistently for training, performance checks and paired actor-update checks, in coordinate-only and state-only experiments. Preserve retained baseline/reference files and saved initialization; do not regenerate the baseline for the selected relaxation.

Authorization: task creation and researched planning only. In Progress denotes planning, not implementation approval. No source edits, experimental solves or RL launches are authorized. Return for explicit implementation approval. Historical TASK-79/80/82 results and sweep evidence must remain unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 TOML accepts optional [numerics] velocity_relaxation; omission and explicit 0.7 preserve existing effective numerical behaviour. Only this numerical field is exposed; unknown tables/keys remain errors.
- [x] #2 The setting accepts finite real numbers satisfying 0 < value <= 1, including integer 1, and rejects booleans, strings, zero, negatives, values above 1, NaN and infinities before run output or solves.
- [x] #3 The selected value reaches actual solver settings in coordinate-only and state-only training, initial/periodic/final performance checks and enabled paired actor-update checks. No other numerical controls, saved initialization or training budgets change.
- [x] #4 State-dependent protocol validation supports the selected relaxation without weakening checks on remaining controls. Records distinguish nondefault controls from the unchanged TASK-45 protocol; experiment, collection and evidence readers agree on the effective protocol.
- [x] #5 Dry-run/inspection and retained run evidence expose the effective relaxation and numerical settings identity, distinguishing reviewed source-file identities from effective settings. Submitted TOML and resolved settings remain reproducible; inspection performs no solves and creates no run output.
- [x] #6 Same-run resume rejects a changed effective relaxation and accepts unchanged compatible settings. Existing omitted/default TOML, legacy JSON inputs, retained records and compatible historical checkpoints remain supported without rewriting them.
- [x] #7 Retained case numerical files, reference/initialization evidence and historical experimental outputs remain unchanged; no generated replacement inputs are required merely to inspect a configuration.
- [x] #8 Bounded software tests cover validation, omitted/default parity, explicit 0.5 propagation through all solve paths, unchanged other controls, protocol/evidence round trips and restart compatibility. Tests use fixtures or controlled doubles rather than launching experiments.
- [x] #9 The TOML guide documents the field, range, default, consistent solve scope, unchanged saved initialization and restart restrictions, with a valid 0.5 example. Explain the limited TASK-82 motivation without claiming RL qualification or general stability.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Review current configuration, solver-loading, protocol, record, evaluation and checkpoint paths before implementation; record approval and any material plan changes in this task.
- [x] #2 Record focused test commands/results, relevant compatibility checks and diff checks; distinguish software evidence from scientific validation. No experimental or RL launch is used as an unapproved test.
- [x] #3 Verify historical/reference files remain unchanged and review default/legacy compatibility against retained examples or fixtures.
- [x] #4 Present implementation summary, evidence, limitations and any unresolved issues for user review; no follow-up experiments are automatically launched.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Planning-only research completed during the conversation: training_config.resolve rejects numerical overrides and reloads the retained numerical file; TrainingRun.load passes file paths to ScriptedRun.from_inputs; that loader checks a digest of the numerical configuration and exact TASK-45 controls. experiment.py and records.py also compare against the exact named protocol. Checkpoint compatibility includes experiment and source-input identities. C++ already accepts velocity relaxation in (0, 1]. No source edits or solves performed.

1. After explicit implementation approval, re-read the task and current code/tests. Trace training, selection, paired diagnostics, evidence readers and restart identity end to end. Confirm a minimal effective-settings representation shared by all paths, preserving the original reviewed input files and source hashes.
2. Add failing bounded tests for optional [numerics], omitted/explicit 0.7 parity, 0.5, boundary 1, invalid types/nonfinite/out-of-range values and unknown keys. Require failures before output/solves and keep inspection side-effect free.
3. Add the narrow TOML option and resolved default. Pass the validated effective numerical configuration in memory through training and collection rather than altering retained files or generating new input files. Update the effective solver-settings identity consistently while retaining source-file provenance and saved initialization.
4. Extend state protocol construction/validation and experiment/record readers to describe and validate the selected relaxation. Preserve exact historical default protocol identity and all other fixed-control checks; make nondefault settings explicit rather than silently changing the meaning of TASK-45. Exercise evidence round trips and legacy readers/fixtures.
5. Verify shared solver construction delivers the same effective controls to training, initial/periodic/final selection and paired diagnostics for coordinate/state modes, including stencil actors. Add controlled-double propagation tests and assertions that every other numerical control stays unchanged.
6. Include effective settings in inspection, retained evidence and restart compatibility. Test unchanged resume, changed-relaxation refusal, omitted/explicit default equivalence and compatibility with retained default JSON/TOML records/checkpoints; preserve historical files rather than migrating them in place.
7. Update docs/training-toml.md with a 0.5 example, defaults/range, solve scope, unchanged baseline initialization, restart restrictions and limited TASK-82 interpretation. Run focused and relevant bounded compatibility tests and diff checks; record commands/results and verify historical inputs/outputs unchanged.
8. Return an evidence-backed implementation summary for review. Do not launch RL, new convergence studies, sweeps or other experiments under this task without separate authorization.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implementation explicitly approved by the user in this conversation. Reviewed TOML resolution, shared scripted loading, solver construction, evaluation evidence, state protocol/readers, checkpoint compatibility and existing tests. Proceeding with the recorded plan; effective numerical settings will be passed in memory while source-file paths/hashes and saved initialization remain unchanged.

Implemented optional [numerics] velocity_relaxation with finite (0,1] validation, normalization and default 0.7. Passed the effective value in memory into shared ScriptedRun solver construction; retained source paths/hashes and saved initialization are unchanged. Effective numerical configuration digest updates the existing evaluation.solver_settings_id, so checkpoint compatibility already rejects changes without adding fields to historical compatibility records. Default protocol identity remains exact; nondefault state settings use task84-unforced-feedback-relaxation-v1 with explicit lack of RL/general-stability qualification. All remaining controls stay checked. Inspection, retained evidence and the TOML guide describe effective settings separately from source-file identities. No material scope changes.

Test-first evidence: initial focused suite failed 12 tests because numerics was not accepted (2 unknown-key checks already passed); after implementation, final focused suite passed 31 tests. Command: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_velocity_relaxation.py -q --tb=short.

Broader bounded verification: 206 passed in 13.86s. Ran the focused suite plus all test_experiment.py and test_records.py tests; configuration-only nodes in test_toml_training.py (example_matches_legacy, invalid_before_output, missing_and_mismatched_case, defaults_combinations_and_transforms, supported_schedules, controls_independent_of_name, dry_run_without_work, checkpoint_only_configuration, final_only_invalid_controls, task40_matrix_without_campaign_work), test_state_training.py (state_resolution, invalid_actor_features, invalid_critic_features, malformed_model_table, required_critic_and_unknown_mode, protocol_and_transform_rejection, state_inspection_has_no_work), and test_update_diagnostics.py (configuration_and_inspection, strict_table, requires_performance_checks), with the same environment/python and pytest -q --tb=short. One PyTorch warning reports the installed NVIDIA driver is older than its CUDA requirement; CPU software tests passed.

All orchestration tests use synthetic returned fields through a controlled solver double and explicitly forbid real solve_to_steady calls. They cover coordinate, state and actor/critic stencil modes, both evidence modes, 0.5/default propagation across 3 training + 3 initial/periodic/final selection + 2 paired-check paths, unchanged initialization, evidence round trips, unchanged/changed resume identities and omitted/default checkpoint compatibility. Retained TASK-46 default checkpoint experiment definitions and evaluation records were read without rewriting them (evaluation storage copied to temporary test folders). Existing legacy JSON/default TOML settings match. No experimental solve, RL experiment, sweep or convergence study was launched.

Diff review: git diff --check passed; git diff --name-only -- configs runs docs/task-22 docs/task-79-results.md docs/task-80-results.md docs/task-82-results.md returned no paths. Only six Python implementation files, docs/training-toml.md and the new bounded test file are changed outside Backlog metadata. Reviewed source numerical hashes continue passing the case loader checks. Scientific qualification and cross-version resume remain outside the claim; existing source/environment/evidence checks are preserved.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented optional TOML velocity_relaxation (default 0.7; finite (0,1]) throughout shared training/evaluation settings, explicit nondefault state protocol, inspection/evidence and existing restart identity checks. Retained baseline/reference inputs and historical results remain unchanged. Updated docs/training-toml.md with a 0.5 example and limitations. Verified 31 focused tests and 206 total bounded software tests, plus clean diff checks; no real solves or experimental/RL launches. Ready for user review; these checks do not qualify RL stability or scientific validity.
<!-- SECTION:FINAL_SUMMARY:END -->
