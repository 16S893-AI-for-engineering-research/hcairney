---
id: TASK-117
title: Include cs2 and musgs profiles in CMA analysis outputs
status: Done
assignee:
  - '@openai'
created_date: '2026-11-16 01:02'
updated_date: '2026-11-16 01:04'
labels: []
dependencies: []
ordinal: 115000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA analysis currently renders only velocity probe profiles. The user wants available cs2 and musgs profiles organized in sibling segment output directories, using the existing scalar plotting support.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 CMA analysis creates cs2 and musgs sibling directories with raw per-worker and per-step plots only when corresponding data exists.
- [x] #2 Persistent and fresh-process probe layouts preserve distinct outputs; each quantity has comparable axes; absent optional probes remain harmless and malformed probes fail.
- [x] #3 Analysis includes scalar frame directories in movie generation, and regression tests and usage documentation cover the new outputs.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Extend CMA probe discovery to the two optional scalar quantities while retaining worker/evaluation naming. 2. Reuse raw scalar reading and figures, with independent shared axes per quantity and no reference dependency for scalar-only data. 3. Include scalar output folders in analysis movies; test discovery, rendering, missing/malformed inputs and wrapper routing.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verification: .venv/bin/python -m pytest tests/test_plot_cma_training_probe_profiles.py tests/test_plot_probe_profile.py tests/test_cma_analysis.py -q passed 61 tests. bash -n scripts/cma_analysis.sh and git diff --check passed. Tests cover separate scalar outputs, scalar-only fresh-process runs without references, raw values and quantity-specific shared limits, malformed optional data, existing velocity behavior, missing-data handling and movie routing.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
CMA analysis now renders available cs2/musgs worker profiles using the shared probe plotting helpers, saves them in sibling segment directories, and includes them in worker movie generation. README and script usage describe output layout. Verified by 61 passing tests and shell/diff checks.
<!-- SECTION:FINAL_SUMMARY:END -->
