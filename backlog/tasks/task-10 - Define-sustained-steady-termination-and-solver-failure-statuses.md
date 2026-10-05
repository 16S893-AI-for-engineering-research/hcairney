---
id: TASK-10
title: Define sustained steady termination and solver failure statuses
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-1
dependencies:
  - TASK-9
references:
  - implementation_guide.md
ordinal: 10000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.2–4.3; 6.8.

Learning must not label a stopped transient or a tiny-step plateau as an equilibrium.

Open decisions / blockers: D13 convergence thresholds, observation interval and sustained-window counts await refinement; preliminary test values must be labeled provisional.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Steady acceptance requires momentum residual and interval profile change together for a sustained window, with stress diagnostics reported.
- [ ] #2 Small-step and end-time tests cannot falsely return steady success; budgets and failure reasons survive in the result.
- [ ] #3 Convergence status is distinct from target fit, configuration/programming errors and interruption.
<!-- AC:END -->
