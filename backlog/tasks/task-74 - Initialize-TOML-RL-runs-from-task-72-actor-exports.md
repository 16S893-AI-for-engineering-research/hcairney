---
id: TASK-74
title: Initialize TOML RL runs from task-72 actor exports
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-16 05:24'
updated_date: '2026-10-16 05:31'
labels: []
dependencies: []
references:
  - docs/task-72-results.md
ordinal: 73000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User approved optional actor.initial_weights with strict matching, equivalent old/new coordinate handling, fresh RL state and retained source identity. Implement and test only; no experimental RL launch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Optional TOML actor path resolves relative to TOML; omitted setting preserves defaults; incompatible exports fail before run creation
- [ ] #2 Task-72 tanh and ReLU weights preserve raw/applied predictions with equivalent scaling; critic, optimizers, replay, exploration and counters start fresh
- [ ] #3 Run retains starting actor and hash; checkpoint resume restores trained state without external source and rejects changed identity
- [ ] #4 Focused and relevant regression tests pass; usage and limitations documented; no experimental RL training
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Baseline existing TOML/export/checkpoint tests; add failing fixture for optional starting weights. 2. Resolve and validate task-72 source and equivalent input mapping; retain bytes/hash/provenance and transfer only weights into a fresh RL actor. 3. Preserve source identity in checkpoints and resume from retained copy, never reapply weights. 4. Test both activations, rejection cases, fresh state and exact real-solver bounded resume; document and run regressions.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented optional actor.initial_weights, strict task-72 loading/equivalent scaled-log mapping, exact-byte retention with source metadata/hash, fresh weight-only RL transfer and checkpoint-owned resume. Baseline 116 passed (80.13s); first red test rejected missing initial_weights as intended. Added red/green symlink-resume regression. Focused v4: 19 passed (6.27s), both activations and both evidence modes, actual bounded solver fixtures, exact resumed model/optimizer parity, fresh critic/replay/exploration/counters, RNG-safe inspection, invalid exports/configs, no-checkpoint retention. Existing CUDA-driver warning only. No experimental RL/pretraining launches; broader regressions pending.
<!-- SECTION:NOTES:END -->
