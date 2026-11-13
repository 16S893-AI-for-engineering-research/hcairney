---
id: TASK-100
title: Allow ordinary WRITE_IMAGE directives in CMA inputs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-13 08:52'
updated_date: '2026-11-13 08:52'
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
- [ ] #1 Ordinary WRITE_IMAGE directives retain their text and register relative output folders
- [ ] #2 WRITE_IMAGE rejects SNAPSHOT and ADD_TO_INPUT_FILE, including mixed-case options
- [ ] #3 Existing output NAME protections apply to images, with regression tests and documented limits
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add input-preparation tests for ordinary images and confirm the missing allowance fails.
2. Allow WRITE_IMAGE with existing NAME safeguards; explicitly reject SNAPSHOT and ADD_TO_INPUT_FILE and test those restrictions.
3. Document limits and run the relevant CMA regression tests.
<!-- SECTION:PLAN:END -->
