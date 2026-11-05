---
id: TASK-054
title: Add step-window inspection and flow-through axes to force progression plots
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-05 21:58'
updated_date: '2026-11-05 22:00'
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
- [ ] #1 Both force plots use elapsed flow-through times below and solver steps above, with Lx=6.282 and Ux=20.990166 defaults and positive finite CLI overrides.
- [ ] #2 Step-window inspection supports interpolated boundaries, preserves the original time origin, rejects invalid ranges, and saves distinct inspection filenames.
- [ ] #3 Tests cover coordinates, axes, inspection, parser validation, and CLI image output while preserving relative error and controller terms.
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
<!-- SECTION:NOTES:END -->
