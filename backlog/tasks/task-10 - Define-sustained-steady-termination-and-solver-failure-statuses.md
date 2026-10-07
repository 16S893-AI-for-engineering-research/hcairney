---
id: TASK-10
title: Define sustained steady termination and solver failure statuses
status: In Progress
assignee:
  - '@hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-07 04:26'
labels: []
milestone: m-1
dependencies:
  - TASK-9
references:
  - implementation_guide.md
  - DECISIONS.md
  - docs/task-9-molecular-transient.md
ordinal: 10000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.2–4.3 and 6.8; DECISIONS.md D13; TASK-9 molecular transient handoff.

Learning must not label a stopped transient or a tiny-step plateau as an equilibrium.

Agreed scope: add a C++ steady-solve capability for the unforced molecular operator, with explicit caller-supplied controls, sustained residual/profile-change acceptance, bounded advancement, and distinct failure/interruption reporting. Preserve TASK-9 transient API behavior. Use a dedicated steady result and an optional cancellation predicate; observer/programming exceptions continue to propagate.

Decisions resolved: maximum-norm profile change normalized by u_tau over fixed physical-time observation intervals; residual checked at the initial state and every accepted step; K consecutive complete qualifying intervals; no initial-state shortcut or partial-interval credit; stress reported rather than an additional acceptance gate; global time/attempt limits; convergence checked on the accepted step before declaring a simultaneously reached budget exhausted.

D13 qualification remains deferred, not an implementation blocker: tolerance, interval, window-count, timestep and budget values in tests/examples must be explicitly provisional and caller supplied, with no scientific defaults. TASK-12 owns broader refinement/calibration and later tasks own production qualification.

