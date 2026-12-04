---
id: TASK-143
title: Add optional No SGS velocity baseline to CMA animation
status: Done
assignee:
  - '@openai'
created_date: '2026-11-22 03:37'
updated_date: '2026-11-22 03:39'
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
- [x] #1 The --no-sgs flag loads the shared No SGS baseline; without it no baseline data is required.
- [x] #2 An optional --nosgs-run overrides the default run and the baseline remains fixed across frames.
- [x] #3 Tests cover the optional curve and CLI loading.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for a fixed optional No SGS curve and CLI export/loading. 2. Reuse read_nosgs_profiles and its default run; add opt-in flags and matching baseline style. 3. Run relevant tests and inspect a preview.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reused read_nosgs_profiles, DEFAULT_NOSGS_RUN and the gray dashed x-marker baseline style. Tests exercise optional fixed curve and real GIF export with isolated data readers for disabled/default/override CLI cases. Related tests: 64 passed. Inspected synthetic /tmp/cma-training-nosgs-preview.png and CLI help; git diff --check clean. No full training movie regenerated.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added opt-in --no-sgs and --nosgs-run to CMA training animation, using the shared five-export baseline loader and selected reference. Verified with 64 related tests, GIF exports, CLI help and a rendered preview.
<!-- SECTION:FINAL_SUMMARY:END -->
