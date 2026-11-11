---
id: TASK-086
title: Prepare level0 CMA campaign and allocation-bound multinode submission
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-11 07:25'
updated_date: '2026-11-11 07:32'
labels: []
dependencies: []
ordinal: 83000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare the level0 campaign from the expected STEP 5000000 precursor restart and extend the minimal TXE1 submit workflow for four nodes with two dedicated-GPU workers per node. Work belongs in channel_sgs per the updated AGENTS.md and explicit user instruction. Approved: population 8, sigma0 0.01, seed 17, 100 generations, 100k initial/ordinary warmup, 400k collection and 48-hour allocation. Offline sigma checks and solver execution are separate.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Level0 config retains precursor physical settings and expected inputs with the approved optimizer and evaluation settings.
- [ ] #2 Submit workflow binds worker node slots and controller address within an allocation, launches one controller and preserves single-node submission.
- [ ] #3 Host-only tests cover binding, invalid allocations and submit commands; usage and resource assumptions are documented. No solver build or real job is performed.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Test allocation binding and submission with scheduler substitutes, retaining local-mode behavior.
2. Extract the existing TOML-copy logic into a tested helper; bind explicit numbered node slots and the first allocated node controller address; launch one CPU-only controller for Slurm mode.
3. Add level0 config and physical solver input; retain the current 20 CPU/180 GiB per-node envelope, with 9 CPU/80 GiB worker steps, two distinct GPU ordinals per node and 48-hour allocation.
4. Document submission and pending precursor/sigma/resource checks; run host-only regression checks without building or launching a solver.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented allocation-bound submit helper, backward-compatible local dispatch and four-node level0 campaign. Baseline 56 checks passed; initial focused regression 157 passed. Broader fake-Slurm campaign checks fail with connection refused, reproduced using untouched HEAD sources in /tmp/channel-sgs-baseline-2Fsjbs. A later broader suite yielded 224 passed and one timing-sensitive remote cleanup failure; rerunning that case separately. No real scheduler job, MPI, GPU solver or build was used.
<!-- SECTION:NOTES:END -->
