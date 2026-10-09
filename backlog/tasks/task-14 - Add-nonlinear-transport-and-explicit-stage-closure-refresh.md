---
id: TASK-14
title: Add nonlinear transport and explicit-stage closure refresh
status: In Progress
assignee:
  - '@hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 18:19'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-13
references:
  - implementation_guide.md
ordinal: 14000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.1–4.3.

Agreed scope: extend forward Euler to nonlinear mixing-length transport with fixed prescribed coefficients, including transient and sustained-steady APIs, standalone runner execution, and consistent diagnostics/artifacts. Forward Euler has one stage per step; no new multi-stage method is required. Use a shared transport calculation with C=0 as the molecular case, preserving existing molecular interfaces where useful.

Preserve TASK-13 representation: interpolate cell-centred C with distance weights, then ell_face=y_face*C_face. Hold C fixed until explicitly replaced; never clip, damp, or reduce prescribed actions to obtain convergence. Refresh shear, eddy viscosity, and the state-dependent timestep bound every step, and validate candidate fields/diagnostics before commit.

Use the nonlinear flux derivative nu+2*ell^2*abs(s) in interior conductances, the existing molecular wall conductance, and zero centreline conductance. This current-state bound is not a universal nonlinear stability guarantee. Keep caller-supplied safety factor, timestep cap, and finite work budgets; retain no-retry failure behaviour initially. If tests establish a need for extra acceptance safeguards or retries, bring the evidence and proposed contract change for review before adding them.

Remaining evidence decisions (D6/D13): establish case-specific nonlinear safety factors and timestep caps through focused stress and timestep-reduction tests. The molecular factor 0.8 may be a trial value, not an adopted nonlinear default. Explicitly examine large-C starts from zero shear, where the initial bound is molecular. Distinguish stability from temporal accuracy, steady stopping tolerances, and work budgets; no hidden scientific defaults or universal production settings are selected here.

