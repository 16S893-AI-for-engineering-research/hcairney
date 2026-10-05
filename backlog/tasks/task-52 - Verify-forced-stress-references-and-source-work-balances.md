---
id: TASK-52
title: Verify forced stress references and source-work balances
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-8
dependencies:
  - TASK-51
  - TASK-15
references:
  - implementation_guide.md
ordinal: 52000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.5; 4.3; 7 Phase 7b.

Zero integrated momentum forcing still supplies nonzero work and changes interior stress.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Forced reference integration uses T_j=G(h-y)+integral_y^h f_j and PDE stress diagnostics use matching cumulative discrete forcing.
- [ ] #2 Wall stress remains Gh, integrated momentum forcing vanishes and energy diagnostics include sum(delta_y*f*U).
- [ ] #3 Forced refinement fixtures and M=1,f=0 parity pass; synthetic matched-closure ensembles remain separate from the physical objective.
<!-- AC:END -->
