---
id: TASK-11
title: Complete standalone runner and versioned numerical artifacts
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-1
dependencies:
  - TASK-10
references:
  - implementation_guide.md
ordinal: 11000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.1–5.2; 8.

Verification needs reproducible fields and failure evidence rather than stdout-only results.

Open decisions / blockers: Output schema versions and scheduling semantics require explicit documentation; filenames follow the agreed CLI rather than accidental CMake defaults.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Runner supports fixed-time and steady modes and exits nonzero on invalid input or a failed requested solve.
- [ ] #2 History, cell profiles, face diagnostics, final profile and metadata identify units, locations, build revision/dirty status, configuration and budgets.
- [ ] #3 Output scheduling does not change the accepted solution within documented tolerance; failure artifacts are clearly invalid for equilibrium use.
<!-- AC:END -->
