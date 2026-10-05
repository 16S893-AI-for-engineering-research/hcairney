---
id: TASK-42
title: Assess coordinate-only fitting against predeclared gates
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-6
dependencies:
  - TASK-41
references:
  - implementation_guide.md
ordinal: 42000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.4; 7 Phase 9; 9.

A scientifically useful outcome includes diagnosing a plateau rather than equating critic loss with physical success.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Report common spatial/absolute velocity metrics, baseline improvement, convergence reliability, saturation and variation across all declared seeds.
- [ ] #2 Observed outcomes are assessed against predeclared thresholds; unresolved numerical/data/bounds/model/learner causes are distinguished without changing success criteria post hoc.
- [ ] #3 Any failed gate or scope revision is explicit; single-case fitting is not claimed as coefficient identification, transfer or LES validation.
<!-- AC:END -->
