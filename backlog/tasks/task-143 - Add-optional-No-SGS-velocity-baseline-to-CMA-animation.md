---
id: TASK-143
title: Add optional No SGS velocity baseline to CMA animation
status: To Do
assignee: []
created_date: '2026-11-22 03:37'
labels: []
dependencies: []
ordinal: 140000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Allow direct comparison of CMA velocity profiles with the same No SGS baseline used by plot_initial_comparison.py.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The --no-sgs flag loads the shared No SGS baseline; without it no baseline data is required.
- [ ] #2 An optional --nosgs-run overrides the default run and the baseline remains fixed across frames.
- [ ] #3 Tests cover the optional curve and CLI loading.
<!-- AC:END -->
