---
id: TASK-17
title: Add backward-Euler tridiagonal Picard advancement
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 21:57'
labels:
  - decision-needed
milestone: m-2
dependencies:
  - TASK-16
references:
  - implementation_guide.md
  - DECISIONS.md
ordinal: 17000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md Sections 4.2–4.4 and Phase 5; DECISIONS.md D6/D13.

Agreed design
- The production objective is the converged discrete steady profile, not an accurate physical transient. Adopt backward Euler with tridiagonal Picard iteration as the route to equilibrium; retain transient advancement for verification and preserve explicit mode. A large implicit step is not a guarantee of nonlinear convergence or transient accuracy.
- Limit this task to existing unforced, fixed physical coefficient fields, including all existing built-in modes. Share geometry, coefficient interpolation, closure, flux and diagnostics with the explicit path. Refresh shear and viscosity at every nonlinear iteration; do not alter coefficients, add damping to the model, or clip fields to rescue a solve.
- Start each attempted step from the last accepted velocity. Lag positive total face viscosities, solve the tridiagonal backward-Euler system, apply a caller-specified fixed velocity-relaxation factor in (0,1], and evaluate the actual nonlinear equation at the candidate.
- Accept using max(abs((U_candidate-U_old)/dt - R(U_candidate)))/G against a separate required Picard tolerance, where R is the shared spatial right-hand side with freshly evaluated closure. A linear-system residual, small iterate change, or fixed tolerance on the dt-multiplied residual is not sufficient. Preserve the separate sustained steady momentum-residual and profile-change checks.
- Use a simple iteration-count step controller: grow the next requested step conservatively after an easy accepted solve, otherwise retain it; reduce after iteration-limit rejection. Require initial/minimum/maximum steps, growth/reduction factors, an easy-convergence iteration threshold, and finite iteration/retry/whole-solve budgets. Growth factor 1 disables growth for fixed-cap transient checks. Numerical values remain explicit trial settings, not production defaults.
- Retry only failure to converge within the Picard iteration limit initially. Invalid input, invalid coefficients and numerical breakdown terminate with a meaningful failure. Rejection preserves accepted velocity and time; each retry starts from that state with a smaller step and a fresh Picard budget. Retry count means additional attempts after the initial attempt. All attempts consume the global attempt budget; failed-attempt iterations count toward total work.
- Retain exact landing on target times and fixed steady-observation boundaries, the existing elapsed-time budget and sustained-window rules. Boundary clipping must not itself shrink the controller's nominal requested step. Specify boundary-clipping versus minimum-retry-step behavior and limit precedence explicitly in the implementation contract; do not allow clipping to bypass bounded work or floating-point time-stagnation checks.
- Expose both implicit transient and steady paths through run_solver, with saved controls, accepted/rejected counts, nonlinear iteration totals, step and steady residuals, statuses and failure reasons. Distinguish failed-candidate information from diagnostics of the last accepted state.

Ownership and exclusions
TASK-17 implements the method and focused correctness tests. TASK-18 owns broad explicit/implicit steady agreement, transient refinement, nonlinear-tolerance sensitivity, clustered-grid/large-coefficient stress studies and production qualification. Picard tolerances, relaxation, step sizes/factors/thresholds and work budgets require evidence; this task must not adopt universal production settings. No new solver executable, flow-dependent callbacks, manufactured forcing, Newton/accelerated iteration, automatic relaxation tuning, physical-fit work or physical-model-validation claim.

