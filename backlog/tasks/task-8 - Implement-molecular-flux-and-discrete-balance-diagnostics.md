---
id: TASK-8
title: Implement molecular flux and discrete balance diagnostics
status: Done
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-07 02:40'
labels:
  - implementation
milestone: m-1
dependencies:
  - TASK-7
references:
  - implementation_guide.md
modified_files:
  - CMakeLists.txt
  - README.md
  - implementation_guide.md
  - include/channel_rans/MomentumFlux.h
  - include/channel_rans/Diagnostics.h
  - src/MomentumFlux.cpp
  - src/Diagnostics.cpp
  - tests/cpp/molecular_diagnostics_test.cpp
ordinal: 8000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.1; 4.1; 4.3.

The laminar operator establishes signs and conservation used unchanged by turbulent and forced paths. Use the geometry and owned cell-average state from TASK-7 and fixed dimensional h, nu, G from TASK-3.

Agreed diagnostic conventions (confirmed in task clarification; source/documentation updates are deferred until implementation):
- Index cells i=0,...,N-1 and faces j=0,...,N. Let y_i be cell centres, Y_j face coordinates, and dy_i cell widths. Interior face j=i+1 uses s_j=(U_{i+1}-U_i)/(y_{i+1}-y_i), F_j=nu*s_j. At the wall, s_0=U_0/y_0 and F_0=nu*U_0/y_0; centreline shear and flux are exactly zero. R_i=G+(F_{i+1}-F_i)/dy_i, with no forcing or turbulent transport.
- Stress means stress divided by density, located on all N+1 faces including boundaries. Signed face stress error is (F_j-G*(h-Y_j))/(G*h), summarized by its maximum absolute value. This compares with unforced equilibrium; it need not vanish during a transient.
- Signed dimensionless momentum residual is r_i=R_i/G on cells; its scalar summary is max_i(abs(r_i)). Bulk velocity Ub=sum_i(dy_i*U_i)/h is a domain scalar.
- Discrete energy is E_h=0.5*sum_i(dy_i*U_i^2), the energy of the cell-average state, not the exact energy integral of a reconstructed continuous profile. Its semi-discrete rate is sum_i(dy_i*U_i*R_i).
- Pressure-source work P=G*sum_i(dy_i*U_i); wall dissipation D_wall=nu*U_0^2/y_0; interior dissipation D_interior=nu*sum_{i=0}^{N-2}((U_{i+1}-U_i)^2/(y_{i+1}-y_i)); total D=D_wall+D_interior. Discrete summation by parts gives dE_h/dt=P-D. The wall term represents wall-to-first-cell dissipation, not work supplied by the stationary wall. Expose these contributions separately and expose the balance defect sum_i(dy_i*U_i*R_i)-(P-D).
- Momentum balance is sum_i(dy_i*R_i)=G*h-F_0; expose its defect as the left side minus the right side. Algebraic checks use documented roundoff allowances, not scientific convergence thresholds.

No further scientific specification is blocking this task. API names, result structures, and justified algebraic-test tolerances are implementation details. Support signed finite velocity and shear without clipping or assuming monotonic profiles; reject invalid inputs and nonfinite computed results in Debug and Release.

Scope guard: C++ molecular operator, diagnostics, focused tests and documentation only. Time integration and temporal energy defects belong to advancement work (TASK-9 onward); sustained convergence/thresholds to TASK-10; runner/artifact formats to TASK-11; laminar/transient mesh adequacy to TASK-12; turbulent coefficient modes to TASK-13 onward; production Python binding to TASK-25; forcing to TASK-51/52. Do not promise roundoff reproduction of the continuum laminar polynomial or unverified boundary order. Test success is not physical-model validation.

