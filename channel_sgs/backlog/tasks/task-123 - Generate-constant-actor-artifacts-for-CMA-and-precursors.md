---
id: TASK-123
title: Generate constant actor artifacts for CMA and precursors
status: Done
assignee:
  - '@pi'
created_date: '2026-11-17 05:05'
updated_date: '2026-11-17 05:14'
labels: []
dependencies: []
ordinal: 121000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Support starting CMA and fixed-actor precursors from a network with zero weights and biases except an output bias of 0.01, without inventing training history. Preserve existing pretrained behavior and do not launch campaigns.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Generator creates validated CMA artifact, precursor snapshot, deployment contract and hash manifest in a fresh directory with configurable in-bounds output bias defaulting to 0.01
- [x] #2 CMA accepts constructed artifacts while pretrained loading remains unchanged; invalid artifacts are rejected
- [x] #3 Tests verify constant parameters and inference, CMA starting centre, precursor compatibility, bounds and overwrite protection; usage is documented
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a strict constructed constant-actor format and generator with explicit source precisions and fresh-directory output.
2. Extend only the CMA loader; retain pretrained validation unchanged.
3. Test parameters, inference, invalid input, CMA centre and precursor preparation using real small fixtures.
4. Document commands and run focused regressions; no solver launches.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented constructed-artifact generator, strict CMA loading, precursor snapshot export, documentation and focused tests. CPU-only debug-gpu job 6269566 passed 22 tests. Expanded job 6269587 passed 136 tests with one test-only attribute typo (corrected); expanded rerun submitted as 6269594. Initial login-node baseline timed out; subsequent checks use bounded debug-gpu allocations.

Final verification: CPU-only debug-gpu job 6269595 COMPLETED 0:0 (4 CPUs, 16 GiB, no GPUs), 248 tests passed in 15.38 seconds. Evidence: slurm_logs/task123-6269595.out and artifacts/task123/checks-6269595.xml. Includes generator CLI, pi5/pi10 ReLU/tanh, exact starting parameters, float32 inference, real CMA centre and precursor preparation, bounds, corruption and overwrite rejection, plus CMA/config/run/search-scale/pretraining/snapshot regressions. Job 6269594 collected no tests due to an incorrect test filename; corrected in successful job 6269595. git diff --check passed. No solver or campaign launched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added a strict constant-actor artifact and generator producing actor.json for CMA plus actor.dpg, deployment contract and hash manifest for precursors. Preserved pretrained validation and existing configuration formats. Documented usage and added bounded CPU-only test runner. Verified with 248 passing tests in debug-gpu job 6269595 and clean diff whitespace checks; no CFD validity claim or solver launch.
<!-- SECTION:FINAL_SUMMARY:END -->
