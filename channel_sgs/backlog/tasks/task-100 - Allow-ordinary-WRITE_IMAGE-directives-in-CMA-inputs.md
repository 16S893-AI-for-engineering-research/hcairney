---
id: TASK-100
title: Allow ordinary WRITE_IMAGE directives in CMA inputs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-13 08:52'
updated_date: '2026-11-13 08:56'
labels: []
dependencies: []
ordinal: 96000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need per-evaluation flow images during CMA training. CharLES already writes images, but CMA currently rejects the directive. Keep support narrow so image options cannot introduce unchecked file paths or modify the retained solver input.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ordinary WRITE_IMAGE directives retain their text and register relative output folders
- [x] #2 WRITE_IMAGE rejects SNAPSHOT and ADD_TO_INPUT_FILE, including mixed-case options
- [x] #3 Existing output NAME protections apply to images, with regression tests and documented limits
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add input-preparation tests for ordinary images and confirm the missing allowance fails.
2. Allow WRITE_IMAGE with existing NAME safeguards; explicitly reject SNAPSHOT and ADD_TO_INPUT_FILE and test those restrictions.
3. Document limits and run the relevant CMA regression tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Confirmed red/green behavior for image acceptance and the two blocked options. Existing NAME safeguards cover images. Verification: .venv/bin/python -m pytest tests/test_cma_solver_input.py tests/test_cma_run.py -q: 96 passed. git diff --check passed. An initial combined test run hit the tool timeout; rerun completed successfully. No real CharLES/GPU execution was performed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Allowed ordinary WRITE_IMAGE directives with existing relative NAME protections, blocked SNAPSHOT and ADD_TO_INPUT_FILE case-insensitively, and documented worker-local output and limits. Added 21 parameterized test cases; input and campaign regression suites pass (96 tests).
<!-- SECTION:FINAL_SUMMARY:END -->
