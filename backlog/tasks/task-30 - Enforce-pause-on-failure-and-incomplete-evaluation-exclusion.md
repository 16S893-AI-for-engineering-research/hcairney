---
id: TASK-30
title: Enforce pause-on-failure and incomplete-evaluation exclusion
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 03:03'
labels:
  - decision-needed
milestone: m-4
dependencies:
  - TASK-29
references:
  - implementation_guide.md
ordinal: 30000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.8; 7 Phase 7a.

Purpose: make the current scripted evaluation run stop cleanly on convergence failure, preserve attempts and diagnostics, and exclude failed or incomplete results from accepted scoring and later training/policy selection. The learner has not yet been implemented.

Agreed scope: no recovery-boundary record, continuation authorization, persistent learner pause controller or resume workflow is required in this task. Do not automatically retry or recover. Stop the current run with an explicit failure outcome. Later learner integration must enforce the guide's pause/review rule; recovery and resume controls are deferred to that work. This narrows present implementation scope, not permission to silently continue after failure.

Guide interpretation: the Phase 7a phrase finite-action failure targets conflicts with initial Section 6.8 policy. Follow stop/exclusion; failure scores are not training targets. Penalty-based replay remains deferred.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Any convergence failure stops the current evaluation run cleanly with an explicit unsuccessful outcome, retains attempts and available diagnostics, consumes the declared attempt budget and excludes the evaluation from accepted profile scoring, later replay and policy promotion. The same outcome handling must be reusable by later selection solves; implementing selection or a learner pause controller is out of scope.
- [ ] #2 Programming/configuration errors stop explicitly rather than being converted to numerical failures or penalty targets; interruption remains incomplete, not a completed numerical failure or a valid profile score.
- [ ] #3 Tests prohibit partial successful commits, redraw-until-success, automatic noise backoff, actor resets and fabricated equilibrium records. No automatic retry, recovery or continuation occurs after failure; recovery-boundary and resume interfaces are deferred.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User narrowed scope: because no learner exists yet, TASK-30 only needs clean run termination and failure/incomplete-result exclusion. Recovery-boundary records and authorization are not implementation blockers or deliverables. Future learner integration must retain the pause/review contract. TASK-29 remains the prerequisite. No code implemented in this scope update.
<!-- SECTION:NOTES:END -->
