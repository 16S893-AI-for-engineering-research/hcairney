---
id: TASK-053
title: Plot tracked-cell locations across training episodes
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-05 19:10'
updated_date: '2026-11-05 19:10'
labels: []
dependencies: []
ordinal: 56000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user needs to inspect where tracked cells lie in y during a live training run without changing training. Saved episode selections and mesh coordinates already provide the data, but planned future episodes must not be mistaken for completed training.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A script accepts a parent run directory and saves a relative-frequency histogram and episode-by-position heatmap using completed episodes only.
- [ ] #2 Users can select a single completed episode for the histogram and set the histogram bin count and output directory.
- [ ] #3 Tests cover frequency arithmetic, completed-episode filtering, repeated cells across episodes, and plot generation; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read selections and mesh y coordinates, matching completed episode IDs across segment journals and ignoring an unfinished trailing journal line.
2. Add shared equal-width y/h bins, cumulative or selected-episode frequency histogram, and a per-episode normalized heatmap.
3. Test filtering, arithmetic, bad inputs and CLI output; document usage and smoke-test the supplied run.
<!-- SECTION:PLAN:END -->
