---
id: TASK-73
title: Expose independent actor and critic coordinate input scaling in RL TOML
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-16 01:35'
updated_date: '2026-10-16 01:43'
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
Planning-only outline requested explicitly by the user; task remains To Do. This is not authorization to implement. Recheck this researched outline against the code when implementation is approved.

1. Re-read TASK-71/TASK-64, current TOML and observation contracts, model/checkpoint metadata, replay/learning/evaluation paths, and relevant tests. Record baseline test results before source changes; retain old coordinate and TASK-71 definitions.
2. Add failing tests for independent actor/critic TOML options and default none behaviour, invalid values, both coordinate features/order, physical endpoint formulas, unchanged chi paths and clear rejection of scaling any feature set containing chi. Use bounded software fixtures, not experimental training campaigns.
3. Introduce an explicit reusable versioned coordinate-scaling definition in the shared observation-building code. Keep log1p/identity transforms first, use fixed physical-case endpoint bounds, validate saved bounds against case scales, and preserve existing serialized formats rather than reinterpret them. Keep scaling outside trainable network layers.
4. Extend TOML resolution independently for actor and critic with input_scaling defaulting to none. Resolve each option into its observation definition and recorded metadata; update generated transform descriptions. Do not couple scaling to architecture, initialization, learning settings or the critic action input.
5. Trace observation construction through collection, replay batch rebuilding, actor/critic updates, performance evaluation and inference. Ensure each path uses the declared per-network builder exactly once. Add integration coverage for all four combinations, including a coordinate-only critic with an unchanged chi actor and the reverse where supported by existing feature rules.
6. Preserve scaling definitions and fixed bounds through model exports, checkpoint validation/resume and reload. Add prediction-parity tests, legacy unscaled compatibility tests, and TASK-71 format regression tests. Avoid changes to historical artifacts.
7. Update docs/training-toml.md with options, defaults, formulas, independent examples and chi limitations. Run focused and relevant regression tests; record commands/results, inspect the diff and report remaining limitations. Use the finalization guide to verify criteria and completion only after implementation is separately approved and finished.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Current user request explicitly authorizes TASK-73 implementation and bounded software tests, superseding the historical planning-only restriction. No experiment launch authorized.
<!-- SECTION:NOTES:END -->
