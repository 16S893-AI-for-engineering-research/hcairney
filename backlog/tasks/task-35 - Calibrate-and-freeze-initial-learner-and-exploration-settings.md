---
id: TASK-35
title: Calibrate and freeze initial learner and exploration settings
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-34
  - TASK-24
references:
  - implementation_guide.md
ordinal: 35000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.3 D15; 6.2–6.3.

Chosen noise and update budgets must be feasible before comparison runs and cannot be selected on held-out forcing.

Open decisions / blockers: D8 coordinate transform constants and all D15 settings remain unresolved until evidence is recorded; adaptive noise is deferred.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Short scripted/toy/pilot evidence reports coefficient changes, saturation, solver success, gradient paths and measured feature ranges.
- [ ] #2 Versioned configuration records architecture, activation, rates, batch, replay warmup/capacity, updates per evaluation, fixed sigma and independent seeds; fixed transforms are frozen.
- [ ] #3 Calibration does not silently redraw failures or claim pilot results as held-out validation; no live running-statistic transform is introduced.
<!-- AC:END -->
