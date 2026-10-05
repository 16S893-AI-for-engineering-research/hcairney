---
id: TASK-25
title: Expose prescribed-field steady solves through the Python binding
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - implementation
milestone: m-4
dependencies:
  - TASK-5
  - TASK-18
references:
  - implementation_guide.md
ordinal: 25000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.3; 7 Phase 7a.

Scripted evaluation must exercise the same solver as standalone verification.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Prescribed-C batched solves accept validated initial velocity and forcing-none input and return owned fields plus complete solver diagnostics.
- [ ] #2 Shapes, ordering, dtype and copy rules follow the spike; wrong sizes/nonfinite data and callback-incompatible modes fail explicitly.
- [ ] #3 Standalone/binding baseline-oracle parity, retained-array isolation and integrated Release failure tests pass.
<!-- AC:END -->
