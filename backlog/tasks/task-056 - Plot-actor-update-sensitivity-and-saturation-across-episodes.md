---
id: TASK-056
title: Plot actor-update sensitivity and saturation across episodes
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-05 22:20'
updated_date: '2026-11-05 22:20'
labels: []
dependencies: []
ordinal: 59000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Show the direction and strength of critic guidance at actual actor updates alongside action saturation, so blocked guidance is distinguishable from weak guidance. User requests three side-by-side panels.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Read actor steps only from training-records.jsonl and show signed sensitivity, absolute sensitivity, and lower/upper saturation in three side-by-side panels against completed episode.
- [ ] #2 Show individual update dots and per-episode mean lines, signed zero reference, and saturation percentages from 0 to 100.
- [ ] #3 Document usage, test extraction and plot contents and CLI export, and generate a plot for the supplied live run.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Follow the standalone critic plot conventions and test actor-only diagnostic extraction.
2. Add three side-by-side panels with update dots and episode means, plus CLI export.
3. Test plot data, validation, and CLI; document usage and inspect the live-run image.
<!-- SECTION:PLAN:END -->
