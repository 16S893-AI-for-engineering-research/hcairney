---
id: TASK-33
title: Implement complete-group evaluation-balanced replay
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-30
references:
  - implementation_guide.md
ordinal: 33000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4.

Cell count and later ensemble size must not silently change an evaluation influence.

Open decisions / blockers: D11 objective/sampling options are fixed contracts; D15 capacity, warmup and batch sizes require calibration. Prioritized replay is out of scope.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Only owned finalized eligible groups insert atomically; duplicate IDs and incomplete/failed groups are rejected and capacity eviction removes whole groups.
- [ ] #2 Sampling selects evaluation uniformly then equal-cell or volume-probability cells with unweighted sample loss; analytical/statistical tests detect double volume weighting.
- [ ] #3 Warmup/capacity count complete evaluations and record ages/counters persist; record design accommodates later realization-uniform sampling without duplicate mass.
<!-- AC:END -->
