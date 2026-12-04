---
id: TASK-090
title: Reset fresh CMA training step counters
status: Done
assignee:
  - '@pi'
created_date: '2026-11-11 18:01'
updated_date: '2026-11-11 18:18'
labels: []
dependencies: []
ordinal: 87000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Absolute restart steps shorten the first probe sampling interval when the new write interval does not divide the restart step. Fresh CMA runs should start their own step numbering while retaining flow fields and physical time.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Generated CMA inputs reset step to zero while user INIT remains rejected
- [x] #2 Budgets and startup checks use zero-based training positions; original restart metadata and time are retained
- [x] #3 Regression tests cover nonzero restart steps and documentation explains numbering
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect startup, metadata, and existing tests. 2. Add failing tests for generated reset and separate training positions. 3. Update input generation, budgets, and startup expectations without changing restart metadata. 4. Run CMA regression tests and document numbering.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Generated INIT step 0 and separate worker_start_positions; source restart step/time retained. Budget and startup expectations use effective positions. Updated fixture and campaign assertions and documented numbering. Verified red failures before implementation; final focused suite: 229 passed (config, solver input, integration, run, launcher, campaign, recovery, storage), git diff --check clean. Wider CMA suite: 558 passed, 40 skipped, 264 setup errors from missing nlohmann/json.hpp; failures also included simulated Slurm connection refusals and an existing configured collection_steps mismatch (250000 versus test expectation 400000). Local assertion failures from changed numbering were updated and focused rerun passed. No real GPU solver/probe-output run performed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Fresh CMA worker flows now reset their step counter while preserving physical time and source restart metadata. Generated inputs, stopping budgets, and startup checks agree on zero-based numbering. Documented behavior and verified with 229 focused tests; full native/GPU verification remains environment-limited.
<!-- SECTION:FINAL_SUMMARY:END -->
