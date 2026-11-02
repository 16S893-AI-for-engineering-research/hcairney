---
id: TASK-042
title: Plot instantaneous absolute error per bin
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-02 19:00'
updated_date: '2026-11-02 19:00'
labels: []
dependencies: []
ordinal: 45000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to compare spatial-bin errors over time without changing the existing global-error plotting workflow.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The --bins flag draws one absolute-error trace per spatial bin using coolwarm ordered from lower blue through centerline gray to upper red.
- [ ] #2 Without --bins the existing global plot is unchanged; bin plots retain its layout and axes with bin-specific title and ylabel.
- [ ] #3 Tests cover bin values, colors, invalid CSV input, and existing global behavior.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for per-bin histories and unchanged global output.
2. Add --bins with ordered coolwarm traces while retaining existing plot formatting.
3. Test invalid bin data, rendered coordinates/colors, and CLI output; run plotting regression tests.
<!-- SECTION:PLAN:END -->
