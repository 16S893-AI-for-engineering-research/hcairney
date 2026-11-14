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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add an opt-in --skip-missing-data flag to the CMA plotters, using explicit no-data conditions rather than matching general error output.
2. Enable the flag in cma_analysis.sh; retain ordinary fatal exit handling.
3. Test all five plotters on missing and malformed inputs, plus the wrapper and existing plotting tests.
<!-- SECTION:PLAN:END -->
