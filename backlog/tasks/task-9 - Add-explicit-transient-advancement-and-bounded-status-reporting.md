---
id: TASK-9
title: Add explicit transient advancement and bounded status reporting
status: Done
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-07 03:45'
labels: []
milestone: m-1
dependencies:
  - TASK-8
references:
  - implementation_guide.md
documentation:
  - docs/task-9-molecular-transient.md
modified_files:
  - CMakeLists.txt
  - DECISIONS.md
  - README.md
  - implementation_guide.md
  - docs/task-9-molecular-transient.md
  - include/channel_rans/Transient.h
  - src/Transient.cpp
  - tests/cpp/molecular_transient_test.cpp
ordinal: 9000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.2; 7 Phase 2.

Transient integration is a numerical route to equilibrium and a verification capability, never an RL trajectory. The following specification was agreed in the pre-implementation discussion; implementation has not started.

## Scope and ownership

TASK-9 implements and tests the C++ molecular, unforced transient API only. Preserve cell-average state and the existing wall/centreline flux contracts. TASK-10 owns sustained steady termination; TASK-11 owns strict JSON/schema extensions, runner integration, profile file loading/artifact provenance, and configurable output scheduling. Leave the existing configuration schema unchanged here. Nonlinear explicit stability belongs to TASK-14 and backward Euler/Picard to TASK-17. Do not interpret target-time attainment as steady convergence.

## Explicit method and controls (D6/D13)

Use forward Euler without an adaptive error controller or retries. Derive a conservative monotonicity/stability bound from the actual nonuniform molecular operator:

    dt_bound = min_i(width_i / (c_left_i + c_right_i))

Interior conductances are nu divided by the corresponding centre distance; the wall conductance is nu/y_0 and the centreline conductance is zero. This is a sufficient conservative bound, not a claim of the largest linearly stable timestep. Cover the single-cell case.

Require caller-supplied finite 0 < safety_factor <= 1, a finite positive timestep cap, and a step-attempt budget, with no hidden defaults. Limit each step by safety_factor * dt_bound, the timestep cap, and remaining time. Test/example factors, caps and budgets are provisional, not qualified production settings. Scientific numerical values remain evidence-driven.

## Initialization

Support zero, analytic continuum laminar cell averages, and supplied profiles. Laminar initialization is not the discrete operator equilibrium and need not remain unchanged under advancement with the current wall approximation.

A supplied profile is an owned copy of exactly N finite cell-average velocities, including signed values. The caller is responsible for matching the current mesh: a bare vector cannot establish mesh provenance. No implicit interpolation, file loading, or equilibrium claim. “Validated” means structurally valid, not scientifically validated or previously converged.

## Time and budget semantics

Require finite 0 <= initial_time <= target_time; reject backward advancement. Equal times succeed as a no-op after input validation. Shorten the final step to reach the target, without claiming time attainment unless the corresponding state was advanced. Return a distinct time-stagnation failure when the required increment cannot advance floating-point time.

A zero attempt budget is valid: equal-time requests succeed; other valid requests return budget exhaustion without stepping. Count each attempted Euler update. Reaching the target on the final allowed attempt takes precedence over budget exhaustion. A numerically invalid candidate counts as one rejected attempt and terminates without retry; pre-step invalid arguments do not count as attempts.

## Results, failures, and commits

Return status, failure reason, achieved time, accepted/rejected step counts, and diagnostics for the last accepted state when available. Unavailable diagnostics must not masquerade as valid zero residuals. Distinguish target-time attainment, invalid input, budget exhaustion, numerical failure, and time stagnation; coordinate the result contract with TASK-10 rather than introducing steady acceptance here.

Invalid advancement arguments return invalid_input. Runtime nonfinite/overflow failures return a numerical failure result. Existing geometry/state constructors may still throw for invalid construction. Programming errors and observer exceptions propagate; do not catch all exceptions and relabel them numerical failures. All validation is active in Debug and Release, outside assertions.

Compute candidate states separately and commit state/time together only after validation. Numerical failure or budget exhaustion retains the last accepted state/time. An observer exception occurs after commit and leaves that accepted state committed.

## Observer contract

The observer is optional, synchronous and read-only, with progress (including time and accepted-step count) and borrowed state valid during the call. Retaining a snapshot requires copying. No cancellation or timestep/numerical-control mutation through the observer in this task.

