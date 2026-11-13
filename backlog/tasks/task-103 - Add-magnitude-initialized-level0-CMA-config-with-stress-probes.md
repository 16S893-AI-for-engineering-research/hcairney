---
id: TASK-103
title: Add magnitude-initialized level0 CMA config with stress probes
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-13 23:21'
updated_date: '2026-11-13 23:21'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the source case into a magnitude_sigma3em1_warmup250k_stress variant with a unique campaign ID and run directory. 2. Update the artifact, force interval, stress definitions/probe and README only. 3. Compare TOML and solver input against the original, check expressions and run relevant local tests without launching a solver.
<!-- SECTION:PLAN:END -->
