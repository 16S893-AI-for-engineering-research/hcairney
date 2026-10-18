---
id: TASK-81
title: >-
  Add a configurable frozen-actor relaxation sweep runner without launching
  solves
status: Done
assignee:
  - '@pi'
created_date: '2026-10-18 23:18'
updated_date: '2026-10-18 23:23'
labels: []
dependencies: []
ordinal: 80000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User requests a Python wrapper and configuration to compare velocity relaxation for the retained TASK-79/80 actors from the original C=kappa velocity. Implement only; no experimental launch. Preserve historical evidence.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Preview lists configured cases without solving or creating run outputs; six new cases use original starts and retained actor hashes.
- [x] #2 Explicit launch runs isolated bounded cases with compatible iteration logs, results, no overwrite or rerun, and clear failure accounting.
- [x] #3 Configuration and documentation cover launch, limits, baseline references and future growth settings; bounded tests run without experimental solves.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse frozen stencil loader and solver callback interface; add validated standalone JSON sweep config with pinned inputs. 2. Implement read-only preview and explicit serial subprocess launch with exclusive outputs, time/storage limits and JSONL evidence. 3. Add fake-solver/process tests and launch documentation; run bounded tests and preview only.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented standalone scripts/run_solver_sweep.py, configs/relaxation-sweep-v1.json, docs/solver-relaxation-sweep.md and scripts README link. Six new cases (two retained actors x relaxation .2/.4/.5); .7 historical baseline references informational, not automatically validated. Per-case 600 s/200000 callbacks, total 4200 s and monitored 2 GiB; no launch performed. Tests exercise mock solver with actual frozen inference for both actors, plot-history compatibility, serial supervisor accounting, no overwrite/rerun, interrupted partials and bounded sleeping-process timeout. 33 passed in 2.44 s. CLI list-only, py_compile and git diff --check pass; runs/relaxation-sweep-v1 remains absent.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Delivered configurable preview/explicit-launch wrapper and six-case relaxation configuration with pinned inputs, exclusive outputs, process-group time limits, partial evidence and documented launch/plot commands. Verified with 33 bounded tests and real read-only preview; no experimental solve launched. Historical solver controls and task artifacts unchanged.
<!-- SECTION:FINAL_SUMMARY:END -->
