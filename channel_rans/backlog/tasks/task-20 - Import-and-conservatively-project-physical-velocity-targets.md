---
id: TASK-20
title: Import and conservatively project physical velocity targets
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 18:33'
labels: []
milestone: m-3
dependencies:
  - TASK-19
  - TASK-7
references:
  - implementation_guide.md
  - docs/task-19-physical-target.md
  - docs/task-20-physical-target-projection.md
ordinal: 20000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.3 and 2.4; TASK-19 physical-target handoff.

Implement a reproducible script that imports the selected Re550 DNS point profile and generates velocity cell-average targets for a mesh taken from solver configuration. Rewards compare numerical cell averages, not point samples.

Approved conversation decisions:
- Use piecewise-linear interpolation of U+ against y/h. For each RANS cell, interpolate its face values, include every original DNS point strictly inside the cell, apply trapezoidal integration over the resulting segments, and divide by cell width. This exactly integrates the piecewise-linear profile apart from rounding; a single trapezoid using only the faces is not sufficient when DNS knots lie inside the cell. No cubic reconstruction is required.
- Preserve the supplied centreline velocity; impose no centreline gradient constraint on target interpolation. The solver retains its own symmetry boundary condition. Apply only the TASK-19 approved tiny wall-value correction to zero, preserving raw files and recording the correction. Reject unexpected coverage gaps; no extrapolation.
- Mean statistical uncertainty remains unknown. Treat the profile as a fixed deterministic reward target without uncertainty weighting or perturbations; this is not a claim of zero physical uncertainty. Retain .std as supporting data, not confidence intervals or reward weights.
- Generate an identified target for each mesh, retaining actual faces, source/processed hashes, processing version, interpolation and boundary policy, units and fixed physical scales.

Use the TASK-19 selected Re_tau=546.73907, h=1 m, G=1 m/s^2 and nu=1/546.73907 m^2/s, with initial N64/tanh a2 mesh. No velocity rescaling, fitted friction scaling, coefficient inversion, synthetic substitution or reference damping enters training targets.

Scope guard: this task owns import/projection and focused verification, not rewards, fitting, mesh-accuracy qualification or physical-model validation. Unknown uncertainty and redistribution permission remain recorded limitations, not newly resolved facts. Scientific choices for this task are agreed; implementation has not started.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The importer validates finite data, strictly increasing coordinates, declared units and fixed-scale consistency, and full wall-to-centreline coverage against the selected TASK-19 profile; malformed input or coverage gaps fail without extrapolation.
- [x] #2 Cell-average targets use linear face interpolation and trapezoidal integration including every interior DNS knot, divided by cell width; analytic fixtures and an interior-knot case demonstrate correct integration and preservation of the reconstructed profile integral across meshes.
- [x] #3 Raw files remain unchanged; processing records the approved wall-zero correction, preserves the supplied centreline velocity and applies no target gradient constraint, wall-law extrapolation, fitted velocity/friction scaling, coefficient inversion, synthetic replacement or reference damping.
- [x] #4 A runnable script accepts a solver mesh configuration and saves finite cell-average velocity targets, actual cell faces, units/scales, raw and processed hashes, processing/schema version and interpolation/boundary policy; mesh or processing changes yield a new identified projection and repeated identical inputs reproduce the target records.
- [x] #5 Target metadata explicitly records mean uncertainty as unknown and deterministic use without uncertainty weighting or perturbations; .std remains supporting data and is not interpreted as mean confidence intervals or zero physical uncertainty.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests pass for analytic integration, interior knots, invalid inputs, boundary handling, integral preservation and artifact reproducibility/identity changes; verification commands and results are recorded in the task.
- [x] #2 The selected Re550 target is generated for the initial N64/tanh a2 solver mesh, and a changed-mesh example demonstrates a distinct identified projection without modifying raw data.
- [x] #3 Script usage, output format, interpolation/integration method, wall correction, centreline handling and uncertainty/use-condition limitations are documented; D2 and the guide are updated to reflect the approved method where needed.
- [x] #4 Implementation notes record evidence against every acceptance criterion; the implementation plan matches the delivered work, with no unsupported physical-accuracy or model-validation claims.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review TASK-19 audit/data, solver configuration and shared mesh construction, and existing artifact/hash conventions. Define the script interface and target record format without duplicating mesh formulas inconsistently.
2. Implement strict selected-profile import and unit/scale/coverage validation, preserving raw data and explicitly recording the approved wall-zero correction.
3. Implement linear interpolation at cell faces and segmented trapezoidal integration through all interior DNS knots; divide by cell width and retain centreline velocity without a gradient constraint.
4. Save reproducible target records and metadata, including actual mesh faces, fixed scales, hashes, processing/method version, projection identity and unknown uncertainty with deterministic reward use.
5. Add focused tests for constant/linear and known piecewise-linear profiles, cells spanning DNS knots, face/point coincidences, malformed/nonfinite/unordered input, coverage gaps, wall/centreline behavior, whole-profile integral preservation and repeatability/identity changes.
6. Generate and audit the initial N64/tanh a2 Re550 projection and a changed-mesh projection. Document usage and outputs, update D2/guide as needed, and record verification evidence before checking criteria or closing the task.

