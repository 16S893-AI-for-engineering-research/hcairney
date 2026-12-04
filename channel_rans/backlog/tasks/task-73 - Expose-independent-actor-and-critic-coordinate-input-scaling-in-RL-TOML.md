---
id: TASK-73
title: Expose independent actor and critic coordinate input scaling in RL TOML
status: Done
assignee:
  - '@pi'
created_date: '2026-10-16 01:35'
updated_date: '2026-10-16 02:31'
labels: []
dependencies: []
references:
  - TASK-71
  - TASK-64
  - python/channel_rans/training_config.py
  - python/channel_rans/experiment.py
  - python/channel_rans/models.py
  - python/channel_rans/checkpoint.py
  - docs/training-toml.md
modified_files:
  - python/channel_rans/experiment.py
  - python/channel_rans/training_config.py
  - python/channel_rans/records.py
  - tests/python/test_input_scaling.py
  - docs/training-toml.md
type: feature
ordinal: 72000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-71 demonstrated fixed coordinate scaling to [-1,1], but its actor-only implementation is tied to the diagnostic setup and a specific Reynolds number. The user wants to select this preprocessing through the normal RL experiment TOML independently for actor and critic, without adopting other TASK-71 network choices. Preserve existing runs, saved models and checkpoints. Leave chi unchanged; scaling configurations containing chi are outside this initial scope and must be rejected clearly rather than partially applied. Authorization is limited to creating this task and recording the requested plan: no source/configuration edits, implementation, training or experiment launches are authorized yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Both [actor] and [critic] independently accept input_scaling = "none" or "minus_one_one"; omission defaults to "none". Invalid values fail with a clear configuration error.
- [x] #2 All four actor/critic scaling combinations are supported. Enabling scaling for one network does not change the observation definition or prepared inputs of the other.
- [x] #3 For y_plus, scaling follows log1p and uses x = 2*log1p(y_plus)/log1p(Re_tau)-1. For y_over_h, x = 2*(y/h)-1. Re_tau and bounds come from reviewed physical case scales, never mesh extrema, batches or replay statistics; both selected coordinates are scaled independently in declared feature order.
- [x] #4 The wall maps to -1 and the channel centre to +1; interior cell inputs follow the fixed mapping without fitting bounds to available cell locations.
- [x] #5 Scaling changes only observation preprocessing: network sizes, activation, initialization, initial constant actor C=0.4, actor output bounds, critic physical action input C in [0,1], rewards and optimizer settings remain unchanged.
- [x] #6 Existing chi behaviour remains unchanged with omitted or "none" scaling. Requesting "minus_one_one" for a network whose inputs contain chi fails clearly, including mixed chi/coordinate inputs; the other network may still scale coordinate-only inputs independently.
- [x] #7 Resolved experiment, model and checkpoint metadata preserve each network input transform and fixed scaling bounds. Training, replay-derived batches, performance evaluation, inference and reload use the same declared transformation without missing or duplicate scaling; reload reproduces predictions.
- [x] #8 Existing unscaled TOML files, models and checkpoints and the TASK-71 scaled-coordinate format remain supported with unchanged interpretation. Legacy artifacts and historical experiment configurations are not rewritten.
- [x] #9 Automated tests cover formulas/endpoints, feature ordering, independent options, invalid settings, chi rejection and unchanged chi defaults, preprocessing across learning/evaluation paths, and scaled/unscaled save/reload compatibility.
- [x] #10 Training TOML documentation explains defaults, formulas, actor/critic independence, unchanged action input, chi limitation and examples for actor-only, critic-only and both-network scaling.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused tests and relevant configuration, coordinate, model, replay, learner, evaluation and checkpoint regressions pass; exact commands and results are recorded in this task.
- [x] #2 Save/reload parity and legacy compatibility have recorded test evidence; passing software tests are not presented as scientific validation.
- [x] #3 Documentation and examples match implemented behaviour; final diff is reviewed for unrelated changes and contains no rewritten historical experiment artifacts.
- [x] #4 Acceptance criteria are verified against evidence and a concise handoff records supported scope, limitations and any remaining follow-up; no experimental campaign is launched without separate approval.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Implementation authorized by current user request; experiments remain out of scope.
1. Preserve legacy coordinate and TASK-71 schemas. Add a reusable versioned coordinate-only schema holding base transforms, input_scaling, physical Re_tau and ordered fixed bounds; validate bounds and case scales.
2. Test-first independent actor/critic TOML options, formulas/endpoints/ordering and invalid/chi cases. Resolve defaults to none without changing legacy experiment definitions or network/action settings.
3. Reuse existing shared builders through collection, records/replay, learning, evaluation and inference. Test all four combinations with bounded solver fixtures, model export/reload and exact checkpoint continuation; retain old-format tests.
4. Document formulas, defaults, limits and independent examples. Run focused and relevant regressions, review diff, and finalize with evidence (not scientific validation).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Current user request explicitly authorizes TASK-73 implementation and bounded software tests, superseding the historical planning-only restriction. No experiment launch authorized.

