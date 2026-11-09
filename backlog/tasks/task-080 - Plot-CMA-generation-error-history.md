---
id: TASK-080
title: Plot CMA generation error history
status: To Do
assignee: []
created_date: '2026-11-09 20:32'
labels: []
dependencies: []
ordinal: 78000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a quick view of CMA search progress directly from a run directory, without manually inspecting segment journals.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Script plots completed-generation minimum, mean and maximum errors with a shaded range and cumulative best line.
- [ ] #2 Default output is cma_history.png in the run directory; output override and optional display are supported.
- [ ] #3 Tests cover multiple segments, partial journals, invalid data and saved output.
<!-- AC:END -->
