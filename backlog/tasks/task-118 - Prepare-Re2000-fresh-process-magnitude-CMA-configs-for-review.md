---
id: TASK-118
title: Prepare Re2000 fresh-process magnitude CMA configs for review
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-16 01:35'
updated_date: '2026-11-16 01:35'
labels: []
dependencies: []
ordinal: 116000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User approved adapting the Re550 sigma-0.3 fresh-process template to Re2000 level0, using the explicit Re2000 artifact actor, existing 5M precursor flow and v3 magnitude scales. Scope is configuration and validation only; no preparation or training submission.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Separate Re2000 configuration uses approved inputs and retains template search, evaluation, resources and diagnostics with Re2000 physical settings.
- [ ] #2 README documents inputs, evaluation settings and later submission; no training is launched.
- [ ] #3 Configuration loading, input existence and actor-scale compatibility checks pass.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the Re550 fresh-process configuration into a separate Re2000 directory and change only case-specific inputs, physical settings and campaign identity. 2. Write review documentation with settings and later submission command. 3. Validate configuration, input paths, scale compatibility and differences without preparing or launching a campaign.
<!-- SECTION:PLAN:END -->