Authorization: this update records agreed specifications and a proposed implementation plan for review only. Keep status To Do; implementation and source/documentation edits have not been authorized.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 On TASK-7 uniform and tanh geometry, molecular shear and flux use centre-to-centre differences at interior faces, wall shear U_0/y_0 and wall flux nu*U_0/y_0, and exactly zero centreline shear/flux. The N-cell RHS is R_i=G+(F_{i+1}-F_i)/dy_i with positive fixed G, no periodic coupling, and no forcing or turbulent contribution.
- [x] #2 The width-weighted RHS obeys sum_i(dy_i*R_i)=G*h-F_wall within a documented roundoff allowance. Diagnostics expose the integrated RHS, source and wall-flux contributions, and signed momentum-balance defect.
- [x] #3 Energy diagnostics expose E_h=0.5*sum_i(dy_i*U_i^2), its semi-discrete rate sum_i(dy_i*U_i*R_i), pressure-source work P=G*sum_i(dy_i*U_i), D_wall=nu*U_0^2/y_0, D_interior=nu*sum_i((U_{i+1}-U_i)^2/(y_{i+1}-y_i)), total D, and signed defect rate-(P-D). Dissipation is nonnegative for signed finite states and the balance holds within documented roundoff allowances; for N=1 the interior sum is zero.
- [x] #4 Diagnostics expose signed cell residuals R_i/G and max_i(abs(R_i/G)); face stress F_j and signed face stress errors (F_j-G*(h-Y_j))/(G*h), including both boundaries, plus the maximum absolute stress error; wall stress is F_0. Stress is explicitly divided by density and the reference stress is an equilibrium comparison, not a transient constraint.
- [x] #5 Bulk velocity is Ub=sum_i(dy_i*U_i)/h. Public diagnostic fields explicitly document units, indexing, and cell/face/domain-scalar locations; velocity and RHS retain cell-average semantics, and energy is the discrete cell-average-state energy rather than an exact reconstructed-profile integral.
- [x] #6 Operator and diagnostic entry points validate physical inputs and compatible field sizes, preserve input state, accept signed finite velocity/shear without clipping, and reject nonfinite inputs or computed results with clear errors in both Debug and Release. Single-cell geometry is supported without interior-face indexing errors.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused C++ tests cover all acceptance criteria on uniform and tanh meshes, N=1, zero/constant/nonuniform signed states and reverse shear; independently computed small-case expectations and summation-by-parts checks detect source, flux-sign and boundary mistakes rather than merely comparing two calls to the same implementation.
- [x] #2 Invalid-parameter, field-size, nonfinite-input and arithmetic-overflow tests exercise the public validation boundaries and confirm rejected evaluations leave the state unchanged; checks remain active under NDEBUG.
- [x] #3 Algebraic momentum/energy balance tests use documented scale-aware floating-point tolerances justified as roundoff allowances. Tests do not assert exact reproduction of cell-averaged continuum laminar equilibrium or claim mesh adequacy, boundary order, or physical-model validation.
- [x] #4 Public API documentation and implementation_guide.md section 4.3 (or a linked diagnostic-contract document) record the agreed formulas, summation-by-parts origin, units/locations, wall-dissipation interpretation, transient stress-reference caveat and deferred temporal defects. No integrator/configuration defaults, output schemas, or unrelated scientific choices are introduced.
- [x] #5 Focused tests and existing standalone regressions pass through the supported fresh Debug and Release build/test workflow; implementation notes record commands, results, and limitations. Acceptance criteria and this Definition of Done are checked only against implementation evidence after the finalization guide is read.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a public molecular operator API returning N+1 face shear/flux and N cell RHS, with runtime validation and checked finite arithmetic.
2. Add a diagnostics API that evaluates the same operator and exposes residual, stress, bulk, momentum, and discrete energy terms with explicit units/locations.
3. Develop focused independent C++ tests first for uniform/tanh/N=1/signed states, balance identities, input preservation, and Debug/Release failure paths; register them in CMake.
4. Document the discrete formulas, summation-by-parts identity, roundoff allowance, semantics, and deferred temporal diagnostics in the public headers, implementation guide, and README.
5. Run focused and full tests plus fresh standalone Debug/Release builds, then finalize TASK-8 against objective evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented public molecular operator and diagnostics APIs with checked Release-active validation, explicit face/cell/domain fields, and non-mutating evaluation. Added independent uniform, tanh, N=1, zero/constant/signed/reverse-shear, conservation, invalid-input, mismatch, and overflow tests. Documented formulas, units/locations, summation-by-parts interpretation, transient caveat, deferred temporal defects, and scale-aware roundoff allowance.

TDD evidence: the initial focused target failed at link time on the intentionally missing evaluate_molecular_operator/evaluate_molecular_diagnostics definitions; after implementation, `ctest --test-dir build/task-8-tdd -R molecular_diagnostics --output-on-failure` passed. Full development build: 8/8 CTests passed. Fresh workflow: `./scripts/check_clean_builds.sh build/task-8-clean` passed 8/8 tests in both Debug and Release, including fast-math and optional-dependency checks.

Limitations: this verifies the specified molecular semi-discrete algebra and software failure boundaries only. It does not implement time advancement/temporal defects, convergence policy, artifacts, turbulent or forced transport, Python solver bindings, mesh qualification, or physical-model validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the standalone C++ molecular face-shear/flux and pressure-source RHS operator plus discrete momentum, stress, bulk-velocity, and energy diagnostics. Added runtime validation for physical inputs, geometry/state sizes, and nonfinite computed results without mutating state, including N=1 and signed/reverse-shear support. Added focused independent algebraic and failure-path tests and documented units, locations, summation-by-parts balances, transient caveats, and roundoff allowances. Verified the focused test in fresh Debug and Release builds and the complete supported workflow with `./scripts/check_clean_builds.sh build/task-8-clean` (8/8 CTests passed in each configuration).
<!-- SECTION:FINAL_SUMMARY:END -->