Planning only: retain To Do and the TASK-16 dependency. TASK-16 remains ongoing and explicit-only. The design above is approved in discussion, but the implementation plan below requires user review before coding or running studies. TASK-16 completion supplies comparison cases, controls and timing evidence; do not bypass that gate.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Backward-Euler transient advancement and steady solving are available through run_solver for existing unforced fixed-coefficient modes; explicit configurations and behavior remain supported, and both methods share geometry, coefficient interpolation, closure, flux and diagnostics.
- [ ] #2 Each attempted step starts from the last accepted velocity and uses positive lagged total face viscosities in a correctly assembled tridiagonal system, with refreshed shear/viscosity and a fixed configurable velocity-relaxation factor. Molecular-only and single-cell limits are correct.
- [ ] #3 Step acceptance requires the freshly evaluated full backward-Euler residual max(abs((U_candidate-U_old)/dt-R(U_candidate)))/G to meet its separate configured tolerance. Tests reject premature acceptance after one lagged solve and distinguish step convergence from steady convergence; small increments or a linear-system solve alone cannot establish success.
- [ ] #4 The documented iteration-count controller grows only after an easy accepted solve, retains the requested step otherwise, and reduces on iteration-limit rejection, subject to explicit controls and bounds. Growth can be disabled. Target/observation clipping is correct and does not itself overwrite the nominal requested step; minimum-step and time-stagnation behavior is explicit and tested.
- [ ] #5 Rejected attempts leave accepted state/time unchanged. Bounded retries restart from that state with a reduced step and fresh iteration budget; retry count excludes the initial attempt, all attempts consume the global budget, and failed iterations are included in total work. Tests demonstrate rejection, successful reduced-step recovery and retry exhaustion.
- [ ] #6 Invalid input/coefficient and numerical breakdown terminate without coefficient modification or silent recovery. Meaningful statuses/reasons distinguish iteration-limit rejection, exhausted retries, minimum-step limitation, numerical failure, time stagnation and global limits; the last accepted state and available diagnostics are preserved.
- [ ] #7 The existing sustained steady monitor, exact observation boundaries, residual qualification, profile-change checks and elapsed-time limits remain effective. A converged implicit step, tiny timestep, target-time attainment or partial observation interval cannot falsely report equilibrium; observers receive accepted states only.
- [ ] #8 Saved configuration/results expose implicit controls, achieved time, accepted/rejected attempts, total nonlinear iterations including failed work, step and steady residuals, and failure reasons. Failed-candidate data is clearly separated from last-accepted-state diagnostics; strict configuration validation and explicit compatibility are tested.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 The user has reviewed and approved the implementation plan, TASK-16 is complete before implementation begins, and any material changes to the agreed method or scope have been reviewed.
- [ ] #2 Focused tests cover scalar/molecular limits, independent small-system comparisons on uniform and stretched meshes, nonlinear residual refresh including signed shear, relaxation, rejection rollback, reduced-step recovery, controller boundaries, limits/reporting and no false steady convergence.
- [ ] #3 Relevant existing and new tests pass in Debug and Release, including explicit/laminar regression coverage and runner configuration/output checks; commands and results are recorded without claiming physical validation.
- [ ] #4 DECISIONS.md D6/D13 and relevant solver/runner documentation describe the approved algorithm, exact controller/retry/limit semantics and separate step/steady residuals. Required trial controls are clearly distinguished from evidence-qualified production values; any artifact-schema change is documented.
- [ ] #5 Reproducible example configurations exercise implicit steady and transient modes, saved diagnostics and bounded failure reporting. A handoff identifies TASK-18 qualification needs and measured limitations without duplicating its full study or adopting production settings.
- [ ] #6 Implementation evidence and remaining limitations are presented for user review before task closure; no acceptance criterion is checked solely because code exists or a process exits successfully.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Proposed implementation plan for user review. Design is agreed; implementation is not yet authorized. Keep To Do and wait for TASK-16 completion as well as plan approval.

1. Review the completed TASK-16 handoff and current solver/configuration/artifact contracts. Inspect shared closure/flux operators, explicit advancement, sustained steady monitoring and existing tests. Record suitable comparison fixtures without repeating TASK-16 or broad TASK-18 qualification.
2. Specify the implicit control/result interfaces and strict run_solver configuration fields. Document residual normalization, fixed relaxation, controller rule, finite budgets, retry accounting, failure categories, minimum-step versus boundary-clipping behavior and simultaneous-limit precedence. Preserve explicit configuration compatibility and existing steady-monitor semantics. Select explicit test-only controls; seek review for any material departure from the agreed design.
3. Implement and test the lagged-viscosity tridiagonal assembly/solve using existing geometry and face closure data. Verify single-cell and molecular formulas, wall/centreline boundaries and independent small-system comparisons on uniform and stretched meshes. Validate coefficients, pivots and finite results without coefficient clipping or a new physical closure path.
4. Implement one bounded Picard attempt: initialize from the accepted state, refresh viscosity, solve, relax velocity, recompute the full nonlinear step residual and accept only on that residual. Add molecular one-solve, nonlinear one-lagged-solve rejection, signed-shear, relaxation and independently recomputed residual tests. Keep all candidate work private until validated acceptance.
5. Implement the shared bounded attempt/controller loop: initial/requested/capped steps, easy-solve growth, reduction/retry on iteration exhaustion, immutable accepted state on rejection, work accounting and precise failures. Test deterministic rollback/recovery/exhaustion, zero global budget, invalid controls, numerical breakdown, minimum-step limitation and floating-point stagnation. Ensure clipped boundary steps do not accidentally reset the nominal requested step.
6. Connect implicit transient advancement and steady solving to the existing observers, cancellation behavior, exact time boundaries and sustained steady monitor. Test endpoint/observation landing, accepted-state notifications, cancellation/limit ordering and separation of step convergence from equilibrium, including tiny-step and partial-window cases.
7. Integrate backward_euler mode into run_solver configuration parsing, dispatch and artifacts. Save all controls and work/residual/failure information with clear accepted-versus-failed-state labeling; add parser, runner and output checks plus reproducible small steady/transient/failure examples. Preserve explicit mode and existing artifacts where possible; document any required schema change.
8. Run relevant Debug/Release suites, including existing explicit/laminar tests, and record evidence. Update D6/D13 and solver/runner documentation during implementation to reflect approved behavior, not unqualified production constants. Prepare the TASK-18 handoff for broad method agreement, timestep/tolerance refinement, stress tests and cost-to-equilibrium assessment. Present results and limitations for review before closure.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning update following user discussion: approved backward-Euler/Picard steady-oriented advancement with simple iteration-count step growth and bounded reduction/retry, separate step/steady convergence checks, fixed configurable relaxation and explicit finite controls. Acceptance criteria and Definition of Done expanded; proposed implementation plan awaits user review. No implementation or qualification run authorized by this update; TASK-16 dependency and To Do status retained. Numerical constants remain evidence-dependent, with production qualification owned by TASK-18.
<!-- SECTION:NOTES:END -->
