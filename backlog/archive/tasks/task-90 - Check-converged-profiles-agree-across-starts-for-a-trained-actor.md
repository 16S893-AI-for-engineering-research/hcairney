---
id: TASK-90
title: Check converged profiles agree across starts for a trained actor
status: To Do
assignee: []
created_date: '2026-10-21 18:43'
labels: []
dependencies:
  - TASK-89
ordinal: 88000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Evidence for TASK-89 that the converged profile of a state-only actor does not depend on the start. Not a gate: TASK-89 is built regardless. Use the actor runs/task-48-retry-enabled/original_best/task48-retry-enabled-original_best-s2/selection/selection-00009997.pt, whose C=0.4-start solve is already stored under inputs/selection-00009997/. Standalone script only; no training code changes. Single run and seed, so a sanity check rather than proof.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script solves with the same actor and settings from the van Driest, C=0.4, zero and C=kappa starts
- [ ] #2 Final profile differences (U+ RMS and max) between starts are reported and compared with solver tolerance
- [ ] #3 Accepted/rejected steps, callback calls and wall time per start are reported
- [ ] #4 Also run selection-00006900 (best) and selection-00000100 (early) from the same run
- [ ] #5 Result written up with its single-run limitation stated
<!-- AC:END -->
