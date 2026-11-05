---
id: TASK-056
title: Plot actor-update sensitivity and saturation across episodes
status: Done
assignee:
  - '@pi'
created_date: '2026-11-05 22:20'
updated_date: '2026-11-05 22:21'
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
- [x] #1 Read actor steps only from training-records.jsonl and show signed sensitivity, absolute sensitivity, and lower/upper saturation in three side-by-side panels against completed episode.
- [x] #2 Show individual update dots and per-episode mean lines, signed zero reference, and saturation percentages from 0 to 100.
- [x] #3 Document usage, test extraction and plot contents and CLI export, and generate a plot for the supplied live run.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Follow the standalone critic plot conventions and test actor-only diagnostic extraction.
2. Add three side-by-side panels with update dots and episode means, plus CLI export.
3. Test plot data, validation, and CLI; document usage and inspect the live-run image.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Test-first extraction and plot implementation. Verified .venv/bin/python -m pytest tests/test_plot_actor_sensitivity.py tests/test_plot_critic_loss.py -q: 20 passed. git diff --check passed. Generated and visually inspected actor-sensitivity.png for the supplied live run: 84 episodes and 840 actor updates, with three side-by-side panels, individual batch dots, episode means, signed zero reference, and lower/upper saturation percentages. README documents interpretation and usage.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_actor_sensitivity.py and nine tests for actor-only extraction, validation, three side-by-side panels, mean/dot coordinates, and safe CLI image export. Documented usage and generated the live-run image. Verified 20 focused plotting tests and visually checked the output.
<!-- SECTION:FINAL_SUMMARY:END -->
