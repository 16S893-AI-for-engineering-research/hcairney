---
id: TASK-115
title: Add Re950 and Re2000 offline scale-analysis configurations
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-16 00:21'
updated_date: '2026-11-16 00:21'
labels: []
dependencies: []
ordinal: 113000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare the next offline stage while the input-collection precursors run. Match the Re550 v3 magnitude/sensitivity comparison using expected four-snapshot outputs and exact prepared deployment hashes. Do not run reconstruction or analysis yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Each Reynolds case has reconstruction config selecting the four expected level0 snapshots and its exact prepared deployment/contract/hash with 47104 cells per time and seed 17.
- [ ] #2 Magnitude and sensitivity configs use the matching pretrained actor and reconstructed inputs with numerical settings identical to Re550 v3 and distinct output paths.
- [ ] #3 Focused checks verify configs and usage documentation explains prerequisites and execution order without running analysis.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read Re550 reconstruction and v3 settings; obtain hashes from the two prepared deployment files.
2. Add test-first config checks, then six TOMLs under Reynolds-specific scale_analysis_v3 directories.
3. Document expected snapshots, exact deployment binding, command order, and no-overwrite behavior.
4. Run lightweight config tests and independently verify actual deployment hashes; no reconstruction or analysis execution.
<!-- SECTION:PLAN:END -->
