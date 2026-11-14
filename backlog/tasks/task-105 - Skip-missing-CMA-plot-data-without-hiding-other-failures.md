---
id: TASK-105
title: Skip missing CMA plot data without hiding other failures
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-14 02:50'
updated_date: '2026-11-14 02:50'
labels: []
dependencies: []
ordinal: 99000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The CMA analysis wrapper currently stops on partially populated runs. The user wants absent plot inputs skipped, while genuine failures remain fatal.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All five plotters can be skipped for absent or empty input through the analysis wrapper
- [ ] #2 Malformed data and other failures stop the wrapper
- [ ] #3 Tests cover skipping and fatal failures
<!-- AC:END -->
