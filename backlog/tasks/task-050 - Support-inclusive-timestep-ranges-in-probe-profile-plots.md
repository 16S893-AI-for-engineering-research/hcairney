---
id: TASK-050
title: Support inclusive timestep ranges in probe profile plots
status: To Do
assignee: []
created_date: '2026-11-05 07:08'
labels: []
dependencies: []
ordinal: 53000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need a representative velocity profile across a chosen sampling window rather than one probe output file.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The --range START END option selects existing probe files inclusively and combines corresponding bins using their sample counts.
- [ ] #2 Latest-file and --step behavior remain unchanged; invalid or empty ranges and conflicting selectors report clear errors.
- [ ] #3 Range plots identify the selected window, protect input files, and have automated regression coverage and usage documentation.
<!-- AC:END -->
