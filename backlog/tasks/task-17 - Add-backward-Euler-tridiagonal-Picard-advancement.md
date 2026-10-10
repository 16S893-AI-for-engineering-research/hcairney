---
id: TASK-17
title: Add backward-Euler tridiagonal Picard advancement
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 03:03'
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
- Fixed physical C does not imply fixed eddy viscosity: nu_t=ell^2*abs(shear) depends on the unknown new velocity. A lagged linear solve is exact only for its supplied viscosity; Picard iterations seek consistency with the newly computed velocity while U_old stays fixed throughout the attempt. One iteration may suffice if the full residual passes; molecular-only flow with relaxation 1 should require one linear solve up to numerical precision.
- Start each attempted step from the last accepted velocity. Lag positive total face viscosities, solve the tridiagonal backward-Euler system, apply a caller-specified fixed velocity-relaxation factor in (0,1], and evaluate the actual nonlinear equation at the candidate.
- Accept using max(abs((U_candidate-U_old)/dt - R(U_candidate)))/G against a separate required Picard tolerance, where R is the shared spatial right-hand side with freshly evaluated closure. A linear-system residual, small iterate change, or fixed tolerance on the dt-multiplied residual is not sufficient. Preserve the separate sustained steady momentum-residual and profile-change checks.
- Use a simple iteration-count step controller: grow the next requested step conservatively after an easy accepted solve, otherwise retain it; reduce after iteration-limit rejection. Require positive initial/maximum steps, growth/reduction factors, an easy-convergence iteration threshold, and finite iteration/retry/whole-solve budgets. Do not introduce a configurable minimum timestep or minimum-step failure category: bounded retries, the global attempt budget and floating-point time-stagnation checks provide the required protection. Growth factor 1 disables growth for fixed-cap transient checks. Numerical values remain explicit trial settings, not production defaults.
- Retry only failure to converge within the Picard iteration limit initially. Invalid input, invalid coefficients and numerical breakdown terminate with a meaningful failure. Rejection preserves accepted velocity and time; each retry starts from that state with a smaller step and a fresh Picard budget. Retry count means additional attempts after the initial attempt. All attempts consume the global attempt budget; failed-attempt iterations count toward total work.
- Retain exact landing on target times, fixed steady-observation boundaries and the simulated elapsed-time limit, plus existing sustained-window rules. A boundary-clipped timestep is shortened to land on a required time, not a spatial boundary or a separate limit. Example: t=9.7 s, requested dt=1 s, next observation at 10 s gives actual dt=0.3 s. Clipping alone does not change the nominal requested step. After acceptance, retain that request unless the solve was easy; an easy solve grows the nominal request subject to the maximum, including when the actual step was clipped.
- On iteration-limit rejection, reduce from the actual attempted dt, not the larger nominal request, and replace the nominal request with that reduced value. Thus a failed 1 s boundary-clipped attempt from a nominal 10 s request retries at 0.5 s for reduction factor 0.5, rather than repeating the same 1 s attempt. Retry from the unchanged accepted state with a fresh iteration budget; subdivision of a boundary-clipped step is allowed. There is no minimum-step floor or special below-minimum exception. Every actual step must advance floating-point time; reduction underflow or inability to advance time terminates as time stagnation. All attempts remain budgeted.
- Limit precedence: validate inputs before advancement; invalid coefficients and numerical breakdown terminate immediately and are not retried. After a validated accepted step, commit the state, update diagnostics and the steady monitor, and notify observers of the accepted state. Completed target-time success (transient mode) or sustained steady success wins over simultaneous limits. Otherwise check cancellation, applicable time limits, then the global attempt budget before further work. Reaching an elapsed-time limit without the required full steady observation windows is not steady success.
- After an iteration-limit rejection, do not commit state/time or notify accepted-state observers. Before retrying, check cancellation, applicable time limits, global attempt budget, retry allowance, then reduced-step time-stagnation checks, in that order. Report the first applicable stop reason while separately retaining the failed attempt's iteration-limit reason and available residual. Preserve existing time-limit meanings; document ordering among applicable time limits in the runner/API contract.
- Expose both implicit transient and steady paths through run_solver, with saved controls, accepted/rejected counts, nonlinear iteration totals, step and steady residuals, statuses and failure reasons. Distinguish failed-candidate information from diagnostics of the last accepted state.

