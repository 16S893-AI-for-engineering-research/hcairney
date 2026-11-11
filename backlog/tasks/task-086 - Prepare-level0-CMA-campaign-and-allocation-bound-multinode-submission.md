---
id: TASK-086
title: Prepare level0 CMA campaign and allocation-bound multinode submission
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-11 07:25'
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
