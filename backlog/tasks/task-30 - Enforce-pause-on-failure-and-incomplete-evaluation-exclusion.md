---
id: TASK-30
title: Enforce pause-on-failure and incomplete-evaluation exclusion
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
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

The initial contract deliberately does not train a failure-aware surrogate or use penalty targets.

Open decisions / blockers: The Phase 7a phrase finite-action failure targets conflicts with initial Section 6.8 policy; follow pause/exclusion, record the interpretation, and defer penalty-based replay explicitly.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Any convergence failure, including selection solves, pauses collection/training, retains attempts and diagnostics, consumes the declared attempt budget and blocks promotion/replay.
- [ ] #2 Programming/configuration errors stop explicitly; interruption remains incomplete, not a completed numerical failure or a valid profile score.
- [ ] #3 Tests prohibit partial commits, redraw-until-success, automatic noise backoff, actor resets and fabricated equilibrium records; recovery requires a recorded new boundary.
<!-- AC:END -->
