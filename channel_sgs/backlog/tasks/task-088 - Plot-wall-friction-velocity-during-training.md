---
id: TASK-088
title: Plot wall friction velocity during training
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-11 17:23'
updated_date: '2026-11-11 17:26'
labels: []
dependencies: []
ordinal: 85000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Inspect wall friction drift from a specified CharLES force_all.dat without reconstructing flow fields; use combined streamwise wall force and wall area with reference density.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script plots instantaneous friction velocity versus recorded step and saves an image.
- [x] #2 Dashed reference defaults to 1 and is configurable; density defaults to 1.
- [x] #3 Tests cover conversion, invalid input, and plotting/CLI output.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a tested reader for step, combined area, viscous streamwise force and force scaling. 2. Add plot and CLI following existing script conventions, with reference and density options. 3. Run focused tests and render the supplied force file.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
35 focused tests passed (new utau tests plus existing CMA history tests). Rendered and visually inspected the supplied w7 force file at /tmp/channel_sgs_utau_training.png. Conversion uses combined area without an extra factor of two, undoes force scaling, and uses a configurable fixed reference density.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_utau_training.py with timestep plotting, configurable dashed reference (default 1), density (default 1), image output and optional display. Verified analytical force conversions, input errors, plot data/reference styling, CLI PNG/SVG output, and a real-file render.
<!-- SECTION:FINAL_SUMMARY:END -->
