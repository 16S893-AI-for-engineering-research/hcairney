---
id: TASK-124
title: Add TXE1 extended-mesh Re2000 precursor comparison configs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-17 06:57'
updated_date: '2026-11-17 07:20'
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
- [x] #1 Three new cluster configs preserve shared mesh, 23-bin mapping, reference and physical settings
- [x] #2 All three use 500k warmup plus five 500k windows and correct model selection
- [x] #3 Cluster paths, Slurm GPU handling and configuration checks are documented
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy source configs to new TXE1-named directories without modifying originals.
2. Use existing cluster MPI/solver conventions, local cluster paths and Slurm GPU assignment; extend actor schedule and add DSM without actor fields.
3. Add shared usage notes and focused static checks; do not prepare or launch runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added three new TXE1 configuration directories and shared guide. Configuration-only CPU job 6270147 passed all 22 checks (new extended configs plus existing TXE1/Reynolds config regressions); log slurm_logs/task124-6270147.out. Initial check caught an overlong constant run ID, corrected before passing rerun. Original configs and channel_sgs-cma remain unchanged. Shared STEP 2000000 extended-mesh restart is absent; documented as a preparation prerequisite. No managed run preparation, GPU check or solver launch. git diff --check passed.

User supplied the starting flow at initial_condition/level0_extended_Re2000_dsm/result.02000000.sles. Confirmed it exists and updated all three new solver inputs, shared documentation and regression assertion to that path. Supersedes the earlier missing-source prerequisite note. No run preparation or solver launch.

Updated-path regression check: CPU-only job 6270170 passed all 22 tests; slurm_logs/task124-6270170.out.

User preparation exposed native probe-output path limit for the long constant run directory. Shortened only its configured output to runs/precursor_Re2000_l0ext_const0p0289_txe1_3m, preserving config name and original actor/DSM destinations (already present). Updated guide and regression check to exercise the actual native output-path guard for all three destinations. No runs prepared or launched by the agent.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Created constant-0.0289, pretrained-actor and ordinary DSM TXE1 configs sharing the extended-mesh Re2000 case, with 500k warmup plus five 500k windows, cluster paths and Slurm GPU assignment. All three now use the user-supplied initial_condition/level0_extended_Re2000_dsm/result.02000000.sles, confirmed present. Usage notes and regression assertions updated; all 22 checks passed in CPU job 6270170. No managed run preparation or solver launch.
<!-- SECTION:FINAL_SUMMARY:END -->
