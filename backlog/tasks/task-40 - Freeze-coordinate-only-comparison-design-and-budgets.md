---
id: TASK-40
title: Freeze coordinate-only comparison design and budgets
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-6
dependencies:
  - TASK-39
references:
  - implementation_guide.md
ordinal: 40000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 7 Phase 9.

Local/global results need matched budgets and seeds, not whichever single run looks best.

Open decisions / blockers: D11 initial coordinate comparison matrix (beyond required local/global), D12 selected single case and D15 budgets/seed count/frequency require explicit agreement; the 18-way matrix is mandatory for state-only stages, not silently imposed here.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 One physical case, fixed mesh, M=1,f=0 and separate actor/critic coordinate schemas are recorded with common calibrated learner/exploration settings.
- [ ] #2 Local/global configurations specify global-return weighting independently of replay sampling; E_volume selection and all reporting metrics remain common.
- [ ] #3 Seed count/list, training and diagnostic solve budgets, checkpoint frequency and predeclared thresholds are frozen before reported study runs.
<!-- AC:END -->
