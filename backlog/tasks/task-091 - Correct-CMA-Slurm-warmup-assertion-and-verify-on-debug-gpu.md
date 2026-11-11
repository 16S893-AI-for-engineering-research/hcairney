---
id: TASK-091
title: Correct CMA Slurm warmup assertion and verify on debug-gpu
status: Done
assignee:
  - '@pi'
created_date: '2026-11-11 18:42'
updated_date: '2026-11-11 18:55'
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
- [x] #1 Slurm resume test expects collection after the configured 20-step initial warmup from step zero
- [x] #2 Relevant CMA regression suite is run in a CPU-only debug-gpu allocation with job ID, hostname, command, and complete results retained; any remaining failures are explicitly reported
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

Post-fix debug-gpu job 6219778 completed on d-7-1-1: 1114 passed, 2 failed, 58 skipped in 522.50 s; zero setup errors. Corrected Slurm resume test passed (2.923 s), and all 20 tests in test_cma_slurm_campaign.py passed. Wider suite is NOT green: test_level0_campaign_settings_and_budget expects collection_steps 400000 but config has 250000 (already recorded in TASK-090); test_minimal_script_dispatches_one_controller[False-local] expects 20 CPUs but inherits SLURM_CPUS_PER_TASK=4 from this allocation, which the submission script correctly forwards. Neither unrelated test/config was changed. Evidence and exact commands: artifacts/task091/README.md, baseline-6219762.log/.xml/-accounting.txt and regression-6219778.log/.xml/-accounting.txt. git diff --check and bash -n scripts/test-task091-cpu.sh passed. No real solver or GPU execution.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Corrected the stale Slurm resume collection start from 120 to 20 after reproducing it on debug-gpu (6219762). Wider compute-node run 6219778 on d-7-1-1 verified the correction and all 20 Slurm campaign tests. Overall: 1114 passed, 2 unrelated submission-test failures, 58 opt-in skips; suite remains non-green. Added a reproducible CPU-only batch script and retained complete evidence under artifacts/task091/.
<!-- SECTION:FINAL_SUMMARY:END -->
