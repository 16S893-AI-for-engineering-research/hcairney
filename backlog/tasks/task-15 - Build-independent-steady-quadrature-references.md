---
id: TASK-15
title: Build independent steady quadrature references
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 19:54'
labels: []
milestone: m-2
dependencies:
  - TASK-7
  - TASK-1
references:
  - implementation_guide.md
  - DECISIONS.md
ordinal: 15000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.3 and 5.3; DECISIONS.md D1-D3 and D13.

Build an independent steady continuum reference to detect errors in the numerical solver. User-approved decisions from the task review:

- Cases: analytic laminar h=1 m, nu=1 m^2/s, G=1 m/s^2; nonlinear Re_tau=180 and Re_tau=10000 with h=1 m, G=1 m/s^2, and nu=1/Re_tau m^2/s. Derive and verify scales from dimensional inputs. These are synthetic verification cases, not physical targets.
- Preserve kappa=0.4, A_plus=26, outer_model="none" from TASK-13. Initially support laminar, constant nonnegative physical C, and continuous van Driest references. Arbitrary sampled fields, forcing, and additional outer corrections are outside scope.
- Use standalone C++ adaptive Gauss-Kronrod integration with explicit absolute/relative tolerances and finite work limits; no Python dependency for reference generation. Integrate in normalized coordinates and wall-unit velocity. Trial tolerances are 1e-10, repeated at 1e-12 with additional interval subdivision. These are study settings, not qualified defaults; final settings require recorded evidence.
- Independently implement the continuous coefficient, cancellation-resistant shear root, and integration. Geometry, units, and general file utilities may be shared; solver coefficient sampling/interpolation, flux routines, and time advancement must not be used to construct the reference.
- Produce cell averages using Ubar_[a,b] = U(a) + integral_a^b[(b-y)*s(y)]dy/(b-a), carrying forward integrated face velocities. Account for accumulated error in the final cell averages, not only individual integrals.
- Use a reference-specific input configuration, without timestep or steady-solver controls. Save velocity and metadata by default; coefficient/mixing-length/shear diagnostics are optional and separate. Distinguish output mesh resolution from internal integration subdivision/work.

Qualification boundary: TASK-15 establishes reference uncertainty through analytic checks and refinement. TASK-16 owns solver refinement and final wall-law intervals/thresholds. The high-Re interval 100 <= y_plus <= 300 is an initial candidate to investigate, not an accepted interval. Aim for reference uncertainty below 1% of the smallest solver error assessed in TASK-16, tightening later if needed; TASK-15 does not depend on that later solver study. NASA DNS selection/import and production mesh/solver settings remain outside scope.

Scope guard: preserve guide contracts and the milestone gate. Passing synthetic tests verifies numerical behavior, not physical-model validity.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Independent continuous laminar, constant-C, and van Driest references use the cancellation-resistant shear root and adaptive Gauss-Kronrod integration without calling solver coefficient sampling/interpolation, flux, or advancement code; zero mixing length and centreline limits are covered.
- [ ] #2 Cell-average velocities are computed by weighted shear integration with accumulated face velocities on uniform and tanh meshes, including a single-cell mesh; point samples are not substituted for cell averages.
- [ ] #3 Reproducible fixtures cover the approved dimensional laminar, Re_tau=180, and Re_tau=10000 cases with derived scales and explicit kappa=0.4, A_plus=26, outer_model=none for van Driest cases.
- [ ] #4 Exact laminar cell averages and bulk velocity, tolerance tightening from trial 1e-10 to 1e-12, and additional integration subdivision establish and document reference error; error accounting covers accumulated final cell-average uncertainty, and qualified tolerances are distinguished from trial inputs.
- [ ] #5 The standalone generate_reference CLI accepts a strict reference-specific configuration with explicit integration controls and finite work limits, requiring no timestep/steady-solver settings or Python; invalid/nonfinite inputs and integration failure or work exhaustion cannot produce a success-marked reference.
- [ ] #6 By default the CLI saves cell boundaries and cell-average velocities separately from reproducibility metadata: dimensional inputs and units, derived scales, reference mode/parameters, output mesh, method, requested tolerances, work limits, actual integration subdivision/work and estimated error. Output mesh resolution and integration resolution are clearly distinguished.
- [ ] #7 Optional coefficient, mixing-length, shear and wall-law diagnostic data are exported separately with explicit sampling locations and point-versus-average conventions; the velocity artifact can be consumed without loading generating coefficients.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests cover analytic limits, root behavior, cell averaging, both mesh families, independence boundaries, configuration validation, artifact separation, and failure/work-limit reporting.
- [ ] #2 Standalone no-Python Debug and Release builds and relevant existing/new tests pass; commands and results are recorded in task notes.
- [ ] #3 A reproducible reference qualification report records cases, tolerance/subdivision studies, measured changes, error budgets, qualified settings and remaining limitations; no physical-validation claim is made.
- [ ] #4 Reference CLI/configuration/artifact documentation and reproducible example invocations are complete; DECISIONS.md D1/D2/D3/D13 is updated during implementation to distinguish approved choices from evidence-qualified settings.
- [ ] #5 TASK-16 handoff records reference artifacts and uncertainty, the candidate overlap interval, and the requirement to check reference uncertainty against later solver errors; no production mesh or wall-law threshold is silently adopted.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. During implementation, review existing geometry, units, configuration and artifact utilities; define an isolated reference module and strict versioned reference configuration/artifact formats. Preserve the approved independence boundary and no-Python build.
2. Add failing focused tests for the stable shear root, zero-C/centreline limits, continuous reference modes and invalid inputs; implement these independently of solver closure/flux code.
3. Add analytic cell-average/bulk tests on uniform, tanh and single-cell meshes. Implement normalized adaptive Gauss-Kronrod integration, weighted cell-average projection, accumulated error accounting, explicit tolerances and bounded failure reporting.
4. Implement generate_reference with reference-only configuration validation, required velocity/metadata output and separately requested diagnostics. Add CLI tests for reproducibility, schemas, missing/invalid inputs and integration failure without success-marked artifacts.
5. Add the approved laminar and two nonlinear case fixtures. Run tolerance tightening (1e-10 then 1e-12) and independent subdivision refinement, document cell-average uncertainty and integration work, and qualify settings from evidence rather than making trial numbers hidden defaults.
6. Record a reference qualification report and TASK-16 handoff; document the candidate high-Re overlap interval without declaring its final acceptance threshold. Explain how later solver comparisons must keep reference uncertainty below the proposed 1% budget.
7. Update CLI/schema documentation and DECISIONS.md for the approved and evidence-qualified choices. Run standalone Debug/Release tests and record results before checking acceptance criteria or Definition of Done.

Planning-only update approved by the user. Do not begin implementation until separately requested; retain To Do status.

Execution confirmed: isolate Reference.cpp from solver closure/flux/advancement, use existing geometry only, and test through C++ plus CMake CLI checks. Retain the approved seven-step plan.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved the synthetic cases, integration approach, independence boundary, cell-average method, and reference-specific configuration/output contract in conversation. This update records the decisions and implementation plan only; source files and DECISIONS.md are intentionally unchanged. Integration tolerance qualification remains evidence-dependent.
<!-- SECTION:NOTES:END -->
