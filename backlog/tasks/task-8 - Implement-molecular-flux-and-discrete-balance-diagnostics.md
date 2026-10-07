---
id: TASK-8
title: Implement molecular flux and discrete balance diagnostics
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-07 02:28'
labels:
  - implementation
milestone: m-1
dependencies:
  - TASK-7
references:
  - implementation_guide.md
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
- [ ] #1 On TASK-7 uniform and tanh geometry, molecular shear and flux use centre-to-centre differences at interior faces, wall shear U_0/y_0 and wall flux nu*U_0/y_0, and exactly zero centreline shear/flux. The N-cell RHS is R_i=G+(F_{i+1}-F_i)/dy_i with positive fixed G, no periodic coupling, and no forcing or turbulent contribution.
- [ ] #2 The width-weighted RHS obeys sum_i(dy_i*R_i)=G*h-F_wall within a documented roundoff allowance. Diagnostics expose the integrated RHS, source and wall-flux contributions, and signed momentum-balance defect.
- [ ] #3 Energy diagnostics expose E_h=0.5*sum_i(dy_i*U_i^2), its semi-discrete rate sum_i(dy_i*U_i*R_i), pressure-source work P=G*sum_i(dy_i*U_i), D_wall=nu*U_0^2/y_0, D_interior=nu*sum_i((U_{i+1}-U_i)^2/(y_{i+1}-y_i)), total D, and signed defect rate-(P-D). Dissipation is nonnegative for signed finite states and the balance holds within documented roundoff allowances; for N=1 the interior sum is zero.
- [ ] #4 Diagnostics expose signed cell residuals R_i/G and max_i(abs(R_i/G)); face stress F_j and signed face stress errors (F_j-G*(h-Y_j))/(G*h), including both boundaries, plus the maximum absolute stress error; wall stress is F_0. Stress is explicitly divided by density and the reference stress is an equilibrium comparison, not a transient constraint.
- [ ] #5 Bulk velocity is Ub=sum_i(dy_i*U_i)/h. Public diagnostic fields explicitly document units, indexing, and cell/face/domain-scalar locations; velocity and RHS retain cell-average semantics, and energy is the discrete cell-average-state energy rather than an exact reconstructed-profile integral.
- [ ] #6 Operator and diagnostic entry points validate physical inputs and compatible field sizes, preserve input state, accept signed finite velocity/shear without clipping, and reject nonfinite inputs or computed results with clear errors in both Debug and Release. Single-cell geometry is supported without interior-face indexing errors.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused C++ tests cover all acceptance criteria on uniform and tanh meshes, N=1, zero/constant/nonuniform signed states and reverse shear; independently computed small-case expectations and summation-by-parts checks detect source, flux-sign and boundary mistakes rather than merely comparing two calls to the same implementation.
- [ ] #2 Invalid-parameter, field-size, nonfinite-input and arithmetic-overflow tests exercise the public validation boundaries and confirm rejected evaluations leave the state unchanged; checks remain active under NDEBUG.
- [ ] #3 Algebraic momentum/energy balance tests use documented scale-aware floating-point tolerances justified as roundoff allowances. Tests do not assert exact reproduction of cell-averaged continuum laminar equilibrium or claim mesh adequacy, boundary order, or physical-model validation.
- [ ] #4 Public API documentation and implementation_guide.md section 4.3 (or a linked diagnostic-contract document) record the agreed formulas, summation-by-parts origin, units/locations, wall-dissipation interpretation, transient stress-reference caveat and deferred temporal defects. No integrator/configuration defaults, output schemas, or unrelated scientific choices are introduced.
- [ ] #5 Focused tests and existing standalone regressions pass through the supported fresh Debug and Release build/test workflow; implementation notes record commands, results, and limitations. Acceptance criteria and this Definition of Done are checked only against implementation evidence after the finalization guide is read.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Proposed plan for review; do not begin implementation until authorized.

1. Re-read TASK-8, its dependency contracts, the relevant guide/decision entries, and current Grid/State/Config APIs and CMake/test conventions before implementation. On authorization, begin task execution and read the test-first workflow. Preserve the existing configuration-only runner and standalone/no-Python boundary.
2. Design a small C++ molecular-flux/RHS API and a diagnostics result with explicit face arrays, cell arrays and domain scalars. Proposed locations are include/channel_rans/MomentumFlux.h, include/channel_rans/Diagnostics.h and matching src files; exact names remain implementation details. Use one consistent geometry/state/physics input set and avoid stale or mismatched flux diagnostics; do not introduce a general solver or closure framework.
3. Add failing focused C++ tests and CMake registration for molecular gradients, wall/centreline conditions, positive-G RHS and momentum telescoping. Include hand-computable uniform/tanh cases, N=1, zero and signed states, and input preservation. Implement the smallest operator needed to pass these tests using TASK-7 geometry distances and checked physical inputs.
4. Add failing tests for bulk velocity, cell residuals, face stress/reference errors, E_h and its semi-discrete rate, source work, separate wall/interior dissipation, and balance defects. Derive independent small-case expectations and verify the summation-by-parts identity on both mesh families, including reverse shear. Implement diagnostics without substituting a continuum quadrature or omitting the wall term.
5. Add failure-path coverage for invalid parameters, mismatched sizes, nonfinite values and nonfinite arithmetic from finite inputs. Ensure evaluation is non-mutating, errors remain active in Release, and N=1 uses empty interior sums safely. Refactor common checked calculations without hiding the independently tested balance terms; document scale-aware roundoff tolerances.
6. Document the API formulas, units and locations and add the agreed diagnostic contract/derivation to implementation_guide.md section 4.3 or a linked document. Keep temporal defects, convergence settings, runner artifacts, nonlinear/forced paths, Python binding and refinement qualification explicitly deferred. These documentation edits occur only during authorized implementation, not this planning update.
7. Run focused tests and the supported clean standalone Debug/Release workflow (scripts/check_clean_builds.sh with a task-specific build directory), including existing configuration/CLI regressions. Record commands/results and limitations in TASK-8. Read the finalization guide, verify each criterion against evidence, and only then check items and finalize; passing software/algebraic tests does not validate the physical model.
<!-- SECTION:PLAN:END -->
