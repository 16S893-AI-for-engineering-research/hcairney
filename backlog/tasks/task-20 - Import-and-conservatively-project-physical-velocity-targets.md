---
id: TASK-20
title: Import and conservatively project physical velocity targets
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-3
dependencies:
  - TASK-19
  - TASK-7
references:
  - implementation_guide.md
ordinal: 20000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.3; 2.4.

Rewards compare numerical cell averages and therefore cannot consume point samples without a declared projection.

Open decisions / blockers: D2 interpolation/reconstruction order, uncertainty propagation and boundary policy must be resolved from actual supplied data before accepting the projection.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Importer validates finite ordered coordinates, units and coverage; reconstruction integrates onto solver cells with analytic fixture tests.
- [ ] #2 Raw/processed hashes, preprocessing version and projection method are retained; boundary gaps follow the approved policy without silent wall-law extrapolation.
- [ ] #3 No coefficient inversion, reference damping or velocity rescaling enters training data; mesh changes produce new identified projections.
<!-- AC:END -->
