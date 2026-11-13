---
id: TASK-085
title: Prepare level0 CMA campaign and allocation-bound multinode submission
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-11 07:23'
updated_date: '2026-11-11 07:32'
labels: []
dependencies: []
ordinal: 80000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare the requested level0 campaign from the expected STEP 5000000 actor precursor restart. Extend the existing minimal TXE1 submit workflow to bind eight workers to four allocated nodes without changing active main-checkout runs. User approved population 8, sigma0 0.01, seed 17, 100 generations, 100k initial/ordinary warmup, 400k collection and 48-hour allocation; offline sigma checks and solver execution are separate.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Level0 config retains precursor physical settings and expected inputs with the approved optimizer and evaluation settings.
- [ ] #2 Submit workflow binds explicit worker node slots and controller address within an allocation, supports one controller and two distinct GPU selections per node, and preserves single-node submission.
- [ ] #3 Host-only tests cover binding, invalid allocations and submit commands; usage and remaining resource assumptions are documented. No solver build or real job is performed.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Superseded before code changes: user redirected work to channel_sgs under TASK-086 after updating AGENTS.md.
<!-- SECTION:NOTES:END -->
