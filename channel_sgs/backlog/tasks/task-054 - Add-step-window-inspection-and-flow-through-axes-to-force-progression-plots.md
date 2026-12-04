---
id: TASK-054
title: Add step-window inspection and flow-through axes to force progression plots
status: Done
assignee:
  - '@pi'
created_date: '2026-11-05 21:58'
updated_date: '2026-11-05 22:01'
labels: []
dependencies: []
references:
  - scripts/plot_instantaneous_error.py
ordinal: 57000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to inspect PI controller history over a chosen step range with the same time and step axes as instantaneous diagnostics. Elapsed time must start at the first PI table entry, not the inspection window.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Both force plots use elapsed flow-through times below and solver steps above, with Lx=6.282 and Ux=20.990166 defaults and positive finite CLI overrides.
- [x] #2 Step-window inspection supports interpolated boundaries, preserves the original time origin, rejects invalid ranges, and saves distinct inspection filenames.
- [x] #3 Tests cover coordinates, axes, inspection, parser validation, and CLI image output while preserving relative error and controller terms.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for PI time parsing and flow-through coordinates, then implement time-based plotting and shared axis setup for both force plots.
2. Add inspection-window tests and CLI options matching instantaneous diagnostics, including interpolated endpoints and distinct filenames.
3. Test invalid inputs, duplicate-step handling, singleton history, relative-error preservation, and end-to-end image output; run both plotting test suites.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added PI time parsing, first-entry elapsed flow-through coordinates, shared lower time/upper step axes, interpolated inspection windows, positive finite Lx/Ux options, and distinct inspection filenames. Baseline instantaneous plotting tests: 49 passed. New coordinate tests first failed on missing time; window tests first failed on missing inspect_window support, then passed after implementation.

Verification: MPLBACKEND=Agg .venv/bin/python -m pytest tests/test_plot_force_progression.py tests/test_plot_instantaneous_error.py -q: 86 passed. git diff --check passed. Both plots also rendered successfully from an existing 9,058-step solver log with an inspection window. Existing instantaneous script/test edits were left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added step-window inspection and matching flow-through-time/solver-step axes to both force progression plots. Time uses the first logged PI row and defaults Lx=6.282, Ux=20.990166, with CLI overrides. Inspection interpolates boundaries without resetting time and writes distinct filenames. Verified by 86 plotting tests, clean diff checks, and rendering both plots from a real 9,058-step solver log.
<!-- SECTION:FINAL_SUMMARY:END -->
