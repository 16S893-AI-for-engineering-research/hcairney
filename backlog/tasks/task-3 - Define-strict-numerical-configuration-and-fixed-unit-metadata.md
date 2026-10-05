---
id: TASK-3
title: Define strict numerical configuration and fixed-unit metadata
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
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.1; 5.1–5.2.

Every solver, reference and later target importer needs consistent dimensional inputs and explicit settings.

Open decisions / blockers: D1 actual numerical cases, D19 JSON dependency and exact schema details need recording; future fields are not silently accepted.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Versioned configuration round-trips physics, grid, closure, initial state, numerics, termination and output groups; unknown keys, invalid enums and nonfinite values fail.
- [ ] #2 Derived u_tau, Re_tau and wall units agree with h, nu, G; inconsistent independent Reynolds specifications are rejected.
- [ ] #3 Runner help and dry-run resolve overrides without advancing or creating output; metadata records schema and conventions.
<!-- AC:END -->
