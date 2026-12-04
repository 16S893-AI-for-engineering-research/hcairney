---
id: TASK-070
title: Add bin-count and pretrained-actor precursor configuration sweep
status: Done
assignee:
  - '@pi'
created_date: '2026-11-09 02:31'
updated_date: '2026-11-09 02:32'
labels: []
dependencies: []
ordinal: 73000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare 13/15/17/19 scoring bins and level1/level2 DSM-pretrained actors while preserving the original level1 direct-width0.1 three-million-step precursor. User requests configuration files only and will construct/validate mappings and prepare/run precursors separately. This is not CMA work.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Four mapping construction and four validation configs reference the level1 mesh with power-law exponent 1.25 and nonempty construction rule.
- [x] #2 Eight precursor config pairs distinguish actor training level and bin count; all other parsed settings and solver inputs match the original case.
- [x] #3 Configuration-only checks pass; no mapping artifacts, prepared runs, solver runs, or existing run files are changed.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add four level1 mapping construction/validation config pairs using bins_per_side 6/7/8/9.
2. Copy baseline precursor settings into eight uniquely named configurations, selecting production-actor.json for level1 training and dsm-pretraining-level2-actor.json for level2 training.
3. Check TOML syntax, path pairing, unchanged baseline settings and solver input content without constructing/validating mappings or preparing/running solvers.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created 24 configuration files in the original checkout (non-CMA configuration-only work). Read-only assertions using .venv/bin/python -B passed for all TOML contents, shared mapping paths, actor provenance, unchanged parsed baseline settings, and solver input equality except the actor-level comment. New mapping artifacts and run directories are absent; git diff --check passes and git status shows only new config paths. System python3 lacked tomllib, so checks were rerun successfully with the existing project environment. No mapping construction/validation or precursor preparation/execution was performed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added four construction/validation config pairs and eight precursor pairs for 13/15/17/19 bins with level1/level2 pretrained actors. All cases preserve the level1 baseline physics and 3M-step schedule. Verified all 24 files with read-only TOML/path/provenance and baseline comparison assertions; mapping creation/validation and precursor execution remain for the user.
<!-- SECTION:FINAL_SUMMARY:END -->