Scope guard: TASK-11 owns configuration/schema integration, runner execution, artifacts and output scheduling. Nonlinear/flow-dependent closure consistency, implicit solves and training failure handling are outside TASK-10. Preserve guide contracts and the milestone gate; passing software/numerical tests is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Steady acceptance uses both max_i(abs(R_i))/G <= residual_tolerance and max_i(abs(U_i(t)-U_i(t-DeltaT)))/u_tau <= profile_change_tolerance, with R from the current molecular discrete operator and u_tau=sqrt(G*h). Stress error, wall stress and bulk velocity are reported but stress and target-profile fit are not additional convergence gates.
- [ ] #2 Observation times are separated by a caller-supplied fixed physical-time interval in seconds, independent of step size and output observers. Steps land on observation boundaries. Profiles are compared at consecutive boundaries; incomplete final intervals do not count and profile change is unavailable until a full interval has completed.
- [ ] #3 Steady success requires K consecutive complete qualifying intervals. An interval qualifies only if residual passes at its starting state and every accepted state through its endpoint, and endpoint profile change passes. Any residual or profile-change violation resets the streak; a later residual recovery cannot restore credit for the violated interval. Even an initially converged state must demonstrate the full sustained window.
- [ ] #4 Caller controls require finite positive residual/profile-change tolerances and observation interval, an integer K >= 1, valid explicit timestep controls, a finite nonnegative maximum elapsed simulation time and a global step-attempt limit (zero allowed). Invalid inputs are distinct from numerical failure. No hidden scientific defaults are supplied; provisional fixture settings are identified as such.
- [ ] #5 Elapsed-time and step-attempt budgets apply to the entire solve, not separately to each observation interval. Tiny steps, state rounding plateaus, time attainment and incomplete windows cannot independently return steady success. A valid accepted step completing the qualifying window may succeed exactly at a limit; otherwise the precise exhausted limit is reported. Unrepresentable step or observation-time advancement reports time stagnation, never convergence.
- [ ] #6 A dedicated steady-solve result distinguishes steady_converged, invalid input, numerical failure, exhausted limits, time stagnation and interruption, without changing TASK-9 transient time-attainment semantics. Results retain achieved time, accepted/rejected counts, configured limits, precise stop reason/message, last accepted-state diagnostics, latest complete-interval profile change when available and current completed-interval streak. Unavailable diagnostics are explicit rather than fabricated zeros; invalid candidates are never committed.
- [ ] #7 An optional cancellation predicate is checked before advancement and between accepted steps. Cancellation returns interrupted with the last accepted state, available diagnostics and consumed budgets, without extra advancement. Observer/programming exceptions propagate rather than becoming numerical failure or interruption. Numerical convergence does not assert target fit or replay eligibility.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests objectively cover every acceptance criterion, including positive sustained convergence, streak reset/recovery, initially equilibrated states, tiny-step/rounded-state false positives, incomplete windows, zero/exact budgets, time stagnation, invalid controls, nonfinite candidate rejection, cancellation and propagated observer exceptions.
- [ ] #2 Relevant C++ tests pass in both Debug and Release, including existing TASK-9 regression tests; record exact commands and results in implementation notes before checking acceptance criteria.
- [ ] #3 Document the C++ API, metrics, interval/streak semantics, stop precedence, cancellation/exception behavior and diagnostic availability; update relevant guide/decision/handoff documentation without claiming D13 production calibration or physical-model validation.
- [ ] #4 Record provisional fixture values and their limited verification purpose, preserve TASK-11/TASK-12 and later-task ownership, and reconcile the implementation plan with the delivered solution before finalization.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review Transient.h/.cpp, Diagnostics.h/.cpp, molecular_transient_test.cpp and CMake test registration. Preserve existing transactional commits, diagnostic availability, observer exception behavior and transient API semantics. Keep this task C++-only and molecular/unforced.
2. Define dedicated steady controls, status/reason and result types, plus an optional synchronous cancellation predicate. Specify validation, unavailable fields, global counters and deterministic ordering: validate inputs and establish available initial diagnostics; check cancellation before further advancement; after a valid commit evaluate convergence before budget exhaustion. Do not catch arbitrary callback/programming exceptions.
3. Add focused test-first coverage for the convergence monitor: maximum-norm normalized profile change, fixed full intervals, inclusive thresholds, initial/start-state residual checks, every-accepted-state residual qualification, persistent interval invalidation, streak reset and K-interval acceptance. Use synthetic sequences for monitor edge cases that are hard to generate with a molecular trajectory; add end-to-end solver coverage separately.
4. Implement the interval/streak monitor with an owned previous-boundary profile, an interval residual-valid flag and explicit unavailable profile-change state. Keep convergence observation separate from user/output observers and require a full window even for an initially equilibrated state.
5. Integrate molecular forward-Euler advancement with exact observation/time-limit clipping, whole-solve attempt accounting and last-accepted-state diagnostics. Reuse existing numerical stepping internally where practical without changing the public transient contract; do not reset budgets or emit duplicate initial observer events at interval boundaries. Detect nonrepresentable time/observation advancement. Check cancellation before advancement and between accepted steps.
6. Add end-to-end verification using a known discrete molecular equilibrium and transient fixtures. Cover sustained success, tiny-step and rounded-state nonconvergence, initially converged input, partial final intervals, zero/exact time and attempt limits, convergence exactly at a limit, numerical failure/state preservation, invalid inputs, interruption, exception propagation and observer independence. Label all numerical settings provisional; distinguish discrete equilibrium from continuum laminar cell averages.
7. Run focused and full relevant C++ suites in Debug and Release, retaining TASK-9 regressions. Record commands, outcomes and any limitations. Do not infer physical-model validation or calibrated production tolerances from passing tests.
8. Document the agreed contract and provisional controls in task-specific documentation and relevant guide/decision references. Preserve TASK-11 schema/runner/artifact and TASK-12 calibration handoffs. Update task evidence and check AC/DoD only after verification; no source implementation is authorized by this planning-only update.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning-only update: user accepted the proposed stopping semantics and requested updated acceptance criteria, Definition of Done and implementation plan. Includes the subsequently recommended dedicated result/cancellation contract. No source edits or verification runs performed; task remains To Do and all implementation criteria remain unchecked.
<!-- SECTION:NOTES:END -->
