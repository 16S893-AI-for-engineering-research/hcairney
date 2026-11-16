---
id: TASK-121
title: Support DSM cs2 headers in probe profile plots
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-16 19:27'
labels: []
dependencies: []
type: bug
ordinal: 119000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The supplied DSM precursor writes avg(C_SMAG*C_SMAG) in cs2 probe files, while plotting currently requires avg(cs2_applied) and aborts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 DSM cs2 profiles plot for latest, exact-step, and range selections without changing raw values or count weighting.
- [ ] #2 Existing applied-cs2 and musgs plotting remains supported, with regression tests.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reproduce the DSM header failure in focused parser and CLI tests. 2. Accept the DSM header as a fallback for applied cs2 in the shared reader and document it. 3. Run probe plotting regressions and plot the supplied DSM files to a temporary output directory.
<!-- SECTION:PLAN:END -->
