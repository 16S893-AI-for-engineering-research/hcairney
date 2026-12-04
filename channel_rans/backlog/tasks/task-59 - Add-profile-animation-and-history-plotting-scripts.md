---
id: TASK-59
title: Add profile animation and history plotting scripts
status: Done
assignee:
  - '@pi'
created_date: '2026-10-07 14:00'
updated_date: '2026-10-07 14:04'
labels: []
dependencies: []
ordinal: 59000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need quick visual inspection of runner CSV outputs without writing plotting code.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Profile script produces a compact MP4 from a specified profiles CSV
- [x] #2 History script produces three time-history figures covering flow, momentum diagnostics, and energy entries
- [x] #3 Usage and dependencies documented; scripts checked against steady artifacts and missing diagnostics
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Use stdlib CSV parsing with schema checks and NaN gaps for missing diagnostics; implement headless Matplotlib CLI scripts with fixed animation limits and three unit-separated history figures; document and smoke-test outputs.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added headless profile MP4 and three history plotting CLIs, shared schema-v1 loader, usage documentation, and parser tests. Verified both scripts on runs/steady and copies with all optional diagnostics empty; generated MP4s and all three PNGs in /tmp/channel-plots. Two unittest checks passed; git diff --check passed. Matplotlib installed only in temporary test venv.
<!-- SECTION:FINAL_SUMMARY:END -->
