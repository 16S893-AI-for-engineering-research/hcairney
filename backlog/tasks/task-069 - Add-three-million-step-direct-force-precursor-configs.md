---
id: TASK-069
title: Add three-million-step direct-force precursor configs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-08 07:28'
labels: []
dependencies: []
ordinal: 72000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User wants four new longer precursors retaining the original direct-force cases and initial flows, and an assessment of resource limits. Configuration only; no preparation or submission.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Four independent new config pairs retain original inputs and use 500000 settling plus five 500000-step windows.
- [ ] #2 Read-only validation checks the configs and resource-limit recommendations against available evidence; original configs and runs remain unchanged.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect existing run timing, storage and resource checks. 2. Add four independently named 3M config pairs, preserving initial flows and documenting limit choices. 3. Validate without preparing or launching runs.
<!-- SECTION:PLAN:END -->
