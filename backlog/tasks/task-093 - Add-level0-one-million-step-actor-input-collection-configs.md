---
id: TASK-093
title: Add level0 one-million-step actor input collection configs
status: In Progress
assignee:
  - '@codex'
created_date: '2026-11-12 22:03'
labels: []
dependencies: []
ordinal: 90000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Collect four reusable fixed-actor field snapshots for offline CMA initialization analysis, based on the existing Re550 level0 eleven-bin direct-force width-0.1 TXE1 precursor. Configuration only; no preparation or solver launch is authorized.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A distinct precursor/solver config pair preserves the base actor, mesh, restart, forcing and timestep and runs exactly 1000000 additional steps without an additional settling period.
- [ ] #2 LOCAL_ACTOR source fields and mu_sgs are exported every 250000 steps for four snapshots at absolute steps 2250000, 2500000, 2750000 and 3000000.
- [ ] #3 Configuration loading and managed solver-input generation are checked without preparing or launching a run; the base config remains unchanged.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the base pair under a distinct collection name. 2. Use the first 250k interval as the required precursor settling label and three 250k measurement windows, with independent field output across all intervals. 3. Validate config and managed input without preparation or launch.
<!-- SECTION:PLAN:END -->
