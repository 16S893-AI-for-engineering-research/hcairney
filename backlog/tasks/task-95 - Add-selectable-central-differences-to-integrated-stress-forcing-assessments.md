---
id: TASK-95
title: Add selectable central differences to integrated-stress forcing assessments
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-23 06:32'
updated_date: '2026-10-23 06:33'
labels: []
dependencies: []
references:
  - TASK-92
  - TASK-94
type: feature
ordinal: 97000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-94 found improved local derivative agreement with central differences but did not establish full convergence. User authorizes software implementation exposing forward/central selection through the TASK-92 frozen-actor forcing assessment, not an experimental launch. Preserve existing defaults, physics, actors, cases, references, tolerances, line search and budgets. Supply a separate central-1e-8 example; no retained-actor assessment, new reference generation or RL integration.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Solver accepts fd_scheme forward or central, defaults to unchanged forward behavior, and central probes reevaluate the full callback with honest finite-probe failures and budget accounting.
- [ ] #2 Assessment JSON exposes and records the resolved scheme; inspection/approval bind it and comparison rejects different derivative settings while historical artifacts remain readable.
- [ ] #3 Independent derivative and real-core solver/assessment tests cover accuracy, callback feedback, validation, probe failures, budgets and historical compatibility without weakening existing tests.
- [ ] #4 Documentation and separate central-1e-8 example describe selection, doubled derivative work and unchanged budgets; no assessment is launched.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve the existing forward path and add validated fd_scheme with two-sided full residual probes and unchanged work limits.
2. Exercise analytic derivative accuracy first, then real-core feedback, failures and budgets.
3. Reuse assessment control resolution and recorded protocols so selection binds approval and comparisons; test omitted historical forward settings and central routing.
4. Add separate central-1e-8 config and document inspect/approve workflow and cost. Run core-backed regressions and finish software-only handoff; no assessment launch.
<!-- SECTION:PLAN:END -->
