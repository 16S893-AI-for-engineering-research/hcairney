---
id: TASK-041
title: Plot cumulative global absolute error by window or episode
status: Done
assignee:
  - '@codex'
created_date: '2026-11-02 16:44'
updated_date: '2026-11-02 16:46'
labels: []
dependencies: []
ordinal: 44000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare cumulative diagnostic histories whose windows or episodes begin at different solver times, using the existing instantaneous plotting script as the command-line model.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Each window or episode is plotted separately, with repeated bin globals included once per endpoint.
- [x] #2 Every series starts at zero flow-through times and plots expose both flow-through times and solver steps.
- [x] #3 Usage documents the time origin and checks cover grouping, offsets, and malformed input.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read cumulative CSV endpoints grouped by run, segment, environment, and window or episode; validate repeated global values. 2. Plot error against per-series flow-through time from the first recorded sample and against actual solver steps in separate panels. 3. Document usage and verify grouping, changing time steps, invalid input, and image output.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Validation: 11 tests passed in tests/test_plot_cumulative_error.py, including window/episode grouping, repeated bins, resumed identities, variable time steps, invalid input, plot coordinates, and CLI PNG generation. Inspected generated image; git diff --check passed. First recorded endpoint defines zero flow-through times; separate panels retain actual solver steps without implying a shared time-to-step mapping.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_cumulative_error.py and documented usage. Each window or episode has its own curve starting at zero flow-through times, plus a matching solver-step panel. Verified with 11 passing tests and inspection of generated PNG.
<!-- SECTION:FINAL_SUMMARY:END -->
