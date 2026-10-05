---
id: TASK-45
title: Qualify feedback stability and initial-guess sensitivity
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-7
dependencies:
  - TASK-44
references:
  - implementation_guide.md
ordinal: 45000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.2; 6.5; 7 Phase 9.

Prescribed-field stability evidence does not automatically transfer to state-dependent feedback.

Open decisions / blockers: D13/D18 coupled convergence thresholds, relaxation and budgets must be calibrated here before training with flow features.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A fixed-weight closure whose outputs change with flow converges with final callback/field agreement; constant callback reproduces prescribed-field results.
- [ ] #2 Multiple diagnostic initial guesses, tight tolerances, mesh/timestep variations and failure cases test feedback stability and possible attractors.
- [ ] #3 Training protocol still starts every solve from saved unforced C=kappa; alternative guesses are separate diagnostics and failures pause without automatic recovery.
<!-- AC:END -->
