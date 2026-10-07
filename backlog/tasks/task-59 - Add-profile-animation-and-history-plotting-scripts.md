---
id: TASK-59
title: Add profile animation and history plotting scripts
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-07 14:00'
updated_date: '2026-10-07 14:00'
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
- [ ] #1 Profile script produces a compact MP4 from a specified profiles CSV
- [ ] #2 History script produces three time-history figures covering flow, momentum diagnostics, and energy entries
- [ ] #3 Usage and dependencies documented; scripts checked against steady artifacts and missing diagnostics
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Use stdlib CSV parsing with schema checks and NaN gaps for missing diagnostics; implement headless Matplotlib CLI scripts with fixed animation limits and three unit-separated history figures; document and smoke-test outputs.
<!-- SECTION:PLAN:END -->
