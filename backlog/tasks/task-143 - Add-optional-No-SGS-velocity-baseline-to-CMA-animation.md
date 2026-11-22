---
id: TASK-143
title: Add optional No SGS velocity baseline to CMA animation
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-22 03:37'
updated_date: '2026-11-22 03:37'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for a fixed optional No SGS curve and CLI export/loading. 2. Reuse read_nosgs_profiles and its default run; add opt-in flags and matching baseline style. 3. Run relevant tests and inspect a preview.
<!-- SECTION:PLAN:END -->
