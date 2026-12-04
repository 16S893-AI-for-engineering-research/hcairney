---
id: TASK-112
title: Prepare Re950 and Re2000 pretrained-actor precursors on both level0 meshes
status: Done
assignee:
  - '@openai'
created_date: '2026-11-15 19:37'
updated_date: '2026-11-15 19:40'
labels: []
dependencies: []
ordinal: 110000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare the newly supplied level0 actors at their target Reynolds numbers on level0 and level0_coarse, using the existing Re550 precursor workflow without launching solver jobs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Four precursor pairs select the requested actors, meshes, matching forcing profiles and Reynolds numbers, with 500k settling and five 500k windows and existing 11-bin mappings.
- [x] #2 Mesh-specific Re950 and Re2000 scoring references are prepared and validated from existing DNS data.
- [x] #3 Checks and usage notes cover all four configurations and any starting-flow caveats.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the mesh-matched Re550 3M configurations, selecting each new actor, its documented Reynolds number, and matching forcing profile. Retain existing mesh-specific Re550 DSM starting flows and document the transition.
2. Add preparation and validation configs for all four mesh/Re reference combinations and generate the references on a CPU allocation.
3. Add focused configuration checks and usage notes; run CPU tests on debug-gpu without launching a solver.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added four precursor pairs and eight reference prepare/validate configs. Retained existing Re550 mesh-specific DSM STEP 2000000 flows; documented higher-Re transition and unverified timestep/settling suitability. CPU job 6261862 completed with exit 0, preparing and validating all four references against source and mesh (47104 level0 cells / 5632 coarse cells); reports: artifacts/task112/references-6261862.log. CPU job 6261863 completed with exit 0: 32 tests passed, including all 8 new parameterized config checks plus reference CLI tests; log: artifacts/task112/checks-6261863.log. git diff --check passed. No managed precursor preparation or solver launch performed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Configured each new Re950/Re2000 level0 actor on level0 and level0_coarse with 3M steps, 500k warmup, five 500k windows and existing 11-bin mappings. Generated all four mesh/Re scoring references; added reproducible reference configs and usage notes. Verified via CPU allocations 6261862 (reference prepare/validate) and 6261863 (32 passing tests). Solver execution remains separately approved work.
<!-- SECTION:FINAL_SUMMARY:END -->
