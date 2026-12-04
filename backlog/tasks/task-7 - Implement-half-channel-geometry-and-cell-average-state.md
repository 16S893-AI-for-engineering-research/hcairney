---
id: TASK-7
title: Implement half-channel geometry and cell-average state
status: Done
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-07 01:49'
labels: []
milestone: m-1
dependencies:
  - TASK-3
references:
  - implementation_guide.md
modified_files:
  - CMakeLists.txt
  - DECISIONS.md
  - README.md
  - configs/provisional_tanh_n64_a2.json
  - docs/configuration-schema-v1.md
  - implementation_guide.md
  - include/channel_rans/Config.h
  - include/channel_rans/Grid.h
  - include/channel_rans/State.h
  - src/Config.cpp
  - src/Grid.cpp
  - src/State.cpp
  - tests/cpp/configuration_test.cpp
  - tests/cpp/geometry_state_test.cpp
ordinal: 7000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.1; 7 Phase 1.

All fluxes, targets, rewards and volume sampling must use the same cell-average geometry.

Agreed D4 choices (recorded here; source and other documentation updates are deferred until implementation):
- Support generated uniform and one-sided tanh meshes only; no public arbitrary-face-coordinate input.
- Tanh faces: y_j = h * [1 - tanh(a * (1 - j/N)) / tanh(a)], j=0,...,N. The wall is at 0 and centreline at h; positive a clusters near the wall.
- Provisional explicit example: kind=tanh, cell_count=64, stretching_parameter=2. This is not an implicit parser default or a scientifically qualified production mesh.
- Refine with fixed h and fixed a while doubling N: 64, 128, 256, 512, ...; uniform meshes also refine by doubling N.
- Deliberately extend configuration schema v1, preserving existing uniform configurations. Every run explicitly specifies kind and cell_count. Tanh additionally requires stretching_parameter; uniform rejects that field. Retain strict unknown-key rejection and no implicit defaults.
- Tanh requires finite a > 0. Exactly uniform spacing uses kind=uniform, not a=0. Reject invalid or unrepresentable generated geometry, including collapsed cells, nonfinite values and invalid distances. Do not silently clamp parameters or repair meshes; do not impose an arbitrary scientific upper bound on a.
- Implementation conventions: face-midpoint cell centres, immutable geometry after construction, owned finite cell-average velocity values checked against geometry size, and width-weighted integration.

No mesh-family decision remains blocking TASK-7. Production cell counts, qualified stretching strength and adequacy thresholds remain open for TASK-12 (laminar/transient), TASK-16 and TASK-18 (nonlinear/production).

