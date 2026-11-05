---
id: TASK-052
title: Add optional shading and inspection windows to instantaneous error plots
status: To Do
assignee: []
created_date: '2026-11-05 17:50'
labels: []
dependencies: []
references:
  - scripts/plot_instantaneous_error.py
ordinal: 55000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to enable collection highlighting explicitly and inspect a solver-step interval without replacing the full-run plot or resetting elapsed flow-through time.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Collection shading is off by default and enabled with --shading in both plot modes, still limited to training collection rows.
- [ ] #2 --inspect-window BEGIN_STEP END_STEP sets exact x limits using recorded times or interpolation between samples, preserves the original time origin, and rejects reversed, equal, or out-of-data bounds.
- [ ] #3 Default inspected filenames include the step range and preserve global/bin distinction; --output overrides the default.
- [ ] #4 Tests cover both flags, their combination, axis limits and labels, validation, and output naming; documentation includes usage.
<!-- AC:END -->
