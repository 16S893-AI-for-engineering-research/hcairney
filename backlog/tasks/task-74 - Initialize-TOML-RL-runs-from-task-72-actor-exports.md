---
id: TASK-74
title: Initialize TOML RL runs from task-72 actor exports
status: To Do
assignee: []
created_date: '2026-10-16 05:24'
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
