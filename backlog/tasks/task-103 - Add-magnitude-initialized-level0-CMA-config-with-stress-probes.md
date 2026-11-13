---
id: TASK-103
title: Add magnitude-initialized level0 CMA config with stress probes
status: To Do
assignee: []
created_date: '2026-11-13 23:21'
labels: []
dependencies: []
ordinal: 99000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide a separate variant of the sensitivity sigma0 0.3, 250k warmup case for comparing the channel stress contributions. The magnitude-scale artifact will arrive through a later merge and must not be required for local checks. Do not launch solver work.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 New config preserves the source case except for unique campaign identity/output directory, magnitude initialization artifact, expanded stress probe and force interval 500.
- [ ] #2 README explains stress outputs, collection windows and missing artifact requirement; original config is unchanged.
- [ ] #3 Local structural checks validate TOML and probe expressions without requiring external inputs or launching a solver.
<!-- AC:END -->
