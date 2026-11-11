---
id: TASK-091
title: Correct CMA Slurm warmup assertion and verify on debug-gpu
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-11 18:42'
updated_date: '2026-11-11 18:45'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Use README CPU compiler/header/thread/scratch setup in a bounded debug-gpu allocation. 2. Reproduce the stale Slurm resume assertion on the compute node before changing it. 3. Correct only the expected collection start from 120 to 20. 4. Run the wider documented CMA regression selection on debug-gpu and retain logs, scheduler metadata, and any failures.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added scripts/test-task091-cpu.sh using README compiler/header/thread/scratch settings and the wider selection in docs/cma-exchange.md. Submitted baseline job 6219762 to default_group/debug-gpu: one node/task, four CPUs, 16 GiB, 15 minutes, no GPU request and no real solver. Baseline runs the unchanged Slurm resume test before correcting the assertion.

Baseline job 6219762 ran on debug-gpu host d-7-1-1 and reached the intended assertion: actual collection_start_step 20 versus stale expectation 120 (1 failed, 66.45 s). Corrected only that expectation to 20. Full baseline log: artifacts/task091/baseline-6219762.log; JUnit XML alongside it.

Submitted post-fix wider documented CMA/returns/reporting/live/native regression selection as CPU-only debug-gpu job 6219778. Includes tests/test_cma*.py, hence the corrected Slurm resume test. Logs/JUnit report: artifacts/task091/regression-6219778.{log,xml}.
<!-- SECTION:NOTES:END -->