Notify once at the initial valid state and once per accepted step; never expose rejected or partially computed candidates. An equal-time request produces one initial notification; invalid input produces none. Do not duplicate a final notification. Observer presence or caller-side filtering must not change the accepted solution.

An observer may filter notifications (e.g. record every tenth accepted step), but TASK-9 introduces no solver/JSON output-frequency option. TASK-11 owns configurable scheduling and exact-physical-time output semantics; do not silently clip steps to observation times here.

## Evidence boundary

TASK-9 supplies documented local evidence for the conductance-aware bound on uniform/stretched grids and N=1, forward-Euler temporal order against a discrete reference, initialization, observer independence, time/budget edge cases, and Debug/Release failure safety. Include a focused check of the forward-Euler temporal energy contribution, kept separate from the existing semi-discrete flux/source energy balance.

TASK-12 retains the broader continuum laminar/transient mesh and timestep refinement study, measured spatial orders, saved refinement evidence, and calibrated tolerances. Production qualification remains with later owners. D6's initial method is selected here; D13 scientific values are not frozen by test success.

Scope guard: preserve guide contracts and the milestone gate. Tests establish software/numerical behavior, not physical-model validation. Exact type names and internal code organization remain implementation choices.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Forward Euler uses a documented conservative bound derived from nonuniform molecular and boundary conductances, with focused uniform/stretched and single-cell stability tests and temporal-order evidence against a discrete reference.
- [x] #2 Caller-supplied safety factor, timestep cap and attempt budget are validated without hidden defaults; target-time clipping, equal-time requests, zero/exactly-exhausted budgets and floating-point time stagnation follow the documented contract.
- [x] #3 Zero, analytic laminar cell-average and structurally validated owned-profile initialization work; signed finite profiles are accepted without implicit interpolation or equilibrium claims.
- [x] #4 Results distinguish target attainment, invalid inputs, exhausted budgets and numerical/time-stagnation failures, report achieved time and accepted/rejected counts, and preserve the last accepted state/time with explicitly available diagnostics; no retries or false steady success.
- [x] #5 Optional synchronous read-only observers receive the initial valid state and each accepted state without duplicate final notifications; observer filtering does not affect the solution, borrowed-state lifetime is documented, and observer exceptions propagate after commit.
- [x] #6 Debug and Release tests reject nonfinite inputs/computations outside assertions and verify candidate-before-commit failure behavior; programming errors are not indiscriminately converted to numerical statuses.
- [x] #7 A focused forward-Euler temporal energy check remains separate from semi-discrete balance diagnostics; provisional test controls and the TASK-12 refinement/evidence boundary are documented.
- [x] #8 The delivered capability is C++-only: configuration schema, CLI execution, profile-file loading and configurable output scheduling remain with TASK-11; steady termination remains with TASK-10.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Implementation plan and final C++ API match the agreed molecular-only transient scope; every acceptance criterion has objective verification evidence recorded before it is checked.
- [x] #2 Standalone no-Python Debug and Release builds and relevant existing/new C++ tests pass; record reproducible commands, build settings and results, including nonfinite failure and observer/commit edge cases.
- [x] #3 Document the conductance-bound derivation and save reproducible focused stability, discrete-reference temporal-order and temporal-energy evidence, including grids, controls, references and justified test tolerances; distinguish these from continuum refinement and physical validation.
- [x] #4 Public API documentation describes initialization/cell-average semantics, required controls, time and budget accounting, result/diagnostic availability, exception boundaries, atomic commits and observer lifetime/notification rules; include a minimal C++ usage example.
- [x] #5 During implementation, synchronize relevant guide and D6/D13 decision documentation with the agreed forward-Euler contract and evidence; label numerical example values provisional and avoid claiming production qualification.
- [x] #6 Verify that the existing strict configuration schema and runner behavior remain unchanged; document handoff boundaries for TASK-10 steady termination, TASK-11 configuration/output integration and TASK-12 broader refinement.
- [x] #7 Implementation notes and final summary identify changed files, verification evidence and remaining limitations; no acceptance criterion or Definition of Done item is marked complete solely from implementation intent.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a C++17 molecular transient API with explicit controls, bounded status/failure reporting, optional last-state diagnostics, and a synchronous borrowed-state observer contract.
2. Add zero, analytic continuum laminar cell-average, and owned supplied-profile initialization helpers.
3. Implement the nonuniform conductance bound and transactional forward-Euler advancement, including exact target clipping, budget/time-stagnation accounting, numerical-failure handling, and observer commit ordering.
4. Develop focused C++ tests first for initialization and bounds, then advancement/status/observer/failure semantics, N=1 discrete-reference temporal order, monotonicity fixtures, and the separate forward-Euler temporal-energy identity.
5. Document the derivation, API/example, provisional controls, verification evidence boundary, and TASK-10/11/12 handoffs; synchronize D6/D13 guide language without changing configuration or runner behavior.
6. Run clean standalone no-Python Debug and Release builds/tests, inspect flags/schema/runner scope, and record objective evidence before finalizing the task.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline before implementation: existing configured build/debug and build/release CTest suites each passed 5/5 tests. Those build trees predated TASK-7/TASK-8 test registration, so final verification will use freshly configured clean trees.