Ownership and exclusions
TASK-17 implements the method and focused correctness tests. TASK-18 owns broad explicit/implicit steady agreement, transient refinement, nonlinear-tolerance sensitivity, clustered-grid/large-coefficient stress studies and production qualification. Picard tolerances, relaxation, step sizes/factors/thresholds and work budgets require evidence; this task must not adopt universal production settings. No new solver executable, flow-dependent callbacks, manufactured forcing, Newton/accelerated iteration, automatic relaxation tuning, physical-fit work or physical-model-validation claim.

Planning only: retain To Do and the TASK-16 dependency. TASK-16 is now Done; its explicit-only study supplies comparison cases, controls and timing evidence in docs/task-16-nonlinear-study.md. The user requested this task-only update to record the discussion, including removal of the configurable minimum step. No source edits or studies are authorized yet; implementation-plan approval remains required before implementation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Backward-Euler transient advancement and steady solving are available through run_solver for existing unforced fixed-coefficient modes; explicit configurations and behavior remain supported, and both methods share geometry, coefficient interpolation, closure, flux and diagnostics.
- [ ] #2 Each attempted step starts from the last accepted velocity and uses positive lagged total face viscosities in a correctly assembled tridiagonal system, with refreshed shear/viscosity and a fixed configurable velocity-relaxation factor. Molecular-only and single-cell limits are correct. With relaxation 1, molecular-only tests demonstrate acceptance after one linear solve up to numerical precision; nonlinear iteration does not advance time or change U_old within an attempt.
- [ ] #3 Step acceptance requires the freshly evaluated full backward-Euler residual max(abs((U_candidate-U_old)/dt-R(U_candidate)))/G to meet its separate configured tolerance. Tests reject premature acceptance after one lagged solve and distinguish step convergence from steady convergence; small increments or a linear-system solve alone cannot establish success.
- [ ] #4 The iteration-count controller grows the nominal request only after easy acceptance, subject to the maximum, and otherwise retains it after acceptance. Growth can be disabled. Target/observation/elapsed-time clipping alone preserves the nominal request; iteration-limit rejection replaces it with a reduction of the actual attempted step. No configurable minimum step or minimum-step failure is introduced. Tests cover clipped acceptance, clipped-step rejection/subdivision, reduction underflow and floating-point time stagnation, without bypassing work budgets.
- [ ] #5 Rejected attempts leave accepted state/time unchanged. Bounded retries restart from that state with a reduced step and fresh iteration budget; retry count excludes the initial attempt, all attempts consume the global budget, and failed iterations are included in total work. Tests demonstrate rejection, successful reduced-step recovery and retry exhaustion.
- [ ] #6 Invalid input/coefficient and numerical breakdown terminate without coefficient modification or silent recovery. Meaningful statuses/reasons distinguish iteration-limit rejection, exhausted retries, numerical failure, time stagnation and global limits; the last accepted state and available diagnostics are preserved. Tests verify the documented precedence: completed success after valid acceptance, otherwise cancellation, applicable time limits, global attempt budget, then (for iteration-limit retries) retry allowance and time-stagnation checks. Failed-attempt reasons/residuals remain separate from the final stop reason.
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
Proposed implementation plan for user review. Design is agreed; implementation is not yet authorized. Keep To Do pending implementation-plan approval; TASK-16 is now Done. This update authorizes task documentation only, not source edits or studies.

