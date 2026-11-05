---
id: TASK-055
title: Plot per-episode critic loss trajectories
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-05 22:08'
updated_date: '2026-11-05 22:08'
labels: []
dependencies: []
ordinal: 58000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare critic learning within each episode-triggered training cycle and across early versus late episodes using recorded training diagnostics.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script reads training-records.jsonl and plots every available critic trajectory, excluding actor steps and cycles without updates.
- [ ] #2 Uses within-cycle critic iterations, coolwarm episode colours, a completed-episode colour bar, and log loss by default with a linear option.
- [ ] #3 Tests cover extraction, invalid or empty data, plot contents, and command-line image export; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Follow existing standalone plotting-script conventions.
2. Test extraction of critic-only cycle trajectories, then implement it.
3. Test and add coolwarm plotting and CLI export with log/linear scales.
4. Document usage and verify against the supplied run.
<!-- SECTION:PLAN:END -->
