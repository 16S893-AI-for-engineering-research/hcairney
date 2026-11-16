---
id: TASK-116
title: Plot optional cs2 and musgs probe profiles
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-16 00:48'
updated_date: '2026-11-16 00:49'
labels: []
dependencies: []
ordinal: 114000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The probe plotting script currently shows velocity only, leaving available SGS coefficient and viscosity profiles unplotted. The user requested automatic separate plots restricted to cs2 and musgs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Available cs2 and musgs profiles are plotted separately with raw values and lower/upper channel curves.
- [ ] #2 Latest and exact selections use the velocity timestep; ranges pool available scalar files with count weights; missing optional files do not break velocity plotting.
- [ ] #3 Existing velocity behavior is preserved, output naming is documented, and tests cover optional plots and input protection.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse probe selection and count-weighted reading for the two supported scalar headers. 2. Add raw lower/upper scalar plots at the velocity step or requested range, with separate names and input protection. 3. Add regression coverage and run probe plotting tests.
<!-- SECTION:PLAN:END -->
