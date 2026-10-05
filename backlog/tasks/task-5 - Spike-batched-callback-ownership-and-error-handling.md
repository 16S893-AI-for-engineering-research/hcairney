---
id: TASK-5
title: Spike batched callback ownership and error handling
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-4
references:
  - implementation_guide.md
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.3; 7 early gate.

The future flow-dependent closure needs a safe batched Python boundary before substantial integration.

Open decisions / blockers: D19 array ownership/copy ABI and intended benchmark cell counts must be resolved; production callback timing remains D18, not settled by this spike.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A toy callback receives one cell batch, returns a finite length-N physical field and has specified shape, dtype, order, lifetime and copy rules.
- [ ] #2 GIL handling and callback exception tests show errors propagate without success-marking or partially accepting state.
- [ ] #3 Independent eval-mode inference snapshots pass zero-noise and live-mutation isolation tests; measured callback overhead is labeled toy-only.
<!-- AC:END -->
