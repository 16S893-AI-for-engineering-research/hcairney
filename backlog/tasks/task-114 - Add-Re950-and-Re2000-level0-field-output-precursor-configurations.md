---
id: TASK-114
title: Add Re950 and Re2000 level0 field-output precursor configurations
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-15 21:50'
updated_date: '2026-11-15 21:52'
labels: []
dependencies: []
ordinal: 112000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare separate input-collection configurations for offline CMA scale analysis using the existing Reynolds-specific precursors. Existing managed runs must remain untouched; preparation, solver launch, and offline analysis are outside this request.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Two new level0 precursor configurations preserve their existing Reynolds-specific actor, flow, forcing, diagnostics, and 3M-step schedule, with distinct valid run identities.
- [x] #2 Both solver inputs export pi5 reconstruction fields including independent viscosity-check data every 250000 steps.
- [x] #3 Focused checks cover the new configurations and documentation describes snapshot selection and separate preparation/launch.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Compare existing Re950/Re2000 level0 precursors and Re550 field-output setup.
2. Add regression checks for separate 3M input-collection variants and managed output paths.
3. Copy the two existing level0 configurations, preserving settings and adding 250k field exports; document snapshot selection and limits.
4. Run focused CPU checks without preparing or launching solver runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added separate level0 3M _inputs variants; only run identities and field-output directives differ from the existing Reynolds-specific configurations (apart from comments). Retained original limits; output size and runtime remain unmeasured. Initial regression run failed for the missing new files with 12 existing checks passing; final focused CPU run passed all 18 tests in tests/test_precursor_reynolds_configs.py and tests/test_precursor_txe1_config.py. git diff --check passed. Documentation explains twelve expected exports, warmup inclusion, optional final-four selection, and separate preparation/launch. No managed runs prepared or launched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added Re950/Re2000 level0 field-output precursor configurations and usage notes for offline scale-analysis acquisition. Verified preserved settings, valid distinct run identities, reconstruction field selection and diagnostic output path limits with 18 passing CPU tests; no solver execution.
<!-- SECTION:FINAL_SUMMARY:END -->
