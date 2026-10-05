---
id: TASK-51
title: Implement discrete zero-integral manufactured forcing artifacts
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-8
dependencies:
  - TASK-50
references:
  - implementation_guide.md
ordinal: 51000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.5; 5.3; 7 Phase 7b.

Manufactured cases diversify equilibrium inputs but are not turbulent fluctuations or actor-controlled sources.

Open decisions / blockers: D16 generator structure/amplitude/smoothness/ensemble size are unresolved; implement test fixtures without declaring a production forcing distribution.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Forcing cell averages subtract their volume-weighted mean and integrate to zero on uniform/stretched meshes.
- [ ] #2 Generator identity, seed, amplitude, smoothness and actual fields persist under independent RNG; replacing/resetting fields cannot leak between realizations.
- [ ] #3 Cumulative stress checks restrict the initial ensemble to nonnegative T_j; unsupported reverse-shear cases are rejected rather than sent to an unsigned reference.
<!-- AC:END -->
