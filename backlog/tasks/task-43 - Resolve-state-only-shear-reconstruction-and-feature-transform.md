---
id: TASK-43
title: Resolve state-only shear reconstruction and feature transform
status: Done
assignee:
  - '@hcairney'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-14 17:42'
labels:
  - implementation
milestone: m-7
dependencies: []
references:
  - implementation_guide.md
ordinal: 43000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.5; 1.4.

The next actor uses one local flow input per cell, chi=abs(U_y)*y^2/nu, rather than hiding global case information in normalization. The approved initial transform is log1p(chi), with no additional scale, running normalization or clipping.

Approved reconstruction: use actual finite-volume faces and cell-average velocity. At an interior cell, differentiate the quadratic whose averages match that cell and its two neighbours. At the wall cell, constrain the quadratic by U(0)=0 and the first two cell averages. At the centreline cell, constrain it by U_y(h)=0 and the final two cell averages. Require at least three cells.

Approved range scope: use only the matching equilibrium C=kappa and van Driest cases on the frozen unforced study mesh. This selects initial preprocessing but does not bound later nonlinear states; finite range excursions are reported without clipping and nonfinite values fail.

Approved ownership and compatibility: one authoritative standalone C++ feature builder, exposed through Python, supplies shear, raw chi and transformed observations. State-only experiments use new feature/model/experiment identities and fresh compatible replay; coordinate weights and replay are not silently reused. Actor and critic feature schemas remain independent, while TASK-46 owns the three critic contexts.

Parallel-work decision: TASK-41 and TASK-42 are running on another machine and are not inputs to this implementation or its two-profile range study. TASK-43 may proceed independently, but TASK-48 remains directly blocked by TASK-42 so the state-only comparison cannot be frozen before coordinate-only assessment.

Scope guard: use scalar cell inputs only; no actor stencil. Preserve the guide contracts and milestone gate. Add focused tests for the stated behaviour; software and numerical verification are not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 An authoritative standalone C++ builder accepts actual faces, cell-average velocity and positive nu; returns cell shear, chi=abs(U_y)*y^2/nu and log1p(chi); uses the approved interior, no-slip wall and symmetric-centreline quadratic reconstruction; and explicitly rejects fewer than three cells, invalid geometry, incompatible sizes, non-positive nu and nonfinite data.
- [x] #2 Independent analytic cell-average fixtures verify constant, linear, quadratic and smooth profiles on uniform and stretched meshes, including wall and centreline treatment, refinement behaviour, output ownership and finite results; Python-binding results agree with the same C++ implementation.
- [x] #3 A reproducible range artifact for only the matching equilibrium C=kappa and van Driest cases records source/configuration/code identities, raw and log1p cell values, summary quantiles and boundary-region checks. The evidence supports frozen log1p(chi) with no extra scaling, normalization or clipping; later finite range excursions remain accepted and reportable.
- [x] #4 A strict scalar state-feature schema records the chi definition, reconstruction version and log1p transform. Actor preprocessing exposes one transformed chi column and cannot accept target data, separate coordinates, G, u_tau, h-based normalization, reference coefficients or case-wide statistics; actor and critic schemas remain independently configurable.
- [x] #5 State-only model, experiment and replay compatibility is explicit and tested: fresh state-only identities are required, coordinate-only weights or replay cannot be silently loaded or resumed, and TASK-46 can add its three critic contexts without changing the approved actor feature definition.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 All acceptance criteria have focused automated evidence, and relevant existing standalone C++ and Python-binding regression tests pass in the supported build configurations.
- [x] #2 The C=kappa and van Driest range study is reproducible from identified retained inputs and publishes inspectable machine-readable values and a concise review report.
- [x] #3 D8/D18, the implementation guide and feature/schema documentation are updated during implementation to record the approved reconstruction, transform, range scope, ownership, compatibility and evidence limits.
- [x] #4 Callback scheduling, coupled relaxation/tolerances and the three concrete critic contexts remain outside TASK-43 and are left to TASK-44 through TASK-46.
- [x] #5 Completion claims distinguish software/numerical verification from physical validation, and no state-only comparison is frozen before TASK-42 is complete.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Establish the baseline: inspect the current geometry/state, binding, observation-schema and model/replay compatibility paths; locate the retained matching C=kappa and van Driest profiles; run the focused existing C++ and Python tests before changing source.
2. Define the small public C++ result/API with explicit units, shapes, ownership and failure behaviour for faces, cell-average velocity and nu. Keep it independent of Python and return shear, raw chi and log1p(chi).
3. Red-green-refactor the numerical kernel: first add independent analytic cell-average tests for interior quadratic reconstruction, wall U(0)=0, centreline U_y(h)=0, uniform/stretched meshes, refinement and invalid inputs; then implement the minimum C++ reconstruction and feature calculation that satisfies them.
4. Expose the same builder through the Python binding and add parity, dtype/shape, ownership and nonfinite/error propagation tests. Do not add a second production reconstruction in Python.
5. Add the versioned scalar state-feature schema and one-column actor observation path. Generalize model/experiment compatibility only as needed to keep actor and critic schemas independent, and add leakage tests for forbidden actor inputs.
6. Add strict state-only model, experiment and replay identities with negative tests showing that coordinate-only weights, observations and replay cannot be silently reused or resumed.
7. Build a reproducible range-study command for the retained matching equilibrium C=kappa and van Driest profiles. Save raw/log1p values, quantiles, wall/interior/centreline checks and all input/code/configuration identities; review for reconstruction spikes and confirm the approved unscaled, unclipped log1p transform.
8. During implementation, update D8/D18, the implementation guide and feature/schema documentation with the approved contracts, range evidence and limits. Do not pull callback scheduling, coupled convergence or concrete critic-context work into TASK-43.
9. Run the focused and relevant regression suites in supported configurations, record commands/results and any checks not run, and verify every acceptance and Definition of Done item before finalization.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented standalone v1 C++ cell-average quadratic builder and strict Python binding; strict scalar actor schema and separate state model/experiment/replay identities; retained TASK-22 two-profile range artifact and report. Debug Python-enabled and Release no-Python CTest: 29/30 pass with GIT_DIR/GIT_WORK_TREE set (the remaining runner integration expects git identity *absent* and passes alone without those vars); the two git-dependent implicit study tests pass with those vars. Thus all 30 pass in each configuration under their intended git environment. Release Python-enabled BUILD_TESTING=OFF: 211 targeted Python tests pass (one pre-existing CUDA driver warning). Range regeneration is byte-for-byte identical (sha256 057149f9df4a3486e3f3dc59af6e4e09ea6a536192976dde7dbac900c652b04c). git diff --check clean. No callback schedule, coupled tolerances, critic contexts, physical validation or state-study freeze claimed.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @hcairney
created: 2026-10-14 17:22
---
User approved the reconstruction, initial log1p transform, authoritative C++ builder, compatibility rules and two-profile C=kappa/van-Driest range scope. TASK-43 is authorized to proceed in parallel while TASK-41/42 run on another machine; no source or project-document edits are part of this planning update.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented and numerically verified standalone state-only shear/chi/log1p features, Python actor schema and fresh state model/experiment/replay identities; published reproducible matching C=kappa/van Driest range evidence and updated D8/D18/guide. All relevant C++ and Python tests pass under their supported build/git contexts; this is not physical validation.
<!-- SECTION:FINAL_SUMMARY:END -->
