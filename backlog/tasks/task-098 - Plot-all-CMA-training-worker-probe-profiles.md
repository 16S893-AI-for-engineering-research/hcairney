---
id: TASK-098
title: Plot all CMA training worker probe profiles
status: Done
assignee:
  - '@pi'
created_date: '2026-11-13 07:01'
updated_date: '2026-11-13 07:05'
labels: []
dependencies: []
ordinal: 94000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Comparing worker velocity profiles across CMA segments currently requires plotting each probe file manually. Add a run-level plotting script using the existing probe conventions.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Every numbered probe file under each segment worker produces a PNG under segment/plots/worker; missing or empty probe folders are skipped.
- [x] #2 All plots share labels and axis limits across the run, preserve existing profile formatting and normalization, and have only worker and step in titles.
- [x] #3 Automated tests cover traversal, all timesteps, shared axes, output placement, and CLI errors.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect run layouts and reuse existing probe parsing, normalization, and figure formatting.
2. Add run-level discovery and one PNG per probe file with run-wide limits and simple worker/step titles.
3. Test traversal, shared plotting settings, CLI errors, and existing script behavior.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reused the existing parser, normalization, and extracted figure helper. Velocity limits span the whole run plus the reference with 5% padding; y/h stays 0–1. Multiple probe folders retain relative paths to prevent collisions. Validation: 26 tests passed across both probe plotting test files; git diff --check passed; inspected a generated PNG for title and label layout.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_cma_training_probe_profiles.py to plot every numbered worker probe into segment-local plots directories with shared axes and worker/step titles. Existing single-profile behavior is preserved through a shared figure helper. Verified with 26 passing tests covering traversal, PNG output, shared axes and normalization, missing folders, malformed inputs, duplicate steps, and existing CLI behavior.
<!-- SECTION:FINAL_SUMMARY:END -->
