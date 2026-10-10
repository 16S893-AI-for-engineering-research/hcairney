---
id: TASK-25
title: Expose prescribed-field steady solves through the Python binding
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 21:26'
labels:
  - implementation
milestone: m-4
dependencies:
  - TASK-5
  - TASK-18
references:
  - implementation_guide.md
ordinal: 25000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.3; 7 Phase 7a.

Purpose: expose the existing C++ steady solver directly to Python so scripted evaluations use the same numerical implementation as standalone verification. Supply one fixed physical coefficient C per cell and receive independently owned final fields and complete solver diagnostics. Batched means a whole cell field per call, not simultaneous independent realizations.

Agreed interface: Solver(settings).solve_to_steady(initial_velocity=..., coefficient_field=..., forcing=None). Settings are a dictionary using existing physics, grid, numerics and steady-termination names and C++ validation rules. In-memory solves do not require output-directory settings or write artifacts. Numerical method selection is explicit: expose existing explicit and backward-Euler steady paths for standalone parity, and use qualified backward-Euler controls in the production example. Supply all required scientific controls; do not introduce silent defaults.

Ownership: retain settings and immutable geometry, but no mutable flow state between calls. Copy both supplied arrays into C++ storage before solving; every call starts from its supplied initial velocity. Return independently owned arrays and preserve the last accepted state for an unsuccessful numerical solve.

Error contract: invalid settings, types, arrays and unsupported modes raise explicit exceptions. A valid request that encounters nonconvergence, budget exhaustion or numerical breakdown returns the existing unsuccessful status and failure details, not a fabricated successful result. Propagate programming errors. Support Ctrl-C through safe cancellation/signal checks and propagate KeyboardInterrupt without success marking.

Execution lock: Python's Global Interpreter Lock (GIL) stays held for Python input validation/copying and result construction, is released around pure C++ numerical work, and is reacquired for Python signal checks. This does not make the solver parallel.

