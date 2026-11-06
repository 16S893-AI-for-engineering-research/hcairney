---
id: TASK-060
title: Add CMA configuration and actor-vector conversion
status: To Do
assignee: []
created_date: '2026-11-06 08:45'
labels:
  - cma
dependencies: []
references:
  - src/channel_sgs/pretraining.py
  - src/channel_sgs/snapshot_export.py
  - pyproject.toml
documentation:
  - docs/implement_cma_training.md
  - docs/dpg-snapshots.md
type: feature
ordinal: 63000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide the validated inputs and policy representation needed by a separate CMA training path, without constructing an RL learner or changing existing RL contracts. The approved design in docs/implement_cma_training.md is authoritative; TASK-059 documented it but did not implement it. This task owns configuration, actor loading, and explicit-weight candidate export, not the generation loop, CLI execution, or solver changes. Expected scope: 1–2 agent sessions. The initial delivery is single-node and explicitly supports multiple independent environments on the same assigned GPU; multi-node launching remains deferred. Production experiment settings must be supplied separately.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A separate versioned CMA configuration covers actor and solver inputs, common/per-worker ordinary flow restarts, mapping/reference, fixed DT, initial/ordinary warmups, collection length, population, sigma0, seed, generation budget, worker/node/device placement, bind/advertised addresses, port, three timeout classes, campaign output, and optional solver diagnostics; fully resolved settings can be retained.
- [ ] #2 Invalid or inconsistent settings fail before launch, including invalid counts, nonfinite/nonpositive required scales and durations, duplicate worker identities, and evaluation windows exceeding solver step limits. Version 1 fixes the documented volume-weighted absolute profile objective.
- [ ] #3 Repeated assigned GPU devices are accepted explicitly, and population size is not rounded or constrained by worker/GPU counts. Device identifiers preserve scheduler assignment semantics.
- [ ] #4 The selected pretrained actor loads without a critic and retains feature definitions, architecture, clipping bounds, and direct C_S² output meaning; no extra parameter noise, adaptive normalization, or bound expansion is introduced.
- [ ] #5 All actor weights and biases round-trip through an explicit canonical layer order with W[out,in] row-major and bias ordering. Search-vector precision is kept separate from float32 deployment conversion.
- [ ] #6 Immutable candidate snapshots can be exported directly from explicit weights without fabricated pretraining artifacts. Their metadata describes the selected candidate without behavior noise, and snapshot compatibility/inference parity is verified.
- [ ] #7 The cma package is an optional dependency: foundation and existing RL imports/tests work without it, while attempting CMA functionality without it produces an actionable error.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 CPU tests for configuration validation, parameter round trips, float32 deployment parity, and optional-dependency isolation pass; commands and results are recorded in the task.
- [ ] #2 Configuration fields and actor-vector ordering are documented without inventing scientifically justified defaults for experiment choices.
<!-- DOD:END -->
