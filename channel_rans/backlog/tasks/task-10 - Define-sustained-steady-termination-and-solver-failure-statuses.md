---
id: TASK-10
title: Define sustained steady termination and solver failure statuses
status: Done
assignee:
  - '@hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-07 04:35'
labels: []
milestone: m-1
dependencies:
  - TASK-9
references:
  - implementation_guide.md
  - DECISIONS.md
  - docs/task-9-molecular-transient.md
documentation:
  - docs/task-10-molecular-steady.md
modified_files:
  - CMakeLists.txt
  - include/channel_rans/Transient.h
  - src/Transient.cpp
  - tests/cpp/molecular_steady_test.cpp
  - docs/task-10-molecular-steady.md
  - docs/task-9-molecular-transient.md
  - README.md
  - implementation_guide.md
  - DECISIONS.md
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
- [x] #1 Steady acceptance uses both max_i(abs(R_i))/G <= residual_tolerance and max_i(abs(U_i(t)-U_i(t-DeltaT)))/u_tau <= profile_change_tolerance, with R from the current molecular discrete operator and u_tau=sqrt(G*h). Stress error, wall stress and bulk velocity are reported but stress and target-profile fit are not additional convergence gates.
- [x] #2 Observation times are separated by a caller-supplied fixed physical-time interval in seconds, independent of step size and output observers. Steps land on observation boundaries. Profiles are compared at consecutive boundaries; incomplete final intervals do not count and profile change is unavailable until a full interval has completed.
- [x] #3 Steady success requires K consecutive complete qualifying intervals. An interval qualifies only if residual passes at its starting state and every accepted state through its endpoint, and endpoint profile change passes. Any residual or profile-change violation resets the streak; a later residual recovery cannot restore credit for the violated interval. Even an initially converged state must demonstrate the full sustained window.
- [x] #4 Caller controls require finite positive residual/profile-change tolerances and observation interval, an integer K >= 1, valid explicit timestep controls, a finite nonnegative maximum elapsed simulation time and a global step-attempt limit (zero allowed). Invalid inputs are distinct from numerical failure. No hidden scientific defaults are supplied; provisional fixture settings are identified as such.
- [x] #5 Elapsed-time and step-attempt budgets apply to the entire solve, not separately to each observation interval. Tiny steps, state rounding plateaus, time attainment and incomplete windows cannot independently return steady success. A valid accepted step completing the qualifying window may succeed exactly at a limit; otherwise the precise exhausted limit is reported. Unrepresentable step or observation-time advancement reports time stagnation, never convergence.
- [x] #6 A dedicated steady-solve result distinguishes steady_converged, invalid input, numerical failure, exhausted limits, time stagnation and interruption, without changing TASK-9 transient time-attainment semantics. Results retain achieved time, accepted/rejected counts, configured limits, precise stop reason/message, last accepted-state diagnostics, latest complete-interval profile change when available and current completed-interval streak. Unavailable diagnostics are explicit rather than fabricated zeros; invalid candidates are never committed.
- [x] #7 An optional cancellation predicate is checked before advancement and between accepted steps. Cancellation returns interrupted with the last accepted state, available diagnostics and consumed budgets, without extra advancement. Observer/programming exceptions propagate rather than becoming numerical failure or interruption. Numerical convergence does not assert target fit or replay eligibility.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests objectively cover every acceptance criterion, including positive sustained convergence, streak reset/recovery, initially equilibrated states, tiny-step/rounded-state false positives, incomplete windows, zero/exact budgets, time stagnation, invalid controls, nonfinite candidate rejection, cancellation and propagated observer exceptions.
- [x] #2 Relevant C++ tests pass in both Debug and Release, including existing TASK-9 regression tests; record exact commands and results in implementation notes before checking acceptance criteria.
- [x] #3 Document the C++ API, metrics, interval/streak semantics, stop precedence, cancellation/exception behavior and diagnostic availability; update relevant guide/decision/handoff documentation without claiming D13 production calibration or physical-model validation.
- [x] #4 Record provisional fixture values and their limited verification purpose, preserve TASK-11/TASK-12 and later-task ownership, and reconcile the implementation plan with the delivered solution before finalization.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve the TASK-9 transient API while adding dedicated steady controls, progress, status/reason, result, observer and cancellation types in Transient.h.
2. Implement a reusable sustained-window monitor for normalized maximum profile change, every-state residual qualification, complete fixed-time intervals, streak reset and K-interval acceptance.
3. Integrate transactional molecular forward-Euler steady advancement with exact observation/end clipping, global time and attempt accounting, candidate validation, time-stagnation detection and deterministic convergence/cancellation/limit precedence.
4. Add focused synthetic-monitor and end-to-end one-cell tests for success, reset/recovery, initial equilibrium, rounded plateaus, partial intervals, limits, invalid/numerical paths, observer independence, cancellation and exception propagation.
5. Run the full C++ suite in fresh Debug and Release builds, preserving TASK-9 regressions.
6. Document the API and semantics in a task-specific guide and update README, implementation guide, D13 and the TASK-9 handoff without claiming calibration or validation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning-only update: user accepted the proposed stopping semantics and requested updated acceptance criteria, Definition of Done and implementation plan. Includes the subsequently recommended dedicated result/cancellation contract. No source edits or verification runs performed; task remains To Do and all implementation criteria remain unchecked.

Implemented the dedicated C++ molecular steady API and reusable sustained monitor. The monitor uses inclusive normalized residual/profile gates, invalidates an interval on any accepted-state residual failure, and requires complete consecutive intervals. Solver advancement is transactional, clips to observation and global elapsed boundaries, reports dedicated limit/failure/interruption statuses, and leaves TASK-9 transient behavior unchanged.

Verification (GCC 8.5.0, CMake 3.26.5):
- `cmake -S . -B build/task-10-debug -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON -DCHANNEL_RANS_BUILD_PYTHON=OFF && cmake --build build/task-10-debug -j2 && ctest --test-dir build/task-10-debug --output-on-failure` — 10/10 passed.
- `cmake -S . -B build/task-10-release -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON -DCHANNEL_RANS_BUILD_PYTHON=OFF && cmake --build build/task-10-release -j2 && ctest --test-dir build/task-10-release --output-on-failure` — 10/10 passed.
- After extending diagnostic-unavailability and observer-independence coverage, focused Debug and Release reruns with `ctest --test-dir build/task-10-{debug,release} --output-on-failure -R channel_rans.molecular_\(steady\|transient\)` each passed 2/2.
- `git diff --check` passed.

All fixture tolerances, intervals, timesteps and budgets are explicitly provisional software-verification values. Passing evidence verifies the specified discrete/software contracts only; it does not resolve D13 calibration, establish mesh adequacy, validate the physical model, assert target fit, or confer replay eligibility. TASK-11/TASK-12 and later nonlinear/production ownership remain unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented sustained molecular steady termination without changing the TASK-9 transient contract. Added caller-required controls, dedicated steady progress/status/reason/result types, optional cancellation, a reusable residual/profile interval monitor, and transactional forward-Euler advancement with exact observation boundaries, global limits, stagnation handling and convergence-before-limit precedence. Added focused monitor and end-to-end tests plus complete API/semantics documentation and guide/decision handoffs. Fresh Debug and Release builds each passed all 10 CTest tests, including molecular transient regressions; final focused steady/transient reruns passed 2/2 in both configurations, and `git diff --check` passed. Settings remain provisional verification fixtures, not D13 calibration or physical validation.
<!-- SECTION:FINAL_SUMMARY:END -->
