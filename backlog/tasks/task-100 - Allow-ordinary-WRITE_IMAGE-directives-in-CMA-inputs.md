---
id: TASK-100
title: Allow ordinary WRITE_IMAGE directives in CMA inputs
status: To Do
assignee: []
created_date: '2026-11-13 08:52'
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
