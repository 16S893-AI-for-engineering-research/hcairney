---
id: TASK-53.5
title: Report target-scaled ensemble mean movement in forcing sweeps
status: To Do
assignee:
  - '@openai'
created_date: '2026-10-22 17:57'
labels: []
dependencies: []
parent_task_id: TASK-53
ordinal: 92000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Assess whether adding realizations moves the ensemble mean much less than its error against the physical RL target, using identical fixed target scaling rather than comparing dimensional movement with a dimensionless score.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Optional scoring_target validates saved RL target identity, mesh and physics before solves and retains a copied target and hash.
- [ ] #2 Complete prefix reports preserve absolute metrics and add E_volume, sqrt_E_volume, target-scaled previous/maximum movement and ratios using current-prefix error; undefined ratios are null with reasons.
- [ ] #3 Absent targets and incomplete ensembles retain prior behavior; no automatic convergence threshold is introduced.
- [ ] #4 Focused tests and documentation cover formulas, edge cases, preflight and saved outputs; example config references runs/task-29/target.json.
<!-- AC:END -->
