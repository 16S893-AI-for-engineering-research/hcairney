---
id: TASK-18
title: Qualify production steady convergence and Release safety
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 04:09'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-17
references:
  - implementation_guide.md
ordinal: 18000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.3–4.4; 7 Phase 5, narrowed by user scope review.

Qualify the implicit solver for steady use by repeating TASK-16 physical cases and comparing resulting steady profiles with the saved explicit evidence. Study numerical-setting effects on cost and convergence using Re_tau=180, N=64, tanh mesh, including a large-coefficient stress case.

User-approved scope revision: transient accuracy and transient timestep refinement are not required for TASK-18. This task makes steady-only, case-limited claims; it does not qualify transient accuracy. Retain Debug/Release safety, honest bounded failures, and protection against false steady convergence.

Open decisions: exact sweep values, large-C value/field, comparison allowances and finite budgets remain to be agreed or derived from pilot evidence. D13 settings are evidence-derived; later tasks relate numerical uncertainty to physical uncertainty/action sensitivity.

Scope guard: preserve solver acceptance contracts. Test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Implicit repeats of TASK-16 physical cases demonstrate steady-profile agreement with the saved explicit results on matching meshes, coefficients and initialization, using documented velocity comparison allowances and reporting residual/stress diagnostics. Transient refinement is explicitly out of scope.
- [ ] #2 A reproducible Re_tau=180, N=64 tanh-mesh study, including a declared large-coefficient case, measures how implicit numerical settings affect steady-profile sensitivity, convergence/failure behaviour and cost; it records settings, finite budgets, accepted/rejected steps, nonlinear work and wall time, and supports case-limited recommendations.
- [ ] #3 Tightening nonlinear/steady tolerances stabilizes profiles; tiny steps cannot pass falsely and retry exhaustion is observable, with failed attempts preserved and excluded from successful steady evidence.
- [ ] #4 Integrated Debug and Release tests reject nonfinite states/actions/residuals and inspect actual compile flags.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User scope review: remove transient-accuracy work; compare implicit steady repeats against TASK-16 and focus numerical-setting/cost exploration on Re180 N64 tanh with a large-C stress case. No sweep values, error thresholds or production defaults have yet been approved.

User refinement: main settings sweep is van Driest at Re_tau=180, N=64, tanh mesh; large-C stress testing is a separate constant-C case. The assistant may select and refine numerical sweep ranges from collected evidence. Objective: reliable sustained steady convergence with stable final profiles at minimum measured wall-clock cost, not minimum step count. Implement transparent study scripts that invoke the standalone run_solver executable with saved configurations/commands; use a separate offline post-processing script, following the nonlinear verification example. Exact large-C value, comparison allowances and finite study budgets remain to be declared; sweep-range discretion does not authorize weakening solver acceptance contracts.
<!-- SECTION:NOTES:END -->
