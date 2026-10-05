---
id: TASK-38
title: Persist atomic boundary checkpoints and verify exact resume
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-37
references:
  - implementation_guide.md
ordinal: 38000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.9.

Model weights alone cannot restart an experiment with the same exploration and replay sequence.

Open decisions / blockers: Checkpoint storage representation, determinism/thread settings and restart tolerance need recording; cross-platform bitwise identity is not promised.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Boundary checkpoints atomically publish consistent models, optimizers, replay/artifact manifests, transforms, schemas, hashes, counters, next ID and all RNG states.
- [ ] #2 Restart matches actions, next noise draw, replay samples and next optimizer update within documented same-environment tolerance; interrupted generations cannot mix.
- [ ] #3 Incompatible model/features/action map or case/target hashes reject normal resume; model-only inference and separately identified transfer are explicit.
<!-- AC:END -->