Scope guard: preserve guide contracts and this milestone gate. Boundary flux formulas, advancement, convergence criteria, physical-model validation and arbitrary imported meshes are outside this task. Focused test success is not physical-model validation. Current authorization covers task planning only; implementation and updates to other files have not begun.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Generated uniform and one-sided tanh meshes follow the documented mappings and provide N+1 strictly increasing finite faces spanning [0,h], N face-midpoint centres, positive widths, and positive interior centre-to-centre and boundary centre-to-face distances. Geometry is immutable after construction and has no periodic indexing or wraparound coupling.
- [x] #2 Tanh construction requires finite stretching_parameter > 0; uniform is the explicit choice for zero stretching. Invalid h or N, nonfinite geometry, collapsed cells and invalid distances fail clearly without silent parameter clamping or mesh repair. No arbitrary scientific upper bound on stretching is introduced.
- [x] #3 The public geometry API supports generated families only, with no arbitrary-face-coordinate input. Owned cell-average velocity state rejects mismatched array lengths and nonfinite values at its validation boundaries.
- [x] #4 Width-weighted integration of a finite constant field equals h times that constant within a documented floating-point tolerance on both families; state values are treated as cell averages, not point samples.
- [x] #5 Configuration schema v1 is deliberately extended: uniform requires explicit kind and cell_count and rejects stretching_parameter; tanh requires explicit kind, cell_count and finite positive stretching_parameter. Missing, unknown and inappropriate fields fail; existing uniform configurations remain supported without implicit defaults. Serialization and resolved metadata preserve the selected mesh settings.
- [x] #6 A checked-in explicit tanh example uses N=64 and a=2 and is labelled provisional, not numerically qualified. Documented refinement holds h and a fixed and doubles N through 64, 128, 256, 512, ...; tests establish reproducibility and nested faces within floating-point tolerance for both families without claiming solution adequacy.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused geometry/state and configuration tests cover the acceptance criteria, including N=1, representative uniform/tanh meshes, small positive stretching, rejected zero/negative/nonfinite stretching, invalid dimensions/counts, representability failures, mismatched arrays and nonfinite state; checks remain effective in Release builds.
- [x] #2 Existing configuration/CLI regression tests and the added C++ tests pass in the supported Debug and Release test workflows; task implementation notes record commands and results without claiming physical-model validation.
- [x] #3 DECISIONS.md D4 is updated with the selected mapping, provisional N=64/a=2 and fixed-parameter refinement sequence; remaining adequacy decisions stay assigned to TASK-12, TASK-16 and TASK-18.
- [x] #4 docs/configuration-schema-v1.md is updated to describe the deliberate compatible extension, exact grid fields, conditional requirements, validation, serialization and lack of implicit defaults. implementation_guide.md Sections 4.1 and Phase 1 are updated or cross-referenced to these choices without changing fixed numerical contracts.
- [x] #5 An explicit provisional tanh example is added under configs/ while retaining the existing uniform Phase-0 fixture. Geometry/state API conventions and reproducible refinement instructions are documented, including cell-average semantics, no arbitrary-face input and no numerical-adequacy claim.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Before implementation, re-read TASK-7, D4, the guide geometry contracts and current build/configuration/tests. Start task execution only when implementation is authorized; this planning update leaves status To Do.
2. Add focused test-first geometry/state coverage under tests/cpp and register it with CMakeLists.txt. Cover both mappings, N=1, endpoints, centres, widths/distances, wall clustering, nonperiodic layout, constant integration, invalid inputs/state and fixed-parameter refinement. Test numerically small positive a and representability failures without introducing a public arbitrary-face API.
3. Implement generated immutable geometry and owned cell-average state in include/channel_rans/ and src/. Use stable evaluation of the agreed tanh mapping and validate finite strictly ordered faces, widths and distances. Preserve endpoints by construction; reject collapsed geometry rather than repairing it. Provide checked width-weighted integration and state validation. Do not implement fluxes or advancement.
4. Extend include/channel_rans/Config.h and src/Config.cpp for the conditional tanh stretching_parameter under schema v1. Preserve old uniform inputs, strict key checking and explicit required values. Update serialization/resolved metadata and add regression coverage in tests/cpp/configuration_test.cpp and relevant tests/cmake CLI tests. Do not enable unsupported solver modes or numerical artifact generation.
5. Add an explicit provisional tanh configuration under configs/ with cell_count=64 and stretching_parameter=2, retaining configs/phase0_software_example.json as the existing uniform software fixture. Document fixed-h/fixed-a refinement at N=64,128,256,512,... and verify generated coarse/fine face nesting within a justified roundoff tolerance; this is geometry evidence only.
6. During implementation, update DECISIONS.md D4, docs/configuration-schema-v1.md and implementation_guide.md Sections 4.1/Phase 1 (or appropriate cross-references). Record the exact mapping, field names, API conventions, generated-only scope, provisional example and refinement recipe. Keep adequacy thresholds and production qualification explicitly deferred to their owner tasks. These documentation/configuration changes are required later, not authorized by the present planning-only request.
7. Run the supported Debug and Release builds/tests, including existing configuration and CLI regressions. Record commands/results and any limitations in the task. Review acceptance criteria and Definition of Done against evidence before checking items or finalizing; do not infer physical-model validity from test success.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented generated immutable uniform/tanh half-channel geometry and owned validated cell-average velocity state with checked width-weighted integration. Added strict conditional schema-v1 tanh configuration support, resolved metadata serialization, provisional N=64/a=2 configuration, C++/CLI tests, and D4/schema/guide/README documentation.

TDD evidence: the first geometry target failed at configure because Grid.cpp was absent; after the initial implementation, the focused test exposed a face-midpoint expression mismatch, which was corrected before the test passed. The configuration test then failed to compile because GridConfig lacked stretching_parameter; the schema implementation made it pass.

Verification: `./scripts/check_clean_builds.sh "$PWD/build/task-7-clean"` completed fresh standalone Debug and Release configure/build/test workflows. All 7 CTest tests passed in each build, including geometry/state, uniform and tanh configuration/CLI regressions, and inherited-fast-math rejection. These are geometry/software checks and do not establish mesh adequacy or physical-model validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented TASK-7's generated half-channel geometry and cell-average state contracts. The core now provides immutable uniform and one-sided tanh meshes with stable generation, strict representability checks, owned finite velocity cell averages, and width-weighted integration. Schema v1 now conditionally supports explicit tanh stretching while preserving explicit uniform configurations and resolved metadata. Added the provisional N=64/a=2 fixture, focused geometry/configuration/CLI regressions, and updated D4, schema, guide, and README documentation. Fresh Debug and Release workflows passed all 7 CTest tests via `./scripts/check_clean_builds.sh "$PWD/build/task-7-clean"`; this verifies software/geometry behavior, not numerical adequacy or physical-model validity.
<!-- SECTION:FINAL_SUMMARY:END -->
