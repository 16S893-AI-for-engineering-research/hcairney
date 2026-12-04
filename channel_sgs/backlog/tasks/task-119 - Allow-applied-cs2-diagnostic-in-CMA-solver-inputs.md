---
id: TASK-119
title: Allow applied cs2 diagnostic in CMA solver inputs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-16 02:49'
updated_date: '2026-11-16 02:51'
labels: []
dependencies: []
type: bug
ordinal: 117000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The reported fresh-process Re2000 CMA submission fails during Python input preparation because the blanket LOCAL_ rejection also rejects the supported LOCAL_CS2_APPLIED diagnostic flag.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 CMA input preparation retains a literal LOCAL_CS2_APPLIED flag and its cs2_applied probe.
- [x] #2 Conflicting local run modes and malformed or duplicate diagnostic flags remain rejected.
- [x] #3 Regression tests cover the reported fresh-process input.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reproduce the rejection with parser regression tests, including the reported input.
2. Permit only the literal LOCAL_CS2_APPLIED diagnostic flag while preserving local-mode restrictions.
3. Run related CMA input and probe tests and report cluster verification limits.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Reproduced the reported ConfigError before the fix. Parser and cs2 wiring tests: 97 passed. Broader run: 102 passed, one native syntax-check failure due to missing nlohmann/json.hpp in the current compiler environment. git diff --check passed. No Slurm/GPU run submitted. The submission script sets PYTHONPATH to the working tree src directory, so this Python-only change needs no solver rebuild.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Allowed the single argument-free LOCAL_CS2_APPLIED flag in CMA input preparation, rejecting duplicates and preserving other LOCAL_ restrictions. Regression tests cover flag retention, malformed flags, conflicting modes, and the exact reported Re2000 input. Focused tests: 97 passed; broader native check limited by missing JSON header.
<!-- SECTION:FINAL_SUMMARY:END -->
