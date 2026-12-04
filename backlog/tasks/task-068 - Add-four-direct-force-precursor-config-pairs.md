---
id: TASK-068
title: Add four direct-force precursor config pairs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-07 22:45'
updated_date: '2026-11-07 22:47'
labels: []
dependencies: []
ordinal: 71000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User wants four independent precursor configurations based on the TXE1 level2 DSM actor precursor, covering the level1/level2 and width 0.1/0.2 direct-force test cases. Config files only: no preparation or launch is authorized.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Four config pairs cover level1/level2 and direct-force widths 0.1/0.2 with mesh-consistent inputs and unique run directories.
- [x] #2 Retain the baseline fixed actor, diagnostics and measurement step counts; verify configs without preparation or launch.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect baseline and four direct-force cases plus level-specific inputs. 2. Create four config pairs with independent outputs. 3. Run read-only configuration checks and review differences.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created eight config files only. Level1 uses existing level1 DSM STEP2000000 flow, level1 11-bin mapping, artifacts/reference.json, and existing level1 precursor DT 5e-5; level2 retains baseline inputs and DT 2.5e-5. Both retain the baseline level2-trained actor and resource budgets. Read-only checks passed under .venv/bin/python: load_config for all four, forcing lines equal matching test case, mesh-aware mapping/reference validation, restart metadata STEP2000000, unique absent output directories. System python lacks tomllib; reran successfully in project virtual environment. No prepare or execute calls.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added four independent TXE1 direct-force precursor pairs for level1/level2 and widths 0.1/0.2. Verified config loading, exact forcing settings, level-specific mesh/mapping/reference and restart metadata without preparation or launch.
<!-- SECTION:FINAL_SUMMARY:END -->
