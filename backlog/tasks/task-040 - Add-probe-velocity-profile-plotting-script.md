---
id: TASK-040
title: Add probe velocity profile plotting script
status: Done
assignee:
  - '@codex'
created_date: '2026-11-02 07:32'
updated_date: '2026-11-02 07:34'
labels: []
dependencies: []
ordinal: 43000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare a selected conditional-probe snapshot against the Re550 mean profile without averaging across output files.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Select the highest probe timestep by default and support --step for an exact timestep.
- [x] #2 Overlay both channel halves against the reference with wall-to-center y/h from 0 to 1 and a shared reference centerline velocity scale.
- [x] #3 Save a plot and verify selection, coordinates, normalization, and useful input errors.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read the selected uvwp step file using its named cvar and streamwise-mean columns. 2. Reuse reference-profile parsing and normalize both channel halves by its centerline velocity. 3. Save a labeled plot and verify real-file output plus selection and input errors.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified real-directory latest selection (step 2930000) and explicit step 2900000; both PNGs saved successfully and the explicit-step plot was visually inspected. Controlled checks passed for numeric ordering despite file timestamps, exact selection, both wall-to-center mappings, shared reference normalization, empty-bin filtering, missing steps/directories, negative steps, and nonfinite input.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_probe_profile.py to compare one conditional-probe mean profile against Re550, reflecting both halves onto y/h in [0,1] and dividing all velocities by the reference centerline value. Verified real latest and explicit-step plots and controlled selection, mapping, normalization, and error checks.
<!-- SECTION:FINAL_SUMMARY:END -->
