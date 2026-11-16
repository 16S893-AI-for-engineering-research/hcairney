---
id: TASK-122
title: Organize per-generation best CMA analysis frames and movies
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-16 22:38'
updated_date: '2026-11-16 22:39'
labels: []
dependencies: []
ordinal: 120000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need one chronological view of the best candidate in every generation across run segments, reusing rendered figures rather than running plotters again.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Existing segment analysis remains unchanged; best candidates are selected by minimum fitness across segments for each generation.
- [ ] #2 Available histogram, velocity, cs2, musgs, and stress frames are organized under best without rerendering, for persistent and fresh-process runs.
- [ ] #3 Best-frame movies are produced and an organize-only command supports existing rendered runs; tests and usage documentation cover the workflow.
<!-- AC:END -->
