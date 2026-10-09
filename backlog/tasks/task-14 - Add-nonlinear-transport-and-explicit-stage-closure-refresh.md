---
id: TASK-14
title: Add nonlinear transport and explicit-stage closure refresh
status: In Progress
assignee:
  - '@hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 18:28'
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
- [x] #1 Nonlinear flux is nu*s + ell^2*abs(s)*s using the TASK-13 face representation; eddy viscosity is finite and nonnegative for accepted states, including signed shear. Turbulent wall flux is zero and centreline total flux is exactly zero.
- [x] #2 Forward Euler refreshes shear, eddy viscosity, and the timestep bound from each current step state. Interior conductance is (nu+2*ell^2*abs(s))/centre_distance, wall conductance is nu/wall_centre_distance, and centreline conductance is zero; dt_bound=min_i(width_i/(c_left+c_right)). Independently checked uniform, stretched, and single-cell cases verify the calculation and refresh behaviour.
- [x] #3 Each step respects the caller-supplied safety factor times the refreshed bound, a positive timestep cap, and the remaining integration/observation interval. No hidden defaults are introduced. Candidate velocity, closure fields, and diagnostics are validated before commit; numerical rejection terminates without retry and preserves the last accepted state, time, and diagnostic availability.
- [x] #4 Focused tests cover zero C, constant-versus-identical-prescribed parity, large C with turbulent transport demonstrably dominant, spatially varying C including neighbouring zero/nonzero values, signed/sign-changing shear, and zero-velocity large-C starts. The declared matrix spans uniform and stretched meshes and the single-cell boundary case; prescribed coefficients remain unchanged throughout successful and failed solves.
- [x] #5 Case-specific safety factors, caps, and finite budgets are documented with reproducible stress tests and representative timestep-reduction evidence. Tests distinguish stable advancement from temporal accuracy and demonstrate numerical failure, attempt/time-budget exhaustion where applicable, and binary64 time stagnation without false success. No universal nonlinear safety claim is inferred from the local bound or molecular calibration.
- [x] #6 Nonlinear diagnostics use the same flux/closure as advancement. Independent checks verify momentum balance and nonnegative discrete transport dissipation for signed shear; energy checks account for pressure work and the forward-Euler finite-step contribution rather than requiring total energy to decrease under pressure forcing.
- [x] #7 Both transient and sustained-steady explicit APIs support fixed coefficient fields. Steady success retains the existing residual plus profile-change tests over complete consecutive observation intervals, with global budgets and no tiny-step or initial-state shortcut; reaching a target time is not reported as steady convergence.
- [x] #8 The standalone runner executes laminar, constant, prescribed, and van_driest coefficient modes supported by TASK-13. Output stress, residual, and dissipation describe the actual nonlinear solve, and any added closure fields have documented locations/units and schema compatibility. C=0 recovers existing molecular behaviour and regression evidence.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused nonlinear tests, relevant runner/artifact tests, and existing molecular regressions pass in Debug and Release; exact commands, build details, and outcomes are recorded in implementation notes.
- [x] #2 A reproducible focused test report records mesh/physics/coefficient/initial-state cases, tested safety factors and caps, stopping controls and finite budgets, timestep-reduction results, and observed failures/limitations. Quantitative checks have justified tolerances; no automatic rebaselining or claim of physical-model validation is made.
- [x] #3 DECISIONS.md D6/D13 and the relevant guide/API/configuration/artifact documentation reflect the implemented rules and case-limited evidence, distinguish stability from accuracy and stopping criteria, and retain the TASK-16/17/18 and TASK-44/45 handoffs.
- [x] #4 Runner examples and output-schema compatibility decisions are documented and tested; prescribed actions are never changed for solver recovery and existing molecular regression expectations are preserved unless a change is separately reviewed.
- [x] #5 The implementation plan matches the delivered work, every acceptance criterion is linked to objective evidence, and any proposed retry/additional-safeguard or other scope change has been reviewed before implementation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve laminar v1 artifacts; publish a v2 face schema for non-laminar runs with total flux and face eddy viscosity. 2. Add shared coefficient-aware flux, diagnostics and derivative bound, retaining molecular wrappers. 3. Reuse transient and steady loops with fixed coefficient input, refreshed bound and candidate validation before commit; do not retry or alter C. 4. Enable runner modes and add independent algebraic, timestep, steady, budget, rollback, temporal-reduction and runner tests. 5. Run Debug/Release regression suites and document local evidence, schema compatibility and limits.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implementation now delivered (the last sentence in the historical description predates this work). AC 1/2/4: tests/cpp/nonlinear_transport_test.cpp independently evaluates flux, wall/centreline, signed shear, zero/variable/constant C, uniform/tanh/single-cell bounds and refresh. AC 3/5: same test exercises zero-shear large-C starts, candidate rollback, budgets, stagnation and cap reduction; docs/task-14-nonlinear-explicit.md gives controls, results and limitations. AC 6: independent momentum/dissipation/pressure-work/Euler-energy identity assertions. AC 7: same test verifies K=2 complete steady windows, elapsed limit; tests/runner_integration.py verifies public steady output. AC 8: runner integration verifies all four modes, v1/v2 schema and nonlinear two-cell flux parity; molecular regression unchanged. No new acceptance safeguard, retries, clipping or production default.

Validation: cmake -S . -B build/task14-debug -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON; cmake --build build/task14-debug -j4; ctest --test-dir build/task14-debug --output-on-failure -j4: 18/18 pass (21.86 s). Repeat with build/task14-release and Release: 18/18 pass (2.88 s). GCC C++17 Linux; example configs/nonlinear_fixed_time.json exited 0 in a fresh /tmp output; git diff --check clean. Reduction values and bounded failure cases are recorded in docs/task-14-nonlinear-explicit.md; not a physical validation.

Additional public-path evidence: tests/runner_integration.py now independently reconstructs final two-cell residual and dissipation from CSV face stresses and velocities for laminar, constant and prescribed; reran Debug/Release runner_integration: 1/1 pass in each.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented fixed-C nonlinear explicit transport, refreshed step bounds, transient/steady solves and v2 runner artifacts while preserving molecular v1. Independent nonlinear, runner and molecular regression tests pass (18/18 Debug and Release); local controls and limitations are documented in docs/task-14-nonlinear-explicit.md.
<!-- SECTION:FINAL_SUMMARY:END -->
