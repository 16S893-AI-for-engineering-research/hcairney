---
id: TASK-140
title: Add no-SGS probe velocity to initial comparison
status: In Progress
assignee:
  - '@codex'
created_date: '2026-11-20 17:04'
labels: []
dependencies: []
ordinal: 137000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare the existing DSM and constant-actor profiles with the no-SGS run using its five final probe exports; estimate a comparable equal-bin error without collection diagnostics.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Velocity panel includes no-SGS profile averaged equally over channel halves and exports 1600000 through 2000000; scalar panels unchanged.
- [ ] #2 Report estimated equal-bin absolute relative error before folding/time averaging, with tests for weighting and missing exports.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Confirm probe format and reference error normalization. 2. Test and implement a no-SGS reader and velocity-only curve with CLI override. 3. Run regression tests and generate the default figure.
<!-- SECTION:PLAN:END -->
