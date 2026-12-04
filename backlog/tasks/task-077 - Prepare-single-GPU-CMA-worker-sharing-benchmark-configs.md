---
id: TASK-077
title: Prepare single-GPU CMA worker-sharing benchmark configs
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-09 09:11'
updated_date: '2026-11-09 09:16'
labels: []
dependencies: []
ordinal: 77000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare short, non-scientific worker-sharing comparisons without launching jobs. User approved population 2 for the one-worker case because CMA requires at least two candidates; other populations match worker counts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Four configurations use one GPU and 1/2/4/8 workers with populations 2/2/4/8 and one generation.
- [x] #2 Every candidate receives 1000 warmup plus 9000 collection steps, including the second sequential candidate.
- [x] #3 Document launch preparation and limitations; validate without solver execution or changes to original checkout.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse qualified level-1 direct-force inputs read-only and the development solver. 2. Add four isolated campaigns with shared GPU ordinal 0, one generation, and 1000-step warmup/9000-step collection. 3. Document single-node submission and comparison limits; run CPU-only configuration preparation and budget checks.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
All four configs passed prepare_cma_config using the original venv read-only with PYTHONPATH selecting the development checkout. Assertions verified worker counts, repeated device 0, populations, one generation, both warmups=1000, collection=9000, budgets of 20000 steps for w1 and 10000 per worker otherwise, and absent campaign output directories. git diff --check passed. README documents qualified level-1 baseline, pinned node, approval/resource requirements, and throughput/startup comparison caveats. No solver, MPI, GPU work, builds or jobs executed; existing unrelated modifications untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added configs/cma_gpu_sharing with four independent single-GPU CMA campaigns, shared solver input and preparation/comparison documentation. CPU-only preparation and explicit settings/budget assertions passed for all four. Runs remain unlaunched.
<!-- SECTION:FINAL_SUMMARY:END -->
