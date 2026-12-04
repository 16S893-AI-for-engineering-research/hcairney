---
id: TASK-103
title: Add magnitude-initialized level0 CMA config with stress probes
status: Done
assignee:
  - '@pi'
created_date: '2026-11-13 23:21'
updated_date: '2026-11-13 23:25'
labels: []
dependencies: []
ordinal: 99000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a separate variant of the sensitivity sigma0 0.3, 250k warmup case for comparing the channel stress contributions. The magnitude-scale artifact will arrive through a later merge and must not be required for local checks. Do not launch solver work.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 New config preserves the source case except for unique campaign identity/output directory, magnitude initialization artifact, expanded stress probe and force interval 500.
- [x] #2 README explains stress outputs, collection windows and missing artifact requirement; original config is unchanged.
- [x] #3 Local structural checks validate TOML and probe expressions without requiring external inputs or launching a solver.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the source case into a magnitude_sigma3em1_warmup250k_stress variant with a unique campaign ID and run directory. 2. Update the artifact, force interval, stress definitions/probe and README only. 3. Compare TOML and solver input against the original, check expressions and run relevant local tests without launching a solver.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created configs/cma_Re550_level0_11bins_magnitude_sigma3em1_warmup250k_stress with probe prefix cprobes_ig/stress and unique campaign/run directory. Strict config loading and scripted comparisons passed; all eight VARS expressions expand without unresolved definitions. Original config has no diff. README documents outputs, averaging and intentional missing artifact. Existing config/input tests: 130 passed using offline uv with Python 3.12, pytest and numpy. No solver or Slurm jobs launched; tensor-expression runtime behavior remains untested.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added separate magnitude-initialized level0 sigma0 0.3 / 250k warmup stress-output config, force interval 500 and explanatory README. Verified intended-only settings changes and definition expansion; 130 existing config/input tests passed. External artifact not required for these checks; original case untouched.
<!-- SECTION:FINAL_SUMMARY:END -->
