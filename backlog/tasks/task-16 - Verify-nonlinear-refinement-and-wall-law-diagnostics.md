---
id: TASK-16
title: Verify nonlinear refinement and wall-law diagnostics
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-14
  - TASK-15
references:
  - implementation_guide.md
ordinal: 16000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.4; 5.3; 7 Phase 4.

Synthetic verification checks numerics, not physical coefficient recoverability.

Open decisions / blockers: D2 high-Re case/overlap interval and D13 quantitative thresholds must be selected from reference/refinement evidence; no independently imposed log intercept.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 PDE solutions approach independent reference cell averages on documented meshes and total stress approaches G(h-y).
- [ ] #2 Near-wall U_plus and high-Re overlap logarithmic-slope checks use justified regions, not a whole-channel log-law target.
- [ ] #3 Continuum error and same-path sampled-oracle error are reported separately with reproducible diagnostic plots.
<!-- AC:END -->