Implemented the planned C++ scope: `Transient.h/.cpp` now provide initialization helpers, the nonuniform molecular conductance bound, required explicit controls, bounded status/failure enums, optional last-state diagnostics, synchronous observer progress, and transactional forward-Euler advancement. Added `molecular_transient_test.cpp` and CTest registration.

Focused tests cover uniform/tanh/N=1 bounds, a bound-sized stretched-grid positivity check, N=1 exact discrete-ODE temporal order, separate finite-step energy identity, all initialization forms, target clipping, equal time, zero/final-attempt/exhausted budgets, time stagnation, invalid finite controls/physics/time, observer independence and post-commit exceptions, and candidate numerical rejection without state mutation.

Documentation added in `docs/task-9-molecular-transient.md`; README, implementation guide, and D6/D13 decision text were synchronized. Configuration files/schema and runner source were intentionally unchanged.

Final objective verification (GCC 8.5.0, CMake 3.26.5, nlohmann_json 3.6.1): clean standalone configurations used `CHANNEL_RANS_BUILD_PYTHON=OFF`, `BUILD_TESTING=ON`, and `CMAKE_BUILD_TYPE=Debug`/`Release`; both `cmake --build ... -j2` builds succeeded and both complete CTest suites passed 9/9. Release transient code/tests compiled with `-O3 -DNDEBUG -std=c++17`; Debug used `-g -std=c++17`; neither command included fast-math, and the fast-math rejection test passed in both suites.

Numerical evidence from the test fixtures/document: bounds are 2/3 s (uniform h=2,N=2,nu=0.5), 0.0139192219716 s minimum (tanh h=1.7,N=4,a=2,nu=0.3), and 9 s (N=1,h=3,nu=0.5). The N=1 exact discrete-reference errors are 4.69675938145e-3 and 2.32350064178e-3 under timestep halving, measured order 1.01536564179. The separate two-cell forward-Euler energy increment is -0.083975. Declared tolerances and their roundoff/truncation basis are documented.

Failure/observer evidence ran identically with and without NDEBUG: invalid nonfinite inputs, initial diagnostic overflow (`nullopt` diagnostics), rejected candidate overflow (1 rejected, state/time preserved), budget and stagnation outcomes, and propagated observer exception after commit all passed. `git diff --check` passed. A scope-guard diff confirmed no changes under `configs/`, `docs/configuration-schema-v1.md`, `tools/run_solver.cpp`, bindings, or Python; both existing runner CLI tests passed in each build.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the C++-only molecular forward-Euler transient API with explicit required controls, nonuniform conductance stability bound, zero/continuum-laminar/owned-profile initialization, transactional state/time commits, bounded statuses and failure reasons, optional last-state diagnostics, and synchronous borrowed-state observers. Added focused verification for bound behavior, first-order accuracy against an exact discrete reference, finite-step energy accounting, time/budget edges, nonfinite failures, and observer ordering. Documented the API, derivation, evidence, provisional-control boundary, and downstream handoffs; synchronized D6/D13 and the implementation guide without changing schema or runner behavior. Clean no-Python Debug and Release builds both passed 9/9 CTests.
<!-- SECTION:FINAL_SUMMARY:END -->
