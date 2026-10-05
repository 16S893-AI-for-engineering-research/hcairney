---
id: TASK-2
title: Create standalone C++ build and test scaffold
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-1
references:
  - implementation_guide.md
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.1–3.2; 4.4; 8.

The numerical core must remain usable without the learning stack.

Open decisions / blockers: D19 exact CMake/compiler versions and supported environment require a tested version record.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 C++17 core, namespaced alias, standalone tool targets and CTest build without Python, PyTorch or MPI.
- [ ] #2 Python bindings are optional and Debug/Release compile commands are inspectable; validation paths do not enable or inherit fast-math.
- [ ] #3 A clean-build test and README distinguish available commands from proposed commands.
<!-- AC:END -->
