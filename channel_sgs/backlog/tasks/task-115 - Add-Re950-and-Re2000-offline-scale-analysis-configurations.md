---
id: TASK-115
title: Add Re950 and Re2000 offline scale-analysis configurations
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-16 00:21'
updated_date: '2026-11-16 00:23'
labels: []
dependencies: []
ordinal: 113000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare the next offline stage while the input-collection precursors run. Match the Re550 v3 magnitude/sensitivity comparison using expected four-snapshot outputs and exact prepared deployment hashes. Do not run reconstruction or analysis yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Each Reynolds case has reconstruction config selecting the four expected level0 snapshots and its exact prepared deployment/contract/hash with 47104 cells per time and seed 17.
- [x] #2 Magnitude and sensitivity configs use the matching pretrained actor and reconstructed inputs with numerical settings identical to Re550 v3 and distinct output paths.
- [x] #3 Focused checks verify configs and usage documentation explains prerequisites and execution order without running analysis.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read Re550 reconstruction and v3 settings; obtain hashes from the two prepared deployment files.
2. Add test-first config checks, then six TOMLs under Reynolds-specific scale_analysis_v3 directories.
3. Document expected snapshots, exact deployment binding, command order, and no-overwrite behavior.
4. Run lightweight config tests and independently verify actual deployment hashes; no reconstruction or analysis execution.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added six configs under cma_Re950_level0_scale_analysis_v3 and cma_Re2000_level0_scale_analysis_v3. Reconstruction expects four snapshots at 2250000/2500000/2750000/3000000 and uses actual prepared actor.dpg SHA256 values, independently verified against trusted contracts with snapshots.load_snapshot. All analysis settings match Re550 v3 exactly; outputs are Reynolds-specific. Initial six config tests failed for missing files, final focused CPU command passed 24 tests in 0.38s; git diff --check passed. README documents prerequisites and stage ordering. No reconstruction, scale analysis, solver preparation or launch performed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added Reynolds-specific reconstruction, magnitude and sensitivity configs matching Re550 v3, with expected snapshot paths and verified prepared deployment hashes. Documented usage and checked 24 focused tests plus deployment/contract validation. Analysis remains unrun until precursor outputs are ready.
<!-- SECTION:FINAL_SUMMARY:END -->
