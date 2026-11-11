---
id: TASK-091
title: Correct CMA Slurm warmup assertion and verify on debug-gpu
status: To Do
assignee: []
created_date: '2026-11-11 18:42'
labels: []
dependencies: []
references:
  - README.md
  - docs/cma-exchange.md
ordinal: 88000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Follow-up to TASK-090: a Slurm resume test retains collection_start_step 120 after activation moved to step zero. Login-node checks were blocked before this assertion. The user requests the correction and CMA suite verification using the documented compute-node CPU environment.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Slurm resume test expects collection after the configured 20-step initial warmup from step zero
- [ ] #2 Relevant CMA regression suite is run in a CPU-only debug-gpu allocation with job ID, hostname, command, and complete results retained; any remaining failures are explicitly reported
<!-- AC:END -->
