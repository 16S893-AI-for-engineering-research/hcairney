---
id: TASK-48
title: Freeze the full unforced state-only comparison matrix
status: To Do
assignee: []
created_date: '2026-10-05 21:56'
labels:
  - decision-needed
milestone: m-7
dependencies:
  - TASK-46
  - TASK-47
references:
  - implementation_guide.md
ordinal: 48000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 7 Phase 9.

Critic context, reward scope and spatial weighting are independent scientific axes.

Open decisions / blockers: D11 matrix is agreed, not optional; D15 seed count, calibrated state-feature noise/rates, budgets and frequency remain to resolve using unforced pilot evidence.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Per seed, three critics each cross two local-reward replay choices and four global-weight/replay choices, yielding exactly 18 unique configurations.
- [ ] #2 Local reward has no global-weight setting; global equal-cell/volume weights and replay equal-cell/volume probabilities are independent and automated matrix tests verify coverage.
- [ ] #3 Common learner/exploration settings, solve budgets, seeds, checkpoint frequency, baseline initialization and E_volume selection are frozen; new feature/replay schemas cannot silently resume coordinate runs.
<!-- AC:END -->
