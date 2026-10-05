---
id: TASK-53
title: Select forcing distribution and freeze training/final-test ensembles
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-8
dependencies:
  - TASK-52
references:
  - implementation_guide.md
ordinal: 53000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 2.5; 6.5; 7 Phase 7b.

Forcing settings must demonstrably vary actor states without destabilizing equilibrium solves.

Open decisions / blockers: D16 structure, amplitude, smoothness, M and final-test size await sweeps; training/final-test seed lists and evidence criteria must be recorded before study runs.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Scripted training/pilot sweeps report chi/action ranges, profile spread versus solver error, nonnegative stress and convergence across candidate structures/amplitudes/sizes.
- [ ] #2 D16 settings are recorded from evidence; fixed training and independently generated fixed held-out fields are saved with hashes and separate RNG provenance.
- [ ] #3 Held-out ensemble is sealed from tuning and checkpoint selection; feature changes require a new explicit schema/configuration, not adaptive case-wide preprocessing.
<!-- AC:END -->
