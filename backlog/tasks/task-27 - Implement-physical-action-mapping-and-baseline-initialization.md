---
id: TASK-27
title: Implement physical action mapping and baseline initialization
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-4
dependencies:
  - TASK-26
  - TASK-6
references:
  - implementation_guide.md
ordinal: 27000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.1.

Critic actions, executed solver C and actor differentiation must describe exactly the same quantity.

Open decisions / blockers: D9 mapping and C_max are dependencies from sensitivity; do not promote the guide hard-clip example to an agreed design without recording it.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The resolved mapping enforces 0<=C<=C_max including the required zero behavior, without a hidden solver-side modification or straight-through gradient.
- [ ] #2 Raw z, unclipped mapped values and executed C are available; endpoint/saturation and away-from-kink gradient tests are documented.
- [ ] #3 Baseline head initialization gives C=kappa with tested available gradient paths.
<!-- AC:END -->
