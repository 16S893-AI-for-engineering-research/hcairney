---
id: TASK-22
title: Save numerical and physical baselines with fixed initialization
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-3
dependencies:
  - TASK-18
  - TASK-21
references:
  - implementation_guide.md
ordinal: 22000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.3; 6.8; 7 Phase 6.

Every later evaluation must begin from a common unforced baseline rather than warm-starting from previous policies.

Open decisions / blockers: D14 baseline modes are specified; exact case/mesh/kappa values and D13 solve tolerances must reference recorded numerical decisions.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Laminar, undamped C=kappa and sampled synthetic oracle runs retain convergence diagnostics and separately labeled synthetic/physical errors.
- [ ] #2 One converged unforced C=kappa profile per physical case/mesh is saved and hashed for all policy, selection and future forced realizations.
- [ ] #3 Baseline artifacts establish expected synthetic oracle gap without claiming physical coefficients or attainable DNS error.
<!-- AC:END -->