1. Review the completed TASK-16 handoff and current solver/configuration/artifact contracts. Inspect shared closure/flux operators, explicit advancement, sustained steady monitoring and existing tests. Record suitable comparison fixtures without repeating TASK-16 or broad TASK-18 qualification.
2. Specify the implicit control/result interfaces and strict run_solver configuration fields. Document residual normalization, fixed relaxation, controller rule, finite budgets, retry accounting, failure categories, the absence of a minimum-step setting, time-boundary clipping, retry reduction from actual attempted dt, and the agreed success/cancellation/time/global-budget/retry/stagnation precedence. Preserve explicit configuration compatibility and existing steady-monitor semantics. Select explicit test-only controls; seek review for any material departure from the agreed design.
3. Implement and test the lagged-viscosity tridiagonal assembly/solve using existing geometry and face closure data. Verify single-cell and molecular formulas, wall/centreline boundaries and independent small-system comparisons on uniform and stretched meshes. Validate coefficients, pivots and finite results without coefficient clipping or a new physical closure path.
4. Implement one bounded Picard attempt: initialize from the accepted state, refresh viscosity, solve, relax velocity, recompute the full nonlinear step residual and accept only on that residual. Add molecular one-solve with relaxation 1, nonlinear one-lagged-solve rejection when the refreshed residual fails, signed-shear, relaxation and independently recomputed residual tests. Keep all candidate work private until validated acceptance.
5. Implement the shared bounded attempt/controller loop: initial/requested/capped steps, easy-solve growth, reduction/retry on iteration exhaustion, immutable accepted state on rejection, work accounting and precise failures. Test deterministic rollback/recovery/exhaustion, zero global budget, invalid controls, numerical breakdown, reduction underflow and floating-point stagnation. Do not add a minimum-step control or failure status. Test that clipping alone preserves the nominal request, easy acceptance grows that request subject to the maximum, and rejection replaces it with a reduction of the actual attempted step. Include rejection and successful subdivision after time-boundary clipping.
6. Connect implicit transient advancement and steady solving to the existing observers, cancellation behavior, exact time boundaries and sustained steady monitor. Test endpoint/observation landing, accepted-state notifications, success on the final permitted attempt, simultaneous cancellation/time/global-budget/retry/stagnation ordering, and separation of step convergence from equilibrium, including tiny-step and partial-window cases.
7. Integrate backward_euler mode into run_solver configuration parsing, dispatch and artifacts. Save all controls and work/residual/failure information with clear accepted-versus-failed-state labeling; add parser, runner and output checks plus reproducible small steady/transient/failure examples. Preserve explicit mode and existing artifacts where possible; document any required schema change.
8. Run relevant Debug/Release suites, including existing explicit/laminar tests, and record evidence. Update D6/D13 and solver/runner documentation during implementation to reflect approved behavior, not unqualified production constants. Prepare the TASK-18 handoff for broad method agreement, timestep/tolerance refinement, stress tests and cost-to-equilibrium assessment. Present results and limitations for review before closure.

User approved implementation on 2026-10-10 by asking to go ahead. Execute the eight recorded steps; use a separate implicit API with shared spatial operators and sustained monitor, preserving explicit interfaces.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning update following user discussion: approved backward-Euler/Picard steady-oriented advancement with simple iteration-count step growth and bounded reduction/retry, separate step/steady convergence checks, fixed configurable relaxation and explicit finite controls. Acceptance criteria and Definition of Done expanded; proposed implementation plan awaits user review. No implementation or qualification run authorized by this update; TASK-16 dependency and To Do status retained. Numerical constants remain evidence-dependent, with production qualification owned by TASK-18.

User-requested task-only update following readiness review and solver discussion: explain why velocity-dependent viscosity requires Picard consistency checks, while a molecular solve with relaxation 1 can finish in one iteration. Remove the previously required configurable minimum timestep and minimum-step failure; retry/global budgets and time-stagnation checks remain. Record time-boundary clipping terminology, preserve the nominal request under clipping alone, reduce retries from the actual failed dt, and record completed-success/cancellation/time/global-budget/retry/stagnation precedence. This supersedes the earlier minimum-step proposal, including its below-minimum boundary exception. TASK-16 is Done and its dependency is retained. Description, acceptance criteria and proposed plan are aligned; no source or decision-register edits, studies, criterion completion or implementation authorization are part of this update. Exact configuration/result field names and any artifact-schema change remain implementation-contract work; production qualification stays with TASK-18.

Implementation authorized by current user request; TASK-16 completed and handoff reviewed.
<!-- SECTION:NOTES:END -->
