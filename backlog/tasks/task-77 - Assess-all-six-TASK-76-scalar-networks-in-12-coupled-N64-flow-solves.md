---
id: TASK-77
title: Assess all six TASK-76 scalar networks in 12 coupled N64 flow solves
status: To Do
assignee: []
created_date: '2026-10-18 17:40'
labels: []
dependencies:
  - TASK-76
references:
  - scripts/run_task76_pretrain.py
documentation:
  - docs/task-76-results.md
  - docs/task-76-readiness.md
ordinal: 76000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-76 produced six diagnostic scalar-input networks but no coefficient-qualified winner, so no coupled flow solves ran. The largest coefficient errors were near the low-shear centreline; their effect on velocity remains unmeasured. The user agreed to test all six retained diagnostic checkpoints on N64 from both the converged Van Driest reference velocity and the standard production starting velocity (12 solves), with fixed weights and coefficients recomputed from the evolving flow. This is a new diagnostic investigation, not a change to TASK-76 qualification or selection. Evaluate convergence, velocity agreement and coefficient accuracy separately. Recommended defaults to freeze before launch: existing solver settings, 20000 step attempts and 600 seconds per solve; velocity RMSE <=0.1 U+ and maximum error <=0.5 U+; record ordinary nonconvergence and continue independent cases, but pause for software errors, invalid inputs or nonfinite outputs, with no automatic retries. Authorization is task creation only: no implementation or experimental launch is authorized. Obtain separate implementation and launch approvals. Review these results with the user before beginning the stencil follow-up. No RL training is in scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All six retained best-overall diagnostic checkpoint identities and both N64 initial-state identities are recorded before launch; the matrix contains exactly 12 declared solves without outcome-driven checkpoint selection.
- [ ] #2 Normal coupled inference recomputes state inputs and coefficients as velocity evolves, with fixed actor weights, no exploration or learning, and unchanged physics, mesh, scaling, action bounds and declared solver controls.
- [ ] #3 An approved prelaunch record freezes commands, source and input identities, output location, convergence criteria, velocity comparison criteria, per-solve and total budgets, storage cap, and failure/pause rules; implementation and launch approvals are recorded separately.
- [ ] #4 Every attempted solve has retained status, convergence history, steps, elapsed time and failure accounting; failed or incomplete runs are not represented as converged and no undeclared retries occur.
- [ ] #5 For converged runs, report whole-channel and near-wall width-weighted velocity errors, maximum error, bulk velocity and U+ profiles against the matching Van Driest reference; compare final solutions from both starts for each checkpoint.
- [ ] #6 Report final coefficients and turbulent viscosity, coefficient changes from reference-state predictions, clipping and input-range excursions; convergence, velocity agreement and coefficient gates have separate outcomes.
- [ ] #7 Automated checks cover diagnostic checkpoint loading, evolving-state inference, metric calculations, failure reporting and retained TASK-76 compatibility; historical artifacts, frozen selections and qualification rules remain unchanged.
- [ ] #8 Publish all 12 case outcomes and limitations for user review without declaring coefficient-failing actors RL-ready or claiming physical validation; no RL or stencil experiment is launched under this task.
<!-- AC:END -->
