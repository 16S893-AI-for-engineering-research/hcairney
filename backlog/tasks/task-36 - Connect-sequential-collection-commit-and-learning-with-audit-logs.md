---
id: TASK-36
title: 'Connect sequential collection, commit and learning with audit logs'
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
updated_date: '2026-10-11 18:52'
labels:
  - implementation
milestone: m-5
dependencies:
  - TASK-34
references:
  - implementation_guide.md
ordinal: 35000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.7; 8.

The order evaluate/finalize/commit/train/next-snapshot is a scientific and reproducibility boundary.

User-approved sequencing: implement the collection/update loop after TASK-34, before TASK-35 calibration. Use explicit, versioned, intentionally provisional learner, replay and exploration settings. These enable software checks and short calibration pilots, not comparison studies or claims of calibrated defaults. TASK-35 uses this same loop to select and freeze initial settings.

Decision status: preserve existing versioned contracts; this task does not resolve numeric calibration choices.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Training CLI uses one snapshot/noise draw, completes the solve, commits an eligible group, performs configured updates and only then takes the next snapshot.
- [ ] #2 Callback/solve paths cannot optimize, draw exploration or emit iteration transitions; pause/interruption preserves all attempts and prevents updates from rejected evaluations.
- [ ] #3 Append-only manifests and update logs include actor versions, losses/gradient norms, critic action sensitivity, record age, saturation and attempted-solve budget accounting.
- [ ] #4 The loop accepts and records explicit versioned learner, replay and exploration settings labeled provisional for integration checks and calibration pilots; no hidden calibrated defaults or automatic tuning are introduced.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved moving loop implementation before calibration. TASK-36 now follows TASK-34 and precedes TASK-35; task IDs remain unchanged.
<!-- SECTION:NOTES:END -->
