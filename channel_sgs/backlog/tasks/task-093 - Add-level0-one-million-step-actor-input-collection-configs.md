---
id: TASK-093
title: Add level0 one-million-step actor input collection configs
status: Done
assignee:
  - '@codex'
created_date: '2026-11-12 22:03'
updated_date: '2026-11-12 22:06'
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
- [x] #1 A distinct precursor/solver config pair preserves the base actor, mesh, restart, forcing and timestep and runs exactly 1000000 additional steps without an additional settling period.
- [x] #2 LOCAL_ACTOR source fields and mu_sgs are exported every 250000 steps for four snapshots at absolute steps 2250000, 2500000, 2750000 and 3000000.
- [x] #3 Configuration loading and managed solver-input generation are checked without preparing or launching a run; the base config remains unchanged.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the base pair under a distinct collection name. 2. Use the first 250k interval as the required precursor settling label and three 250k measurement windows, with independent field output across all intervals. 3. Validate config and managed input without preparation or launch.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created configs/precursor_Re550_level0_dsm_actor_11bins_direct_width0p1_txe1_1m_inputs/{precursor.toml,charles_ig.in}. Shortened run.id to satisfy the existing 64-character limit; directory keeps the descriptive name. Python validation loaded base/new configs, generated managed input without creating a run, verified unchanged actor/mesh/forcing/timestep directives, source/final steps and all four output steps. git diff --check passed. The broader tests/test_precursor.py pytest invocation timed out after 120 seconds without a result; no passing suite result is claimed. No preparation or solver launch performed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added the separate one-million-step pi5 input-collection config pair with 250k field-output cadence and mu_sgs reconstruction data. Direct config/managed-input validation confirmed exactly four scheduled snapshots and unchanged base physics settings without creating or launching a run. Broader pytest attempt timed out after 120 seconds.
<!-- SECTION:FINAL_SUMMARY:END -->