Baseline: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 PYTHONPATH=python TASK25_RUN_SOLVER="$PWD/build/python/cp311-cp311-linux_x86_64/Release/run_solver" /home/gridsan/hcairney/.conda/envs/channel-rans-dev/bin/python -m pytest tests/python/test_experiment.py tests/python/test_models.py tests/python/test_toml_training.py tests/python/test_task71_stage2.py -q =>198 passed in175.42s; /tmp/task73/baseline.log. Environment uses temporary source-package symlink to existing built extension; remove before handoff. Existing historical environment path absent; current project Conda environment used.

Implemented independent options and a new shared scaled-coordinate schema with fixed physical Re_tau and ordered post-transform bounds; old coordinate/TASK-71 branches unchanged. Initial test-first TOML failure was unknown input_scaling (/tmp/task73/red.log). Formula/options/chi/bounds unit checks:41passed; all four combinations in full/checkpoint-only evidence modes with exact model/selection reload and boundary-1-to-2 continuation:8passed. New chi-actor/scaled-coordinate-critic integration exposed a record schema restriction; extended only that restriction to the new single-coordinate schema, then2passed. No learning-loop or model-layer changes. Tests use real bounded computations, not experiment campaigns.

Environment correction during broader regression: installed editable-package redirector selected an outdated installed binding lacking build_state_features (collection ImportError). Built current source binding/runner in build/task73-check using project Conda cmake/pybind11, and use /tmp/task73/pytest-source.py to bypass only that installed redirector. First current-source full-suite attempt timed out after300s; complete rerun is running separately with exit evidence. These are environment/test-run issues, not experiment failures; no experiments launched.

Final verification (software checks only, not scientific validation):
- Focused: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 PYTHONPATH=python TASK25_RUN_SOLVER="$PWD/build/task73-check/run_solver" /home/gridsan/hcairney/.conda/envs/channel-rans-dev/bin/python /tmp/task73/pytest-source.py tests/python/test_input_scaling.py -q => 57 passed in 34.78s. Includes all documented TOML examples and four no-work dry runs.
- Complete relevant regression command: bash /tmp/task73/run-regressions.sh => 691 passed in 1107.28s, exit 0. The full exact command, environment and source-import wrapper are retained in runs/task-73/development/{run-regressions.sh,pytest-source.py,source-env/sitecustomize.py}; result: regressions-stable.log and regressions-stable.exit. Wrapper removes only the installed editable import redirector; PYTHONPATH includes source-env so child processes use the same fresh binding. No Git/source changes during this final run (HEAD 6479c29).
- Additional record/snapshot checks: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 PYTHONPATH="/tmp/task73/source-env:$PWD/python" TASK25_RUN_SOLVER="$PWD/build/task73-check/run_solver" /home/gridsan/hcairney/.conda/envs/channel-rans-dev/bin/python /tmp/task73/pytest-source.py tests/python/test_records.py tests/python/test_record_storage_failures.py tests/python/test_snapshots.py tests/python/test_actor_fit.py -q => 107 passed in 20.13s (additional.log).
- Earlier broad run: 677 passed/9 environment failures. Eight subprocess checkpoint tests loaded the stale installed binding, and one checkpoint test overlapped a Backlog auto-commit changing HEAD (part of the required resume identity). Corrected the child-process import setup and held Git identity fixed; all nine pass in the final complete run. No checkpoint safeguards relaxed.
- Final git diff --check passes. Reviewed production, tests and documentation; only experiment.py, training_config.py, records.py, test_input_scaling.py and training-toml.md changed. No historical configs/artifacts rewritten. Fresh build and copied logs/scripts are ignored development evidence only. Temporary source extension symlink removed after verification.

Acceptance evidence/scope: mapping and schema tests prove physical endpoints, declared ordering, independent fixed bounds, interior/single-row parity, invalid settings and chi rejection/defaults. Eight bounded integration cases cover all four scaling pairs in full/checkpoint-only evidence modes, actual collection/evaluation/learner forwards, replay rows, unchanged model initialization/C=0.4, model/selection prediction parity, exact checkpoint continuation and incompatible-transform rejection. Two state-only cases preserve the chi actor with independently scaled y_plus/y_over_h critics. Legacy coordinate/TASK-71, unscaled checkpoint, action, reward, learner, state, records and snapshot tests pass. Docs examples resolve without solving. Remaining limits are intentional: no scaling for any network containing chi, no adaptive/data-fitted bounds, normal same-source/build checkpoint resume checks unchanged (no cross-version migration), existing reviewed TOML case scope unchanged. No experiments launched; no additional follow-up required for the agreed scope.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented independent actor/critic input_scaling = none (default) or minus_one_one, using shared fixed physical coordinate transforms with recorded bounds. Preserved legacy/TASK-71 definitions, model settings, physical actions and unscaled chi behavior; chi scaling is explicitly rejected. Documented formulas, limits and independent examples. Verified 57 focused checks (included in 691 passing relevant regressions), plus 107 additional record/snapshot/actor-fit checks: 798 distinct passing software tests. Includes exact scaled/unscaled save/reload and checkpoint continuation. No experiments launched or scientific-validation claim; normal resume identity restrictions retained. Evidence retained under runs/task-73/development/; temporary import symlink removed.
<!-- SECTION:FINAL_SUMMARY:END -->
