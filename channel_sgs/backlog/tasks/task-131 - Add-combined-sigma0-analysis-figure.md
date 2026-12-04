---
id: TASK-131
title: Add combined sigma0 analysis figure
status: Done
assignee:
  - '@pi'
created_date: '2026-11-18 01:48'
updated_date: '2026-11-18 01:51'
labels: []
dependencies: []
ordinal: 128000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Combine the parameter scales and clipped coefficient response panels from the manual scale report in one reusable plotting script, with the labels and arrangement requested by the user.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script produces one figure with parameter scales spanning the top and clipped coefficient response and wall-normal RMS side-by-side below, with the requested labels.
- [x] #2 Saved statistics and parameter order are preserved; wall-normal coordinates are normalized by an explicit channel half-height.
- [x] #3 Tests cover panel layout, data selection, normalization, and file export.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read the saved report CSV tables and preserve the existing plot conventions.
2. Add the combined three-panel script with configurable half-height and PNG/PDF export.
3. Test layout, data selection, normalization, and CLI output; render the requested report for visual inspection.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified 12 tests passing across the new plotting tests and existing report tests. Rendered the requested manual scale report and visually checked all three panels, labels, and legends. Existing report test emits one pre-existing zero/log-scale warning.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_sigma0_analysis.py, reading saved report CSVs and exporting a combined PNG/PDF with the requested arrangement and labels. Supports explicit channel half-height and alternate input/output directories. Verified data preservation, normalization, layout, zero handling, and CLI export with 12 passing tests; inspected the rendered Re2000 figure.
<!-- SECTION:FINAL_SUMMARY:END -->
