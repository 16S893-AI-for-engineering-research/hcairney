---
id: TASK-131
title: Add combined sigma0 analysis figure
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-18 01:48'
updated_date: '2026-11-18 01:49'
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
- [ ] #1 Script produces one figure with parameter scales spanning the top and clipped coefficient response and wall-normal RMS side-by-side below, with the requested labels.
- [ ] #2 Saved statistics and parameter order are preserved; wall-normal coordinates are normalized by an explicit channel half-height.
- [ ] #3 Tests cover panel layout, data selection, normalization, and file export.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read the saved report CSV tables and preserve the existing plot conventions.
2. Add the combined three-panel script with configurable half-height and PNG/PDF export.
3. Test layout, data selection, normalization, and CLI output; render the requested report for visual inspection.
<!-- SECTION:PLAN:END -->
