---
id: TASK-41
title: Run reproducible coordinate-only physical fits
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-6
dependencies:
  - TASK-40
references:
  - implementation_guide.md
ordinal: 41000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 7 Phase 9 initial study.

This milestone tests whether terminal local records can improve velocity, not recover synthetic coefficients.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Every predeclared local/global run uses matched budgets/settings, immutable perturbations and fixed baseline initialization with complete provenance.
- [ ] #2 Periodic/final unperturbed reconverged metrics and checkpoints persist; all attempted and failed solves count under the declared budget policy.
- [ ] #3 Run failures pause rather than trigger automatic retries or a changed experimental configuration.
<!-- AC:END -->
