---
id: TASK-53.4
title: Add wall-unit velocity comparisons to forcing sweeps
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-22 16:52'
updated_date: '2026-10-22 16:52'
labels: []
dependencies: []
parent_task_id: TASK-53
ordinal: 91000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Extend the existing LES fluctuation plots with a separate velocity-profile figure so users can inspect closure baseline, forcing spread, mean shift and agreement with a chosen DNS reference.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Each complete candidate produces a separate two-panel side-by-side figure with U+ horizontal and y+ vertical: realizations, matching unforced closure and ensemble mean on the left; DNS and ensemble mean on the right.
- [ ] #2 Sweep TOML selects a DNS reference using existing project loading and fixed wall-unit conventions; invalid references fail clearly and existing configs remain usable.
- [ ] #3 Existing LES plots and incomplete-ensemble safeguards are preserved; focused tests and user documentation cover the addition.
<!-- AC:END -->
