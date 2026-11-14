---
id: TASK-109
title: Support fresh-process CMA analysis with combined worker diagnostics
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-14 23:36'
updated_date: '2026-11-14 23:38'
labels: []
dependencies: []
ordinal: 107000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Fresh-process runs place solver outputs in separate worker evaluation directories. Analysis must combine diagnostic generations without multiplying plots, while preserving segment-local plots, histograms, and movies and support for persistent runs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Each segment and worker has one cumulative and one instantaneous diagnostic plot overlaying evaluations with generation colorbars and correct objective weighting.
- [ ] #2 Fresh-process probe frames and movies are generated under segment plots/, histograms/, and diagnostics/ outputs without collisions or lost evaluation ordering.
- [ ] #3 Existing run layouts, missing-data skips, and error reporting remain covered by regression tests.
<!-- AC:END -->
