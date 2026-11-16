---
id: TASK-119
title: Allow applied cs2 diagnostic in CMA solver inputs
status: To Do
assignee: []
created_date: '2026-11-16 02:49'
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
- [ ] #1 CMA input preparation retains a literal LOCAL_CS2_APPLIED flag and its cs2_applied probe.
- [ ] #2 Conflicting local run modes and malformed or duplicate diagnostic flags remain rejected.
- [ ] #3 Regression tests cover the reported fresh-process input.
<!-- AC:END -->
