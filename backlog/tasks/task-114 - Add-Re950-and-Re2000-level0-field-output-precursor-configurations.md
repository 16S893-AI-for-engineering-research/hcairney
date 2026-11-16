---
id: TASK-114
title: Add Re950 and Re2000 level0 field-output precursor configurations
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-15 21:50'
updated_date: '2026-11-16 00:10'
labels: []
dependencies: []
ordinal: 112000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare separate input-collection configurations for offline CMA scale analysis using the existing Reynolds-specific precursors. Existing managed runs must remain untouched; preparation, solver launch, and offline analysis are outside this request.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Two distinct level0 input-collection configs preserve Reynolds-specific actors, flows, forcing and limits while matching Re550's 250k settling plus three 250k measurement windows.
- [x] #2 Both inputs export the pi5 reconstruction fields every 250k steps, producing four expected snapshots at absolute steps 2250000, 2500000, 2750000 and 3000000.
- [x] #3 Focused configuration checks pass and documentation reflects 1m_inputs paths, the shorter schedule and separate preparation/launch.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Update regression expectations to the Re550 1M collection schedule.
2. Rename the two input-collection variants to 1m_inputs and change schedules, run identities, and comments.
3. Update documentation and rerun focused CPU checks; do not prepare or launch runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added separate level0 3M _inputs variants; only run identities and field-output directives differ from the existing Reynolds-specific configurations (apart from comments). Retained original limits; output size and runtime remain unmeasured. Initial regression run failed for the missing new files with 12 existing checks passing; final focused CPU run passed all 18 tests in tests/test_precursor_reynolds_configs.py and tests/test_precursor_txe1_config.py. git diff --check passed. Documentation explains twelve expected exports, warmup inclusion, optional final-four selection, and separate preparation/launch. No managed runs prepared or launched.

User requested exact Re550 schedule instead of 3M: renamed variants and run paths to 1m_inputs, set 250k settling plus three 250k windows, and aligned conditional-probe write/reset to 250k. Four exports now end at absolute step 3000000. Updated tests first: four expected missing-path failures, twelve passing checks. Final focused run: 18 passed in 0.59s; git diff --check passed. No remaining 3m_inputs references in configs or the focused test. Existing production configurations and managed runs unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Re950/Re2000 level0 field-collection configs now match Re550: 1M additional steps and four 250k-spaced exports at absolute steps 2250000 through 3000000. Renamed to 1m_inputs, updated probe cadence and documentation. Verified with 18 focused CPU tests and git diff --check; no preparation or solver launch.
<!-- SECTION:FINAL_SUMMARY:END -->
