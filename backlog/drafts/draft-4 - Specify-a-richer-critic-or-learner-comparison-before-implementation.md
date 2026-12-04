---
id: DRAFT-4
title: Specify a richer critic or learner comparison before implementation
status: Draft
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - deferred
  - decision
milestone: m-9
dependencies:
  - TASK-50
references:
  - implementation_guide.md
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.5; 7 Phase 10.

A joint-field critic or deterministic learner variant is not an automatic remedy for feedback or credit assignment.

Open decisions / blockers: Richer critic context and algorithm variants are optional unresolved designs, not prerequisites or mandatory optimization/adjoint baselines.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A proposed comparison states its evidence trigger and preserves independent reward/replay axes and common physical metrics.
- [ ] #2 Joint-field geometry, scalar/per-cell outputs, weighting and full-field actor differentiation are defined if proposed.
- [ ] #3 Twin/delayed or other mechanisms state their terminal-loss meaning; no inactive TD bootstrap smoothing/minimum targets are imported by name.
<!-- AC:END -->
