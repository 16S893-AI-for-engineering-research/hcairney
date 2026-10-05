---
id: TASK-32
title: Implement isolated snapshots and parameter-space exploration
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-31
  - TASK-28
references:
  - implementation_guide.md
ordinal: 32000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.2.

An evaluation must own one frozen closure function, even when the live learner changes.

Open decisions / blockers: D15 initial scalar sigma requires calibration; selected-layer noise, adaptive noise and automatic backoff are not initial defaults.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Base and behavior copies independently own parameters, buffers and transforms; one dedicated-RNG perturbation covers documented stable named weights/biases only.
- [ ] #2 One draw per evaluation is shared across cells and future realizations; zero-noise parity, reproducibility and live-mutation isolation are tested.
- [ ] #3 Actual behavior tensors or perturbations, ordering/schema, noise scale/rule, IDs/hash and same-observation base/behavior outputs persist; no per-call action noise exists.
<!-- AC:END -->
