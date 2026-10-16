---
id: TASK-73
title: Expose independent actor and critic coordinate input scaling in RL TOML
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-16 01:35'
updated_date: '2026-10-16 02:04'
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
type: feature
ordinal: 72000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-71 demonstrated fixed coordinate scaling to [-1,1], but its actor-only implementation is tied to the diagnostic setup and a specific Reynolds number. The user wants to select this preprocessing through the normal RL experiment TOML independently for actor and critic, without adopting other TASK-71 network choices. Preserve existing runs, saved models and checkpoints. Leave chi unchanged; scaling configurations containing chi are outside this initial scope and must be rejected clearly rather than partially applied. Authorization is limited to creating this task and recording the requested plan: no source/configuration edits, implementation, training or experiment launches are authorized yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Both [actor] and [critic] independently accept input_scaling = "none" or "minus_one_one"; omission defaults to "none". Invalid values fail with a clear configuration error.
- [ ] #2 All four actor/critic scaling combinations are supported. Enabling scaling for one network does not change the observation definition or prepared inputs of the other.
- [ ] #3 For y_plus, scaling follows log1p and uses x = 2*log1p(y_plus)/log1p(Re_tau)-1. For y_over_h, x = 2*(y/h)-1. Re_tau and bounds come from reviewed physical case scales, never mesh extrema, batches or replay statistics; both selected coordinates are scaled independently in declared feature order.
- [ ] #4 The wall maps to -1 and the channel centre to +1; interior cell inputs follow the fixed mapping without fitting bounds to available cell locations.
- [ ] #5 Scaling changes only observation preprocessing: network sizes, activation, initialization, initial constant actor C=0.4, actor output bounds, critic physical action input C in [0,1], rewards and optimizer settings remain unchanged.
- [ ] #6 Existing chi behaviour remains unchanged with omitted or "none" scaling. Requesting "minus_one_one" for a network whose inputs contain chi fails clearly, including mixed chi/coordinate inputs; the other network may still scale coordinate-only inputs independently.
- [ ] #7 Resolved experiment, model and checkpoint metadata preserve each network input transform and fixed scaling bounds. Training, replay-derived batches, performance evaluation, inference and reload use the same declared transformation without missing or duplicate scaling; reload reproduces predictions.
- [ ] #8 Existing unscaled TOML files, models and checkpoints and the TASK-71 scaled-coordinate format remain supported with unchanged interpretation. Legacy artifacts and historical experiment configurations are not rewritten.
- [ ] #9 Automated tests cover formulas/endpoints, feature ordering, independent options, invalid settings, chi rejection and unchanged chi defaults, preprocessing across learning/evaluation paths, and scaled/unscaled save/reload compatibility.
- [ ] #10 Training TOML documentation explains defaults, formulas, actor/critic independence, unchanged action input, chi limitation and examples for actor-only, critic-only and both-network scaling.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused tests and relevant configuration, coordinate, model, replay, learner, evaluation and checkpoint regressions pass; exact commands and results are recorded in this task.
- [ ] #2 Save/reload parity and legacy compatibility have recorded test evidence; passing software tests are not presented as scientific validation.
- [ ] #3 Documentation and examples match implemented behaviour; final diff is reviewed for unrelated changes and contains no rewritten historical experiment artifacts.
- [ ] #4 Acceptance criteria are verified against evidence and a concise handoff records supported scope, limitations and any remaining follow-up; no experimental campaign is launched without separate approval.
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
<!-- SECTION:NOTES:END -->
