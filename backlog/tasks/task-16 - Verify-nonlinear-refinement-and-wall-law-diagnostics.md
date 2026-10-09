---
id: TASK-16
title: Verify nonlinear refinement and wall-law diagnostics
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 20:10'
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

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TASK-15 handoff: docs/task-15-reference-qualification.md and docs/reference-schema-v1.md describe independent reference artifacts under docs/task-15/{laminar,constant,van_driest_re180,van_driest_re10000}/. Approved nonlinear cases derive Re_tau=180/10000 from h=1, G=1, nu=1/Re_tau, with kappa=0.4, A_plus=26, outer_model=none. Qualified reference controls for uniform/tanh a=2 N=1,8,64: absolute/relative 1e-12, two initial subdivisions, max evaluations 1000000 and visited intervals 100000; tightening and four-subdivision evidence saved in Debug/Release CSVs. Working U_plus uncertainty allowances: 1e-13 laminar, 3e-12 constant Re180, 4e-12 van Driest Re180, 1e-11 van Driest Re10000 (estimates, not rigorous bounds). Reproject and requalify on each solver mesh; require reference uncertainty below 1% of the smallest solver error assessed, tightening further if needed. Candidate high-Re overlap 100<=y_plus<=300 remains unaccepted; TASK-16 owns interval/threshold decisions and separate continuum vs sampled-oracle reporting. No production mesh/solver setting adopted and no TASK-16 implementation started.
<!-- SECTION:NOTES:END -->
