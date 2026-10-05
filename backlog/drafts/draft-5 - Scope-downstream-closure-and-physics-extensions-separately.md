---
id: DRAFT-5
title: Scope downstream closure and physics extensions separately
status: Draft
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - deferred
  - decision
milestone: m-9
dependencies:
  - TASK-58
references:
  - implementation_guide.md
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.2; 7 Phase 10.

Adding physics would change the validated problem rather than finish the initial steady-RANS implementation.

Open decisions / blockers: D3 named outer models and all richer physics are optional and unselected; do not implement alternatives as defaults.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Any named outer reference correction has explicit positivity/centreline checks and regenerated references, never hidden learned-path factors.
- [ ] #2 Bulk-flow driving, transported turbulence, richer geometries or stochastic closure each require a separate problem/convergence/verification contract.
- [ ] #3 Sequential transient control remains outside the current project; approved extensions are split into new focused implementation tasks.
<!-- AC:END -->
