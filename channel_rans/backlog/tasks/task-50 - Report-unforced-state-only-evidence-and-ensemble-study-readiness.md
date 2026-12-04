---
id: TASK-50
title: Report unforced state-only evidence and ensemble-study readiness
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-7
dependencies:
  - TASK-49
references:
  - implementation_guide.md
ordinal: 50000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 7 Phase 9.

Forcing design and any later matrix pruning should use unforced evidence, not convenience or hidden changes.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Report all critic/reward/replay axes, variation across seeds, baseline improvement and convergence reliability against predeclared gates.
- [ ] #2 Accepted local equilibrium approximation and observed limitations are explicit; failures or stalls are diagnosed without mandating a joint critic or adjoint.
- [ ] #3 Any proposed ensemble matrix pruning has an evidence-based recorded rationale; absent approval the next study retains all 18 configurations per seed.
<!-- AC:END -->
