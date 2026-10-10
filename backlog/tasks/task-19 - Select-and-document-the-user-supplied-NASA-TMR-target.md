---
id: TASK-19
title: Select and document the user-supplied NASA TMR target
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 17:56'
labels:
  - decision-needed
milestone: m-3
dependencies:
  - TASK-1
references:
  - implementation_guide.md
ordinal: 19000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.3 D2; 5.3.

Physical training is blocked until the target case and its interpretation are known; the repository supplies no validated DNS by assumption.

Open decisions / blockers: D2 exact NASA TMR cases/files/import format, data availability, uncertainty and missing-boundary treatment require user input and validation.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 User-selected original data records source/citation, case identifier, use/license conditions, hashes and friction versus bulk Reynolds convention.
- [ ] #2 Units, wall/centreline coverage, point versus average representation and uncertainty are documented with consistent h, nu, G and Re_tau.
- [ ] #3 Missing information remains an explicit blocker; no fitted friction scaling or silent synthetic substitute is accepted.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Record the approved Re550 target, authoritative centreline Reynolds number, scales, boundary policy and uncertainty limitations.
2. Check raw data and save reproducible hash/coordinate/mesh evidence without implementing task 20.
3. Update D2 and the guide, verify documentation and acceptance criteria, then close task 19.
<!-- SECTION:PLAN:END -->
