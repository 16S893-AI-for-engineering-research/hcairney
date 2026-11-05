---
id: TASK-054
title: Add step-window inspection and flow-through axes to force progression plots
status: To Do
assignee: []
created_date: '2026-11-05 21:58'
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