Scope guard: broad nonlinear reference/mesh qualification belongs to TASK-16; backward Euler with converged Picard updates belongs to TASK-17; production settings belong to TASK-18. Flow-dependent policy feedback belongs to TASK-44/TASK-45. Focused test success is numerical verification, not physical-model validation. This update records scope and planning only; implementation has not started.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nonlinear flux is nu*s + ell^2*abs(s)*s using the TASK-13 face representation; eddy viscosity is finite and nonnegative for accepted states, including signed shear. Turbulent wall flux is zero and centreline total flux is exactly zero.
- [ ] #2 Forward Euler refreshes shear, eddy viscosity, and the timestep bound from each current step state. Interior conductance is (nu+2*ell^2*abs(s))/centre_distance, wall conductance is nu/wall_centre_distance, and centreline conductance is zero; dt_bound=min_i(width_i/(c_left+c_right)). Independently checked uniform, stretched, and single-cell cases verify the calculation and refresh behaviour.
- [ ] #3 Each step respects the caller-supplied safety factor times the refreshed bound, a positive timestep cap, and the remaining integration/observation interval. No hidden defaults are introduced. Candidate velocity, closure fields, and diagnostics are validated before commit; numerical rejection terminates without retry and preserves the last accepted state, time, and diagnostic availability.
- [ ] #4 Focused tests cover zero C, constant-versus-identical-prescribed parity, large C with turbulent transport demonstrably dominant, spatially varying C including neighbouring zero/nonzero values, signed/sign-changing shear, and zero-velocity large-C starts. The declared matrix spans uniform and stretched meshes and the single-cell boundary case; prescribed coefficients remain unchanged throughout successful and failed solves.
- [ ] #5 Case-specific safety factors, caps, and finite budgets are documented with reproducible stress tests and representative timestep-reduction evidence. Tests distinguish stable advancement from temporal accuracy and demonstrate numerical failure, attempt/time-budget exhaustion where applicable, and binary64 time stagnation without false success. No universal nonlinear safety claim is inferred from the local bound or molecular calibration.
- [ ] #6 Nonlinear diagnostics use the same flux/closure as advancement. Independent checks verify momentum balance and nonnegative discrete transport dissipation for signed shear; energy checks account for pressure work and the forward-Euler finite-step contribution rather than requiring total energy to decrease under pressure forcing.
- [ ] #7 Both transient and sustained-steady explicit APIs support fixed coefficient fields. Steady success retains the existing residual plus profile-change tests over complete consecutive observation intervals, with global budgets and no tiny-step or initial-state shortcut; reaching a target time is not reported as steady convergence.
- [ ] #8 The standalone runner executes laminar, constant, prescribed, and van_driest coefficient modes supported by TASK-13. Output stress, residual, and dissipation describe the actual nonlinear solve, and any added closure fields have documented locations/units and schema compatibility. C=0 recovers existing molecular behaviour and regression evidence.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused nonlinear tests, relevant runner/artifact tests, and existing molecular regressions pass in Debug and Release; exact commands, build details, and outcomes are recorded in implementation notes.
- [ ] #2 A reproducible focused test report records mesh/physics/coefficient/initial-state cases, tested safety factors and caps, stopping controls and finite budgets, timestep-reduction results, and observed failures/limitations. Quantitative checks have justified tolerances; no automatic rebaselining or claim of physical-model validation is made.
- [ ] #3 DECISIONS.md D6/D13 and the relevant guide/API/configuration/artifact documentation reflect the implemented rules and case-limited evidence, distinguish stability from accuracy and stopping criteria, and retain the TASK-16/17/18 and TASK-44/45 handoffs.
- [ ] #4 Runner examples and output-schema compatibility decisions are documented and tested; prescribed actions are never changed for solver recovery and existing molecular regression expectations are preserved unless a change is separately reviewed.
- [ ] #5 The implementation plan matches the delivered work, every acceptance criterion is linked to objective evidence, and any proposed retry/additional-safeguard or other scope change has been reviewed before implementation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Recheck current coefficient, flux, diagnostic, transient/steady, runner, and artifact interfaces and existing regression contracts. Define the shared transport/closure result and a compatibility approach for molecular APIs. Document any proposed output fields and schema treatment before changing outputs.
2. Declare the focused test matrix and expected identities before implementation: C=0, constant/prescribed parity, turbulent-dominant large C, spatial variation, signed shear, zero-velocity large-C starts, uniform/stretched/single-cell geometry, and finite failure budgets. Specify quantitative comparison rules and a small safety-factor/cap sweep; treat 0.8 only as an initial trial. Keep broad continuum-reference and mesh studies out of this task.
3. Add focused tests and implement the shared nonlinear face flux/closure using CoefficientField interpolation. Preserve wall/centreline contracts and reject unrepresentable arithmetic without altering C. Extend momentum and energy diagnostics, independently checking dissipative transport, pressure work, and the separate finite-step Euler energy term.
4. Add independently evaluated conductance-bound and refresh tests; implement the current-state derivative-based bound and recompute it each forward-Euler step. Extend transient advancement with required caller controls, candidate validation before commit, existing observer/status semantics, and no retries. Test rollback, exhausted attempts, invalid/nonfinite arithmetic, and time stagnation.
5. Extend sustained-steady advancement using the same transport and timestep calculation. Preserve complete-window residual/profile-change monitoring, global budgets, cancellation/observer behaviour, and distinction between target-time attainment and convergence. Test that tiny steps and initially qualifying states cannot bypass the steady contract.
6. Enable the TASK-13 coefficient modes in standalone execution, connect nonlinear diagnostics and artifacts, and add end-to-end transient/steady tests plus runnable examples. Verify laminar/C=0 compatibility and constant/prescribed parity through the public path.
7. Run the declared stress and timestep-reduction cases, including zero-shear starts and stretched-grid large-C cases. Separate stability, temporal error, stopping error, and work limits; record case-specific usable controls and limitations. If the proposed controls are inadequate, pause for review of additional safeguards/retries rather than silently changing acceptance rules or clipping coefficients.
8. Run focused and existing regression suites in Debug and Release. Record reproducible evidence, update decision/API/configuration/artifact documentation and task notes, and map results to acceptance criteria. Leave broad nonlinear qualification, implicit stepping, production calibration, and flow-dependent feedback to their existing owner tasks.
<!-- SECTION:PLAN:END -->