Scope: fixed prescribed C and forcing=None only; reject closure callbacks and additional forcing explicitly. No progress-callback API, learning, rewards, replay, full evaluation lifecycle, manufactured ensembles, or flow-dependent callback scheduling. TASK-29 owns lifecycle wiring and TASK-44 owns flow-dependent callbacks. Preserve optional Python builds and existing physical units, coefficient validation, convergence criteria and failure meanings. No new physical-model decision is needed; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Public Solver(settings).solve_to_steady(initial_velocity=..., coefficient_field=..., forcing=None) performs an in-memory whole-field solve using existing C++ steady routines. Settings reuse existing names and validation for physics, generated grid, numerical method and termination controls; no output directory or new scientific defaults are required. Explicit and backward-Euler steady methods are selected explicitly.
- [ ] #2 Initial velocity and prescribed coefficient inputs obey TASK-5/D19 ownership and strict array rules: exact native-endian C-contiguous NumPy float64 arrays of shape (N,), ordered by existing cell indexing, finite values, and existing physical coefficient restrictions. Wrong type, dtype, byte order, layout, shape, size or values fail explicitly without silent conversion.
- [ ] #3 Only forcing=None and a fixed prescribed coefficient vector are supported. Additional forcing, closure callbacks and incompatible or conflicting modes are rejected explicitly; unsupported arguments never silently do nothing.
- [ ] #4 Inputs are copied to C++ ownership before numerical work. Each call starts from its supplied initial velocity with no hidden previous-state reuse. Returned field arrays are independent of inputs, solver storage and other results, and remain valid after later solves or solver destruction.
- [ ] #5 The documented result schema exposes owned geometry/coefficient/velocity and available operator field arrays, existing units and cell/face shapes, effective settings, status and failure reason/message, achieved time, accepted/rejected steps, convergence residual/profile-change evidence and interval streak, applicable nonlinear iteration/timestep/rejected-attempt details, and all existing stress, eddy-viscosity, bulk-flow, momentum and energy diagnostics. Unavailable or method-inapplicable values are None, not fabricated zeros.
- [ ] #6 Invalid input/configuration and programming errors raise exceptions. Expected numerical failures and convergence/budget failures return the existing unsuccessful status with last accepted fields and available diagnostics. Failed candidates are not exposed as accepted states or successful solves.
- [ ] #7 Explicit GIL scopes release around pure C++ numerical work and reacquire before Python operations. Ctrl-C is checked at safe solver cancellation boundaries and propagates KeyboardInterrupt without success marking or partially accepted state; interruption does not prevent a later independent solve.
- [ ] #8 Focused tests establish standalone/binding parity for matched laminar, constant-as-prescribed and nonuniform prescribed-C cases, including both exposed methods, and agreement with existing independent baseline/oracle evidence within established tolerances. Tests also cover strict rejection, ownership/repeated-call isolation, GIL/interruption handling, and integrated numerical/budget failure paths in Debug and Release.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Public settings and result schemas are enumerated and documented, including array shapes/order/units, copying/lifetime rules, method-specific optional diagnostics, exceptions versus failure statuses, GIL behavior and Ctrl-C semantics. A runnable unforced prescribed-C example uses existing qualified backward-Euler settings.
- [ ] #2 Implementation reuses core validation, geometry, state, prescribed coefficients, steady advancement and diagnostic computation; no duplicate Python solver, new physical defaults, hidden warm starts or unintended file output is introduced.
- [ ] #3 Focused tests support every acceptance criterion with reviewable evidence; standalone/reference comparisons use identical inputs and recorded tolerances, and failure tests demonstrate last-accepted-state preservation rather than only exception presence.
- [ ] #4 Fresh optional-Python Debug and Release builds pass the Python suite, including integrated Release failure tests. Fresh Python-disabled Debug and Release builds pass CTest and existing dependency/strict-build/fast-math checks; the core gains no required Python dependency.
- [ ] #5 Implementation notes record verification commands, results and any plan changes. All criteria remain unchecked until verified. Evidence is described as software-contract and numerical parity testing, not physical-model validation; later lifecycle, learning, forcing and flow-dependent callback work remain out of scope.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect current steady APIs, configuration validation, runner dispatch, artifact/diagnostic field schemas and TASK-18 qualified settings. Enumerate the exact public settings/result fields and units before implementation, preserving both method-specific diagnostics and existing failure semantics. Resolve how to reuse numerical validation without requiring standalone output settings.
2. Add failing focused Python tests for the public Solver interface, required settings, forcing=None, strict velocity/C array checks, unsupported callback/mode rejection and whole-field ordering. Keep existing private spike probes separate.
3. Implement minimal optional binding and Python exports. Copy settings and input fields into owned storage, construct immutable generated geometry, dispatch to the existing explicitly selected steady method, and retain no mutable flow state across calls. Do not add file output or scientific defaults.
4. Map full existing core results and operator/diagnostic fields to the documented result object with independent NumPy copies. Preserve status/reason and last accepted state; use None for unavailable quantities. Add tests for result completeness, repeated-call isolation, input mutation, retained-array mutation and lifetime after solver destruction.
5. Add deliberate GIL release/reacquisition scopes and safe Python signal checks at existing cancellation boundaries. Test Ctrl-C in a controlled subprocess, exception propagation, no success marking and subsequent independent-call usability. Keep progress and closure callback APIs out of scope.
6. Add standalone/binding comparisons for zero-C laminar, constant-as-prescribed and nonuniform prescribed cases with matched settings and both methods. Reuse independent baseline/quadrature oracle evidence and established tolerances; include geometry/field/diagnostic and output-scheduling parity where applicable.
7. Add integrated numerical breakdown, exhausted-budget and rejected-candidate tests that confirm correct unsuccessful status, diagnostic availability and last-accepted-state preservation in Debug and Release.
8. Document the settings/result contracts and provide the qualified backward-Euler unforced example. Update relevant decision documentation only to reflect the agreed integration contract; do not resolve later physical feature/callback schedule decisions.
9. Run fresh Python-enabled Debug/Release suites and Python-disabled Debug/Release CTest plus existing build/dependency/fast-math checks. Record commands and evidence before checking criteria or moving the task to Done.

Implementation approach: add a strict core in-memory settings adapter for physics/grid/numerics/termination, reusing the existing configuration validator; add a separate optional binding translation unit returning a documented dictionary of owned arrays and complete diagnostics. Keep all numerical advancement in existing core routines and use their cancellation predicates for Python signal checks.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning-only update agreed with the user: recorded the public interface, strict settings/input contract, complete owned results, explicit method selection, failure/exception distinction, GIL handling and safe Ctrl-C propagation. No source edits or implementation started; task remains To Do and all criteria remain unchecked.
<!-- SECTION:NOTES:END -->
