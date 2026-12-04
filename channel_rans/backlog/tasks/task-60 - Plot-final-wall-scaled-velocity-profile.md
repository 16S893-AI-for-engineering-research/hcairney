---
id: TASK-60
title: Plot final wall-scaled velocity profile
status: Done
assignee:
  - '@pi'
created_date: '2026-10-07 14:15'
updated_date: '2026-10-07 14:17'
labels: []
dependencies: []
ordinal: 60000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need a standalone plot of the final runner CSV with U+ horizontal and y+ vertical, optionally compared with the continuum laminar solution.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script plots a supplied schema-v1 final-profile CSV with U+ on x and y+ on y and saves a figure
- [x] #2 --laminar-ref adds the analytic half-channel laminar profile using the run wall scales
- [x] #3 Usage is documented and regression tests cover plotting and the reference
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse the schema-v1 CSV loader and headless plotting conventions. 2. Infer Re_tau from the outer face and centre/y+ scale in the CSV; plot continuum U+=y+*(1-y+/(2*Re_tau)) when requested. 3. Add regression tests, document usage, and smoke-test the supplied steady CSV.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_final_profile.py with U+ horizontal, y+ vertical, optional continuum laminar reference inferred entirely from CSV geometry and wall scaling, and PNG/PDF/SVG output. Documented usage in scripts/README.md. Verified five plotting/parser tests in channel-rans-dev and generated and visually inspected /tmp/channel_final_profile.png from runs/steady/channel_final_profile.csv with --laminar-ref. Default Python lacks NumPy; use the existing channel-rans-dev environment or install Matplotlib.
<!-- SECTION:FINAL_SUMMARY:END -->
