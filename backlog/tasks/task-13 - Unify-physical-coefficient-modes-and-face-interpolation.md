---
id: TASK-13
title: Unify physical coefficient modes and face interpolation
status: In Progress
assignee:
  - '@hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 17:12'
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
- [ ] #1 Laminar (all-zero C), constant C, prescribed C and sampled van Driest modes construct the same N-entry cell-centred physical coefficient representation, ordered wall to centreline. One shared path linearly interpolates C with actual centre-to-face distance weights at interior faces, then computes ell_face=y_face*C_face; it never substitutes interpolation of ell or viscosity.
- [ ] #2 Both boundary face coefficients copy the nearest cell C. Wall ell is exactly zero from y=0 without damping the first cell. Centreline ell is not forced to zero; the existing zero-shear/zero-total-flux symmetry condition remains unchanged. The convention works for a one-cell grid and is documented as a representation choice.
- [ ] #3 Sampled van Driest mode evaluates C_i=kappa*[1-exp(-y_i_plus/A_plus)] at cell midpoints, not as cell averages or direct face samples, using fixed scales derived from h, nu and G. Initial verification fixtures explicitly use kappa=0.4, A_plus=26 and outer_model="none" (f_outer=1); parameters are required and validated, and other outer models are rejected.
- [ ] #4 Prescribed fields own their data independently of the caller and persist until explicit replacement. Caller mutation, velocity replacement and repeated closure evaluation do not alter them. A rejected replacement leaves the previously accepted field unchanged.
- [ ] #5 Negative, nonfinite and wrong-size coefficient inputs are rejected in Debug and Release. Nonfinite derived face coefficients or mixing lengths fail clearly. No hidden damping, clipping, solver-side C_max or silent repair is applied; zero is valid.
- [ ] #6 Focused tests prove zero-C equivalence to the laminar coefficient/mixing-length representation, constant-versus-prescribed parity and sampled-van-Driest-versus-identical-prescribed parity. Uniform, stretched and one-cell cases cover distance weighting, boundary conventions, ownership, persistence, invalid replacement and overflow. Flow-solution parity after nonlinear integration belongs to TASK-14.
- [ ] #7 Configuration v1 is deliberately extended for the four closure modes while existing laminar inputs remain valid. Mode-specific required fields, unknown or inapplicable fields, reference parameters and prescribed vector length are strictly validated. Serialization preserves every supplied closure setting, and round-trip tests cover all modes.
- [ ] #8 Dry runs validate the new modes and report their resolved settings without creating artifacts. Metadata explicitly describes cell-centred dimensionless C, reference midpoint sampling where applicable, distance-weighted C interpolation, face mixing lengths and boundary conventions. Reference metadata identifies kappa, A_plus and outer_model="none".
- [ ] #9 Until TASK-14 integrates nonlinear transport, executable non-laminar requests are rejected clearly before creating output directories or artifacts, even when their supplied C is zero. They must never silently run the molecular solver. Existing laminar execution and numerical CSV formats remain unchanged.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Every acceptance criterion is backed by recorded test commands and results; criteria remain unchecked until that evidence exists.
- [ ] #2 Focused coefficient/configuration/runner tests pass in Debug and Release, including invalid/nonfinite and overflow cases, and relevant existing molecular and runner regression tests remain passing.
- [ ] #3 DECISIONS.md D2/D3/D5 and configuration/API documentation record the approved choices, exact field names, boundary and ownership rules, and temporary execution restriction, without claiming high-Re or physical-model qualification.
- [ ] #4 Explicit configuration fixtures and metadata round-trip coverage are provided for all four modes; no implicit reference defaults or incompatible numerical CSV changes are introduced.
- [ ] #5 Implementation notes summarize verification evidence and the TASK-14 handoff: coefficient representation is complete, while nonlinear flow integration, stage refresh, stability controls and evolving diagnostics remain deferred. The plan matches the delivered scope.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Recheck current geometry, state ownership, configuration serialization, runner validation and test conventions before implementation. Retain the approved scope and preserve existing laminar behaviour.
2. Add focused coefficient tests for zero/constant/prescribed parity, stretched-grid distance weighting, nearest-cell boundary values and the one-cell case. Implement a small owned coefficient-field component and one shared face-C/ell evaluation path; do not introduce a solver or callback framework.
3. Test and implement validate-before-commit replacement, caller-storage independence and persistence across velocity changes/evaluations. Cover negative, nonfinite, wrong-size and overflow inputs in Debug and Release; reject failures without clipping or altering accepted data.
4. Add the explicit midpoint-sampled van Driest constructor with stable near-wall evaluation and derived fixed wall scales. Test its formula and exact shared-path agreement with an identical prescribed vector. Use explicit kappa=0.4, A_plus=26, outer_model="none" verification fixtures; keep the later continuum reference independent.
5. Extend strict configuration v1 parsing and serialization for the four modes, selecting and documenting exact field names. Require finite nonnegative constant/prescribed C and finite positive reference parameters; reject missing, unknown or inapplicable fields and unsupported outer models. Add complete round-trip and invalid-configuration tests.
6. Extend dry-run validation and metadata for coefficient location, sampling, interpolation, boundaries and reference parameters. Add a runner guard that rejects all non-laminar execution before output creation; test this and no-artifact dry runs. Keep molecular execution and numerical CSV formats unchanged.
7. Record approved D2/D3/D5 choices in DECISIONS.md and update configuration/API documentation and fixtures. Distinguish selected verification constants from unqualified physical-model or high-Re claims.
8. Run focused and relevant regression suites in Debug and Release, record commands/results, and verify each criterion before checking it. Document the interface handoff to TASK-14 and the independent-reference/refinement work retained by TASK-15/TASK-16.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning approval: the user accepted the reviewed recommendations and tests and requested acceptance criteria, Definition of Done and an implementation plan only. No implementation has started; status remains To Do. The former decision-needed label is removed because the task-local choices are approved; their documentation and verification remain implementation work.
<!-- SECTION:NOTES:END -->
