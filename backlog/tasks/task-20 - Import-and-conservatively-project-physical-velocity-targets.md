---
id: TASK-20
title: Import and conservatively project physical velocity targets
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 18:26'
labels: []
milestone: m-3
dependencies:
  - TASK-19
  - TASK-7
references:
  - implementation_guide.md
  - docs/task-19-physical-target.md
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
- [ ] #1 The importer validates finite data, strictly increasing coordinates, declared units and fixed-scale consistency, and full wall-to-centreline coverage against the selected TASK-19 profile; malformed input or coverage gaps fail without extrapolation.
- [ ] #2 Cell-average targets use linear face interpolation and trapezoidal integration including every interior DNS knot, divided by cell width; analytic fixtures and an interior-knot case demonstrate correct integration and preservation of the reconstructed profile integral across meshes.
- [ ] #3 Raw files remain unchanged; processing records the approved wall-zero correction, preserves the supplied centreline velocity and applies no target gradient constraint, wall-law extrapolation, fitted velocity/friction scaling, coefficient inversion, synthetic replacement or reference damping.
- [ ] #4 A runnable script accepts a solver mesh configuration and saves finite cell-average velocity targets, actual cell faces, units/scales, raw and processed hashes, processing/schema version and interpolation/boundary policy; mesh or processing changes yield a new identified projection and repeated identical inputs reproduce the target records.
- [ ] #5 Target metadata explicitly records mean uncertainty as unknown and deterministic use without uncertainty weighting or perturbations; .std remains supporting data and is not interpreted as mean confidence intervals or zero physical uncertainty.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests pass for analytic integration, interior knots, invalid inputs, boundary handling, integral preservation and artifact reproducibility/identity changes; verification commands and results are recorded in the task.
- [ ] #2 The selected Re550 target is generated for the initial N64/tanh a2 solver mesh, and a changed-mesh example demonstrates a distinct identified projection without modifying raw data.
- [ ] #3 Script usage, output format, interpolation/integration method, wall correction, centreline handling and uncertainty/use-condition limitations are documented; D2 and the guide are updated to reflect the approved method where needed.
- [ ] #4 Implementation notes record evidence against every acceptance criterion; the implementation plan matches the delivered work, with no unsupported physical-accuracy or model-validation claims.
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
Planning-only update from the user-approved conversation: linear interpolation plus segmented trapezoidal cell integration replaces the earlier cubic proposal; no target centreline slope constraint; unknown mean uncertainty with deterministic unweighted target use; mesh-specific target-generation script and reproducible records. No source edits or implementation performed. Task remains To Do.
<!-- SECTION:NOTES:END -->
