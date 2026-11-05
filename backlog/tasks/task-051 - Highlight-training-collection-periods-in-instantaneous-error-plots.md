---
id: TASK-051
title: Highlight training collection periods in instantaneous error plots
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-05 17:44'
updated_date: '2026-11-05 17:44'
labels: []
dependencies: []
references:
  - scripts/plot_instantaneous_error.py
ordinal: 54000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Training error plots currently hide the distinction between warmup and collection. Use the diagnostic CSV metadata to make collection periods visible without highlighting precursor measurement periods.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Both global and bin plots shade consecutive training collection entries transparent red over the full axes height, without spanning intervening warmup entries.
- [ ] #2 Precursor rows and CSVs without phase/run metadata remain unshaded; repeated bin rows do not duplicate shading.
- [ ] #3 Tests cover metadata selection, period boundaries, both plot modes, and CLI output; plotting documentation explains shading.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve existing history reader outputs; read optional training/collection metadata into unique solver steps.
2. Test and add full-height transparent red spans from the first to last sampled entry of each consecutive collection group, with no extrapolation across warmup.
3. Wire both CLI modes, document sample-boundary behavior, and run plotting regression tests.
<!-- SECTION:PLAN:END -->
