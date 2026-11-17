---
id: TASK-122
title: Configure extended-level0 Re2000 fixed-actor precursor
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-17 03:36'
updated_date: '2026-11-17 03:36'
labels: []
dependencies: []
ordinal: 120000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User wants the existing 23-bin width-0.1 3M actor precursor on mesh/level0_extended, starting from the expected final restart of the currently running dsm_level0_extended_Re2000 case. Scope is configuration and setup instructions only; no artifact generation, preparation or solver launch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 New precursor preserves the baseline actor, physics and measurement schedule while selecting the extended mesh and expected DSM final restart.
- [ ] #2 Mapping reuse and validation plus Re2000 reference preparation and validation configurations use consistent new artifact paths.
- [ ] #3 Setup instructions describe command order, missing restart prerequisite, unchanged resource limits and configuration-only validation evidence.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Confirm the DSM endpoint and baseline paths. 2. Add a copied extended-mesh precursor and mapping/reference workflow configs with setup README. 3. Check configuration schemas and cross-file consistency without generating artifacts or preparing/launching a run.
<!-- SECTION:PLAN:END -->
