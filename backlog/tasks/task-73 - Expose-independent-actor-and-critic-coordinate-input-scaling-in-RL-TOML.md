---
id: TASK-73
title: Expose independent actor and critic coordinate input scaling in RL TOML
status: To Do
assignee: []
created_date: '2026-10-16 01:35'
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
