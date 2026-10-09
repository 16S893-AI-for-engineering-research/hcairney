---
id: TASK-15
title: Build independent steady quadrature references
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 20:10'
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
- [x] #1 Independent continuous laminar, constant-C, and van Driest references use the cancellation-resistant shear root and adaptive Gauss-Kronrod integration without calling solver coefficient sampling/interpolation, flux, or advancement code; zero mixing length and centreline limits are covered.
- [x] #2 Cell-average velocities are computed by weighted shear integration with accumulated face velocities on uniform and tanh meshes, including a single-cell mesh; point samples are not substituted for cell averages.
- [x] #3 Reproducible fixtures cover the approved dimensional laminar, Re_tau=180, and Re_tau=10000 cases with derived scales and explicit kappa=0.4, A_plus=26, outer_model=none for van Driest cases.
- [x] #4 Exact laminar cell averages and bulk velocity, tolerance tightening from trial 1e-10 to 1e-12, and additional integration subdivision establish and document reference error; error accounting covers accumulated final cell-average uncertainty, and qualified tolerances are distinguished from trial inputs.
- [x] #5 The standalone generate_reference CLI accepts a strict reference-specific configuration with explicit integration controls and finite work limits, requiring no timestep/steady-solver settings or Python; invalid/nonfinite inputs and integration failure or work exhaustion cannot produce a success-marked reference.
- [x] #6 By default the CLI saves cell boundaries and cell-average velocities separately from reproducibility metadata: dimensional inputs and units, derived scales, reference mode/parameters, output mesh, method, requested tolerances, work limits, actual integration subdivision/work and estimated error. Output mesh resolution and integration resolution are clearly distinguished.
- [x] #7 Optional coefficient, mixing-length, shear and wall-law diagnostic data are exported separately with explicit sampling locations and point-versus-average conventions; the velocity artifact can be consumed without loading generating coefficients.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests cover analytic limits, root behavior, cell averaging, both mesh families, independence boundaries, configuration validation, artifact separation, and failure/work-limit reporting.
- [x] #2 Standalone no-Python Debug and Release builds and relevant existing/new tests pass; commands and results are recorded in task notes.
- [x] #3 A reproducible reference qualification report records cases, tolerance/subdivision studies, measured changes, error budgets, qualified settings and remaining limitations; no physical-validation claim is made.
- [x] #4 Reference CLI/configuration/artifact documentation and reproducible example invocations are complete; DECISIONS.md D1/D2/D3/D13 is updated during implementation to distinguish approved choices from evidence-qualified settings.
- [x] #5 TASK-16 handoff records reference artifacts and uncertainty, the candidate overlap interval, and the requirement to check reference uncertainty against later solver errors; no production mesh or wall-law threshold is silently adopted.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review geometry, units and artifact conventions; define an isolated reference target and strict reference-only formats.
2. Test and implement independent continuous coefficient and stable shear roots, including analytic/invalid limits.
3. Test and implement normalized adaptive Gauss-Kronrod integration and weighted cell-average projection with accumulated error estimates and finite work limits.
4. Replace generate_reference scaffold with strict configuration, separated velocity/metadata, optional face-point diagnostics and failure/reproducibility tests.
5. Add approved dimensional fixtures and run 1e-10 to 1e-12 tightening plus two/four initial-subdivision checks on uniform/tanh and single-cell meshes.
6. Record reference qualification evidence and TASK-16 handoff, retaining the candidate overlap interval and later 1% uncertainty requirement.
7. Update CLI/schema documentation and D1/D2/D3/D13; verify standalone no-Python Debug/Release generation and all relevant Debug/Release tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved the synthetic cases, integration approach, independence boundary, cell-average method, and reference-specific configuration/output contract in conversation. This update records the decisions and implementation plan only; source files and DECISIONS.md are intentionally unchanged. Integration tolerance qualification remains evidence-dependent.

User requested implementation, superseding the earlier planning-only hold. Implemented isolated channel_rans_reference (Reference.cpp + Grid.cpp only), adaptive Gauss 7/Kronrod 15, independent continuous roots/coefficient, weighted averages, accumulated error enforcement, strict generate_reference CLI, finite work limits, separate artifacts and opt-in point diagnostics. Added qualify_reference and four dimensional fixtures. Initial missing-API test failed then passed; a dimensional-output overflow test also reproduced success-marked infinity in the pre-fix binary and now rejects it before any output. No scope expansion or solver changes.

Verification: baseline build/task14-debug CTest 18/18 passed. Fresh task15-debug and task15-release builds (CHANNEL_RANS_BUILD_PYTHON=OFF) each passed all 20/20 CTests; focused tests cover analytic/root/cell-average/configuration/artifact/failure behavior. Final added scale/coefficient checks passed as standalone Debug/Release C++ executables. Separate BUILD_TESTING=OFF task15-no-python-Debug/Release builds disabled Python/Python3/pybind11 discovery, built and ran final generate_reference and qualify_reference successfully; reports match saved Debug/Release CSVs byte-for-byte. Commands and results are documented in docs/task-15-reference-qualification.md. git diff --check passed. 72 projection computations qualify explicit 1e-12/two-subdivision settings on the tested cases/meshes only; maximum high-Re accumulated estimate is 4.66e-12 U_plus and working allowance 1e-11. README/schema/report and D1/D2/D3/D13 updated; TASK-16 handoff recorded without starting its work.

Final focused CTests passed 3/3 in Debug and Release after additional derived-scale, continuous-coefficient and accumulated-error rejection checks. Acceptance evidence: independent target builds/root tests (AC1), exact weighted average/bulk tests across uniform/tanh N=1/8/64 (AC2), all four fixture CLI runs with byte-identical repeat artifacts and derived-scale checks (AC3), 72-computation saved qualification CSVs and analytic estimates (AC4), strict config/work/roundoff/output-overflow rejection and separate no-Python executions (AC5), CLI metadata/default artifact checks plus generated artifacts (AC6), opt-in diagnostic artifact tests and explicit point convention documentation (AC7). All DoD evidence is linked in the qualification report and TASK-16 handoff.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented standalone independent laminar/constant-C/continuous van-Driest references, adaptive Gauss-Kronrod weighted cell averages with accumulated uncertainty and finite work limits, strict generate_reference configuration, separated reproducible artifacts and optional point diagnostics. Added approved fixtures, qualify_reference and a 72-computation qualification report; updated README/schema and D1/D2/D3/D13. Verified 20/20 full CTests in Debug and Release, final 3/3 focused checks in both, plus no-Python Debug/Release generation and identical qualification CSVs. Recorded TASK-16 uncertainty/overlap handoff; no physical-validity or production-setting claim.
<!-- SECTION:FINAL_SUMMARY:END -->
