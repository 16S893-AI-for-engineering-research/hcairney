---
id: TASK-36
title: 'Connect sequential collection, commit and learning with audit logs'
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - implementation
milestone: m-5
dependencies:
  - TASK-35
references:
  - implementation_guide.md
ordinal: 36000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.7; 8.

The order evaluate/finalize/commit/train/next-snapshot is a scientific and reproducibility boundary.

Decision status: no additional design choice is resolved by this task; use the versioned decisions and validated settings from its dependencies.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Training CLI uses one snapshot/noise draw, completes the solve, commits an eligible group, performs configured updates and only then takes the next snapshot.
- [ ] #2 Callback/solve paths cannot optimize, draw exploration or emit iteration transitions; pause/interruption preserves all attempts and prevents updates from rejected evaluations.
- [ ] #3 Append-only manifests and update logs include actor versions, losses/gradient norms, critic action sensitivity, record age, saturation and attempted-solve budget accounting.
<!-- AC:END -->
