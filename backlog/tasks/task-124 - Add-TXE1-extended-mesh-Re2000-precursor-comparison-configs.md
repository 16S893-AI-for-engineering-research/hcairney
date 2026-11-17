---
id: TASK-124
title: Add TXE1 extended-mesh Re2000 precursor comparison configs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-17 06:57'
updated_date: '2026-11-17 06:57'
labels: []
dependencies: []
ordinal: 122000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user needs new constant-0.0289, pretrained-actor and ordinary DSM configs for this cluster, preserving the existing extended-mesh physical case and originals. Configuration only; no preparation or solver launch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Three new cluster configs preserve shared mesh, 23-bin mapping, reference and physical settings
- [ ] #2 All three use 500k warmup plus five 500k windows and correct model selection
- [ ] #3 Cluster paths, Slurm GPU handling and configuration checks are documented
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy source configs to new TXE1-named directories without modifying originals.
2. Use existing cluster MPI/solver conventions, local cluster paths and Slurm GPU assignment; extend actor schedule and add DSM without actor fields.
3. Add shared usage notes and focused static checks; do not prepare or launch runs.
<!-- SECTION:PLAN:END -->
