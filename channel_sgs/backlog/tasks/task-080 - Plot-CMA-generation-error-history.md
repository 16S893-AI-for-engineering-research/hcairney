---
id: TASK-080
title: Plot CMA generation error history
status: Done
assignee:
  - '@codex'
created_date: '2026-11-09 20:32'
updated_date: '2026-11-09 20:36'
labels: []
dependencies: []
ordinal: 78000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a quick view of CMA search progress directly from a run directory, without manually inspecting segment journals.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script plots completed-generation minimum, mean and maximum errors with a shaded range and cumulative best line.
- [x] #2 Default output is cma_history.png in the run directory; output override and optional display are supported.
- [x] #3 Tests cover multiple segments, partial journals, invalid data and saved output.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Read completed summaries across segments in name order, using the later summary if a generation is repeated; ignore incomplete generations and torn final JSON lines. Plot minimum/mean/maximum with shaded range and cumulative minimum. Add CLI save/show options and focused parser/plot/CLI tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
14 focused tests passed using .venv/bin/python -m pytest tests/test_plot_cma_history.py -q. Generated and visually inspected the default PNG for the sigma0=0.0003 run (3 completed generations). git diff --check passed. Interactive display was not manually exercised.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added scripts/plot_cma_history.py with shaded generation error range, mean and cumulative-best curves, default run-directory PNG output, --output and --show. Includes 14 passing parser, plot-data and CLI save tests; verified output on the requested run.
<!-- SECTION:FINAL_SUMMARY:END -->
