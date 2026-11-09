---
id: TASK-070
title: Add bin-count and pretrained-actor precursor configuration sweep
status: To Do
assignee: []
created_date: '2026-11-09 02:31'
labels: []
dependencies: []
ordinal: 73000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Compare 13/15/17/19 scoring bins and level1/level2 DSM-pretrained actors while preserving the original level1 direct-width0.1 three-million-step precursor. User requests configuration files only and will construct/validate mappings and prepare/run precursors separately. This is not CMA work.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Four mapping construction and four validation configs reference the level1 mesh with power-law exponent 1.25 and nonempty construction rule.
- [ ] #2 Eight precursor config pairs distinguish actor training level and bin count; all other parsed settings and solver inputs match the original case.
- [ ] #3 Configuration-only checks pass; no mapping artifacts, prepared runs, solver runs, or existing run files are changed.
<!-- AC:END -->
