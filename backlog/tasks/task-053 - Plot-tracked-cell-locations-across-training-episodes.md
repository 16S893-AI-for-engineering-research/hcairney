---
id: TASK-053
title: Plot tracked-cell locations across training episodes
status: To Do
assignee: []
created_date: '2026-11-05 19:10'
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
