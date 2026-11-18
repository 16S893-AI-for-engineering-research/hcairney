---
id: TASK-130
title: Report equal-bin endpoint errors in initial comparison
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-18 00:32'
updated_date: '2026-11-18 00:32'
labels: []
dependencies: []
ordinal: 127000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The initial comparison needs terminal error summaries for DSM and Constant Actor, using the existing collection diagnostic error definition and averaging the five completed collection windows equally. Preserve the user-edited velocity limits.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Report each case mean equal-bin absolute error from collection endpoints, excluding warmup and intermediate rows.
- [ ] #2 Average absolute bin errors within each window before averaging windows; do not calculate error after folding the channel or averaging windows.
- [ ] #3 Tests verify reported errors and preserve the current plot limits; run on both requested cases.
<!-- AC:END -->
