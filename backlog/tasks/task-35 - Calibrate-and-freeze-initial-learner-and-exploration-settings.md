---
id: TASK-35
title: Calibrate and freeze initial learner and exploration settings
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
updated_date: '2026-10-11 18:52'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-24
  - TASK-36
references:
  - implementation_guide.md
ordinal: 36000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.3 D15; 6.2–6.3.

Chosen noise and update budgets must be feasible before comparison runs and cannot be selected on held-out forcing.

User-approved sequencing: calibrate after TASK-36 supplies the collection/update loop with explicit provisional settings. Reuse TASK-34 toy/gradient evidence and run short representative solver and training pilots through the TASK-36 loop. Assess learner/replay/update settings while the actor changes and collects new data; a toy-only or fixed-data check is not sufficient to freeze these settings. Record candidate settings, budgets, seeds, outcomes and failures, then freeze the selected versioned configuration before later study work. No separate throwaway training loop is required.

Open decisions / blockers: D8 coordinate transform constants and all D15 settings remain unresolved until evidence is recorded; adaptive noise is deferred.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Short scripted/toy/pilot evidence reports coefficient changes, saturation, solver success, gradient paths and measured feature ranges.
- [ ] #2 Versioned configuration records architecture, activation, rates, batch, replay warmup/capacity, updates per evaluation, fixed sigma and independent seeds; fixed transforms are frozen.
- [ ] #3 Calibration does not silently redraw failures or claim pilot results as held-out validation; no live running-statistic transform is introduced.
- [ ] #4 Short training pilots use the TASK-36 collection/update loop to assess learning rates, batch size, replay warmup/capacity and update counts as policies and collected data change; toy-only evidence is not treated as production calibration.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved moving calibration after loop implementation. TASK-35 now follows TASK-36 and remains the settings-freeze gate before TASK-37; task IDs remain unchanged.
<!-- SECTION:NOTES:END -->
