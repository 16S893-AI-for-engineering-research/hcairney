---
id: TASK-122
title: Configure extended-level0 Re2000 fixed-actor precursor
status: Done
assignee:
  - '@assistant'
created_date: '2026-11-17 03:36'
updated_date: '2026-11-17 03:38'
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
- [x] #1 New precursor preserves the baseline actor, physics and measurement schedule while selecting the extended mesh and expected DSM final restart.
- [x] #2 Mapping reuse and validation plus Re2000 reference preparation and validation configurations use consistent new artifact paths.
- [x] #3 Setup instructions describe command order, missing restart prerequisite, unchanged resource limits and configuration-only validation evidence.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Confirm the DSM endpoint and baseline paths. 2. Add a copied extended-mesh precursor and mapping/reference workflow configs with setup README. 3. Check configuration schemas and cross-file consistency without generating artifacts or preparing/launching a run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added seven configuration/documentation files only. Precursor load_config passed; all four workflow configs passed settings inspection. Scripted comparisons verified unchanged baseline actor, solver settings, measurement/memory/limits and all non-RESTART human directives. Verified matching extended mesh/artifact paths, existing source inputs, 64-character run ID, DSM configured endpoint and 3M added steps. README paths/order/link/prerequisite/limits/scope checks passed. Artifacts and prepared run remain absent; no GPU query, preparation or launch. Backlog remote-ref refresh failed due SSH credentials; local task operations succeeded.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Created extended-level0 Re2000 23-bin fixed-actor precursor, mapping reuse/validation and reference prepare/validation configs, with ordered setup README. Expected source is dsm_level0_extended_Re2000/result.02000000.sles. Configuration loader, four settings inspections, baseline/cross-file checks and README checks passed. Full artifact/preparation/solver checks deferred until requested and source restart completion.
<!-- SECTION:FINAL_SUMMARY:END -->
