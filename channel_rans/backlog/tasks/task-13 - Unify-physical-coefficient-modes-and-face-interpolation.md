---
id: TASK-13
title: Unify physical coefficient modes and face interpolation
status: Done
assignee:
  - '@hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 17:18'
labels: []
milestone: m-2
dependencies:
  - TASK-12
references:
  - implementation_guide.md
ordinal: 13000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.2; 4.1; 7 Phase 3.

Oracle and learned runs must use the same discrete closure representation. This task supplies coefficient fields and face mixing lengths; TASK-14 connects them to nonlinear transport.

User-approved choices: retain the fixed D5 cell-centred C and distance-weighted interior interpolation contract; copy the nearest cell C to each boundary face; sample van Driest C at cell midpoints; adopt kappa=0.4, A_plus=26 and f_outer=1 for initial synthetic verification, with explicit reference configuration rather than hidden defaults. Prescribed fields own their data and validate replacements before committing. Extend configuration v1 compatibly for all four modes and dry-run metadata, but reject non-laminar execution until TASK-14 implements it.

Scope guard: no nonlinear flux, timestep changes, evolving closure diagnostics, numerical CSV changes, callbacks, solver-side C_max, or additional outer models here. High-Re case selection, overlap intervals, independent references and refinement qualification remain with TASK-15/TASK-16. Passing software tests is not physical-model validation. Record the approved D2/D3/D5 choices in project documentation during implementation; this planning update does not change those documents.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Laminar (all-zero C), constant C, prescribed C and sampled van Driest modes construct the same N-entry cell-centred physical coefficient representation, ordered wall to centreline. One shared path linearly interpolates C with actual centre-to-face distance weights at interior faces, then computes ell_face=y_face*C_face; it never substitutes interpolation of ell or viscosity.
- [x] #2 Both boundary face coefficients copy the nearest cell C. Wall ell is exactly zero from y=0 without damping the first cell. Centreline ell is not forced to zero; the existing zero-shear/zero-total-flux symmetry condition remains unchanged. The convention works for a one-cell grid and is documented as a representation choice.
- [x] #3 Sampled van Driest mode evaluates C_i=kappa*[1-exp(-y_i_plus/A_plus)] at cell midpoints, not as cell averages or direct face samples, using fixed scales derived from h, nu and G. Initial verification fixtures explicitly use kappa=0.4, A_plus=26 and outer_model="none" (f_outer=1); parameters are required and validated, and other outer models are rejected.
- [x] #4 Prescribed fields own their data independently of the caller and persist until explicit replacement. Caller mutation, velocity replacement and repeated closure evaluation do not alter them. A rejected replacement leaves the previously accepted field unchanged.
- [x] #5 Negative, nonfinite and wrong-size coefficient inputs are rejected in Debug and Release. Nonfinite derived face coefficients or mixing lengths fail clearly. No hidden damping, clipping, solver-side C_max or silent repair is applied; zero is valid.
- [x] #6 Focused tests prove zero-C equivalence to the laminar coefficient/mixing-length representation, constant-versus-prescribed parity and sampled-van-Driest-versus-identical-prescribed parity. Uniform, stretched and one-cell cases cover distance weighting, boundary conventions, ownership, persistence, invalid replacement and overflow. Flow-solution parity after nonlinear integration belongs to TASK-14.
- [x] #7 Configuration v1 is deliberately extended for the four closure modes while existing laminar inputs remain valid. Mode-specific required fields, unknown or inapplicable fields, reference parameters and prescribed vector length are strictly validated. Serialization preserves every supplied closure setting, and round-trip tests cover all modes.
- [x] #8 Dry runs validate the new modes and report their resolved settings without creating artifacts. Metadata explicitly describes cell-centred dimensionless C, reference midpoint sampling where applicable, distance-weighted C interpolation, face mixing lengths and boundary conventions. Reference metadata identifies kappa, A_plus and outer_model="none".
- [x] #9 Until TASK-14 integrates nonlinear transport, executable non-laminar requests are rejected clearly before creating output directories or artifacts, even when their supplied C is zero. They must never silently run the molecular solver. Existing laminar execution and numerical CSV formats remain unchanged.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Every acceptance criterion is backed by recorded test commands and results; criteria remain unchecked until that evidence exists.
- [x] #2 Focused coefficient/configuration/runner tests pass in Debug and Release, including invalid/nonfinite and overflow cases, and relevant existing molecular and runner regression tests remain passing.
- [x] #3 DECISIONS.md D2/D3/D5 and configuration/API documentation record the approved choices, exact field names, boundary and ownership rules, and temporary execution restriction, without claiming high-Re or physical-model qualification.
- [x] #4 Explicit configuration fixtures and metadata round-trip coverage are provided for all four modes; no implicit reference defaults or incompatible numerical CSV changes are introduced.
- [x] #5 Implementation notes summarize verification evidence and the TASK-14 handoff: coefficient representation is complete, while nonlinear flow integration, stage refresh, stability controls and evolving diagnostics remain deferred. The plan matches the delivered scope.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve molecular solver and existing configuration. Add owned cell-C field with shared checked face-C/ell path and midpoint van Driest sampling.
2. Extend strict v1 closure parsing, serialization and metadata, add non-laminar execution guard.
3. Add unit, CLI and fixture coverage; update D2/D3/D5 and API/schema docs; verify Debug and Release.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning approval: the user accepted the reviewed recommendations and tests and requested acceptance criteria, Definition of Done and an implementation plan only. No implementation has started; status remains To Do. The former decision-needed label is removed because the task-local choices are approved; their documentation and verification remain implementation work.

Implementation complete. Verification: cmake -S . -B build/task-13-debug -DCMAKE_BUILD_TYPE=Debug -DCHANNEL_RANS_BUILD_PYTHON=OFF; cmake -S . -B build/task-13-release -DCMAKE_BUILD_TYPE=Release -DCHANNEL_RANS_BUILD_PYTHON=OFF; cmake --build build/task-13-{debug,release} -j4 (each separately); ctest --test-dir build/task-13-debug --output-on-failure and ctest --test-dir build/task-13-release --output-on-failure: 17/17 passed each, including coefficient, configuration, runner, molecular regression/transient/steady and CLI. Python fixture dry-run script compared resolved_configuration exactly to all four JSON fixtures; 4/4 passed with no output directory. git diff --check passed. AC 1-6: channel_rans.coefficient covers N-entry fields, zero/constant/reference parity, uniform/tanh/one-cell weights/boundaries, mutation/velocity persistence, rejected replacement, negative/nonfinite/wrong-size and mixing-length overflow; both build modes pass. AC 7: channel_rans.configuration covers round-trips, required/inapplicable/unknown fields, invalid parameter/vector cases; old laminar inputs pass. AC 8-9: runner_integration covers dry-run metadata, zero-C non-laminar rejection without output, overflow before artifact, and unchanged laminar execution; CLI fixtures pass. D2/D3/D5 and schema/API documentation updated. Handoff TASK-14: representation and config are ready; nonlinear flux, explicit-stage closure refresh, stability controls and evolving closure diagnostics remain deferred. TASK-15/16 own independent references, high-Re selection and physical refinement; software tests are not physical qualification.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented owned four-mode coefficient representation, shared distance-weighted face mixing lengths, strict v1 configuration and dry-run metadata; non-laminar execution remains blocked pending TASK-14. Debug and Release full CTest suites pass (17/17 each); four explicit fixture dry runs round-trip without artifacts.
<!-- SECTION:FINAL_SUMMARY:END -->
