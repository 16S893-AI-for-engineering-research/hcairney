---
id: TASK-53.4
title: Add wall-unit velocity comparisons to forcing sweeps
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-22 16:52'
updated_date: '2026-10-22 16:53'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add optional top-level dns_reference path relative to sweep TOML, validate the existing percent-commented y/h, y+, U+ format before solves and retain reference data/hash. Existing configs stay usable without guessing a DNS case.
2. Test then add separate velocity-profiles.png for complete candidates: fixed sqrt(G*h) wall units, actual cell centres, ordinary matching-closure unforced baseline, all ordinary members and complete mean; side-by-side DNS comparison. Without a configured DNS, label its absence explicitly.
3. Preserve LES plots and incomplete safeguards, document config/output conventions and run focused regression tests plus a bounded real-solver check.
<!-- SECTION:PLAN:END -->
