---
id: TASK-4
title: Validate optional Python packaging and CPU dtype contract
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-2
references:
  - implementation_guide.md
ordinal: 4000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.1–3.2; 8.

A standalone CMake success does not establish that the installed extension was rebuilt correctly.

Open decisions / blockers: D19 packaging backend (scikit-build-core is a proposal), exact versions and dependency pinning await the spike.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A clean development install builds and imports the optional extension and runs pytest without affecting the no-Python build.
- [ ] #2 Tested Python, NumPy, PyTorch, pybind11 and backend versions, CPU double dtypes and extension build flags are recorded.
- [ ] #3 Debug/Release extension rebuild instructions identify the loaded artifact.
<!-- AC:END -->
