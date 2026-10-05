---
id: TASK-18
title: Qualify production steady convergence and Release safety
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-17
references:
  - implementation_guide.md
ordinal: 18000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.3–4.4; 7 Phase 5.

Physical learning is meaningful only when action effects exceed solver noise.

Open decisions / blockers: D13 accepted numerical error and budget ranges are evidence-derived and later checked against physical uncertainty/sensitivity.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Explicit/implicit steady agreement and transient timestep refinement are demonstrated on clustered meshes and large-C cases.
- [ ] #2 Tightening nonlinear/steady tolerances stabilizes profiles; tiny steps cannot pass falsely and retry exhaustion is observable.
- [ ] #3 Integrated Debug and Release tests reject nonfinite states/actions/residuals and inspect actual compile flags.
<!-- AC:END -->