Implementation detail: obtain validated actual faces through run_solver --dry-run, adding geometry to its read-only output via the existing shared C++ mesh constructor. Use a standard-library Python script and unittest fixtures; no duplicated mesh formula or Python binding dependency.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented scripts/project_physical_target.py with strict selected-file hashes and source-unit/shape/finite/coordinate/coverage checks. Added actual read-only geometry to run_solver --dry-run using Runner geometry_for; no Python mesh formula or binding dependency. Added N64/N128 physical-scale configuration-only examples and CTest integration.

Verification: configured/built build/task20-release (Release) and build/task20-debug (Debug), Python binding OFF; ctest --test-dir <build> --output-on-failure -j4 passed 27/27 in each. RUN_SOLVER=build/task20-release/run_solver python3 -m unittest discover -s tests -p test_physical_target.py passed all 6 methods. python3 scripts/check_task19_target.py passed with every TASK-19 source hash unchanged. git diff --check passed. Test-first evidence: triangular interior-knot test initially failed for missing script, then passed; later importer/artifact tests initially failed for missing APIs, then passed.

AC1: focused tests reject nonfinite/unordered data, missing endpoints, malformed selected input, changed units/boundaries, negative supporting deviations, wrong physical scales and strict config errors; invalid CLI inputs create no artifact. Printed y+ consistency uses the TASK-19 rounding allowance; exact selected source hashes are enforced.
AC2: constant/linear analytic fixtures and triangular interior-knot case verify segmented linear integration, including point/face coincidences. Both actual N64/N128 meshes preserve the real reconstructed integral, 18.4008112110446 m^2/s (zero observed difference), within the declared roundoff test allowance.
AC3: raw-byte preservation tests and independent raw audit pass. Processed wall is zero with raw 4.0627540e-08 recorded; centreline remains 20.990166. Last-segment test retains supplied slope, not a zero-slope constraint. Only fixed scales and velocity integration enter targets; no coefficient inversion, synthetic replacement, fitted scaling, extrapolation or damping.
AC4: runnable CLI obtains actual C++ faces, saves finite cell averages and versioned units/scales/policies/hashes. Repeated CLI inputs yield byte-identical files; changed N128 mesh or processing version yields a distinct projection ID. Existing outputs are rejected unchanged. Generated runs/task20/re550_n64_a2.json and runs/task20/re550_n128_a2.json (local ignored artifacts, no additional redistribution). IDs respectively sha256:5c6a7b3f12ef08186d47145f2ff1dd24c8773203bd2b1d837a2f05a604ea4eeb and sha256:c55baf602a9d186a31146f824e9144edd8859bb9b138b22e58ed30d87245e2d1. Shared processed-profile hash: 72f878f93c550c48303af5adb7dc6ac74d3105edb31d025011c5a867efbc6a0d.
AC5: generated metadata states unknown mean uncertainty, fixed deterministic use, no weighting/perturbations, and supporting-only .std (not confidence intervals or zero physical uncertainty). Unknown redistribution permission is retained.

Documentation: docs/task-20-physical-target-projection.md records usage, schema/hash encoding, methods, boundaries, examples and verification; scripts/README.md, DECISIONS.md D2 and implementation_guide.md are updated. Original six-step plan plus dry-run mesh implementation detail matches delivery. No rewards, baseline solves, fitting, mesh-accuracy qualification or physical-model validation were performed or claimed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented and documented reproducible Re550 point-profile import and conservative piecewise-linear cell averaging using actual solver mesh faces. Generated distinct N64/tanh a2 and N128 projections with unchanged raw data, fixed physical scales, versioned hashes and explicit boundary/unknown-uncertainty policies. Six focused test methods and all 27 CTest checks pass in both Debug and Release; independent TASK-19 audit and diff checks pass. Integral preservation is software verification, not physical-model validation.
<!-- SECTION:FINAL_SUMMARY:END -->
