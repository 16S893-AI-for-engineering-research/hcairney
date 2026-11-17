---
id: TASK-128
title: Add local-actor precursor coefficient histograms
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-17 20:05'
labels: []
dependencies: []
type: feature
ordinal: 126000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Precursor measurement windows need coefficient distributions directly comparable with CMA rollouts. Implement source changes for review only; user prohibits all compilation/linking until review. DSM must remain unaffected.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Local-actor precursor windows save CMA-equivalent sampled clipped coefficient statistics, excluding settling and resetting between windows.
- [ ] #2 Defaults and configurable interval/bin width are validated and budgeted; DSM has no histogram allocation/output.
- [ ] #3 A separate plotting command produces one CMA-style histogram per precursor window.
- [ ] #4 Tests and documentation cover sampling, validation, plotting, and unchanged DSM behavior; native/GPU verification is explicitly deferred until build approval.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add test coverage without invoking compilation. 2. Share bounded GPU coefficient collection between CMA and fixed actor; connect precursor step/window lifecycle and output. 3. Add configuration validation, reservations, completed-run validation and shared plotting. 4. Run pure Python checks only, document native test commands for later, and leave task pending review/build verification.
<!-- SECTION:PLAN:END -->
