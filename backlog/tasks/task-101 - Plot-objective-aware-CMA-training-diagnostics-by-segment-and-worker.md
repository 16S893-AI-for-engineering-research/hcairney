---
id: TASK-101
title: Plot objective-aware CMA training diagnostics by segment and worker
status: Done
assignee:
  - '@pi'
created_date: '2026-11-13 17:53'
updated_date: '2026-11-13 18:02'
labels: []
dependencies: []
ordinal: 97000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA training CSVs need run-wide plots matching the saved training objective, including equal-bin weighting. Existing single-CSV cumulative plots do not accept CMA evaluation identities.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Both requested scripts discover segments and workers and save distinct cumulative and instantaneous plots under segment/diagnostics/worker.
- [x] #2 Saved objective selects equal-bin or volume errors without guessing; unsupported or missing objective and malformed data give clear errors.
- [x] #3 Tests cover objective calculations, evaluation grouping, output discovery and command-line plotting; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse existing CSV readers and figures, adding explicit CMA evaluation grouping to the cumulative reader.
2. Add shared run discovery and saved-objective detection plus two command-line entry points; preserve nested input paths to prevent collisions.
3. Test weighting, grouping, discovery, failure messages, and both CLI outputs; document usage and smoke-test the supplied run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified 113 tests across the new CMA diagnostics tests and existing cumulative, instantaneous, CMA probe-profile and histogram plot tests. Ran both new commands on runs/cma-Re550-L0-11bins-sensitivity-sigma0-0p3: all eight workers produced both plots (16 total), each detecting global_equal_bin. Visually inspected w0 cumulative and instantaneous plots; placed evaluation legend outside the cumulative axes and scaled height for long runs. Existing untracked configuration directory was left unchanged.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added both requested CMA training plotting scripts with shared segment/worker discovery and saved-objective selection. Extended the cumulative reader with opt-in CMA evaluation identities while retaining existing defaults. Documented commands and weighting semantics. Verified with 113 passing tests, git diff --check, and 16 generated plots on the supplied run.
<!-- SECTION:FINAL_SUMMARY:END -->
