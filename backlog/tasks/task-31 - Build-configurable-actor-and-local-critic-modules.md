---
id: TASK-31
title: Build configurable actor and local critic modules
status: To Do
assignee: []
created_date: '2026-10-05 21:55'
labels:
  - decision-needed
milestone: m-5
dependencies:
  - TASK-27
  - TASK-6
references:
  - implementation_guide.md
ordinal: 31000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.1; 6.3.

Small stateless models must preserve separate inference schemas and physical action gradients.

Open decisions / blockers: D15 widths, depth, smooth activation and initialization remain calibration choices; two 64-unit layers are a proposal, not an agreed default.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Shared batched actor and scalar local critic accept explicit schemas, double dtype and the agreed action map; baseline outputs match scripted evaluation.
- [ ] #2 No recurrence, dropout or batch normalization enters initial inference; critic inputs use physical C and exclude automatic post-solve velocity profiles.
- [ ] #3 Model initialization and architecture serialize with independent RNG and version identifiers.
<!-- AC:END -->
