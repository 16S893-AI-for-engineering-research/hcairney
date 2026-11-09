---
id: TASK-073
title: Allow equal-bin absolute profile error for CMA training
status: To Do
assignee: []
created_date: '2026-11-09 06:31'
labels: []
dependencies: []
references:
  - src/channel_sgs/cma_config.py
  - src/channel_sgs/cma_exchange.py
  - src/channel_sgs/returns.py
  - native/include/channel_sgs/cma_collection.hpp
documentation:
  - docs/implement_cma_training.md
ordinal: 74000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA currently fixes its fitness to global-volume absolute profile error. The user wants the option to give each scored mesh bin equal importance instead. Existing return arithmetic supports both aggregations, but CMA configuration and scoring currently force volume weighting. Scope is CMA only; preserve existing RL behavior and require separate approval for real solver runs. Investigated on cma-development; implementation awaits user review of the proposed approach.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 CMA accepts global_volume and global_equal_bin absolute objectives; omitted selection preserves current volume-weighted behavior and unsupported choices are rejected.
- [ ] #2 Equal-bin fitness is the positive arithmetic mean of normalized absolute bin errors, preserving existing temporal averaging, within-bin volume averaging, normalization floor, and scored-bin population.
- [ ] #3 The selected objective is retained with campaign scientific settings and changing it on resume is rejected.
- [ ] #4 Tests distinguish equal-bin and volume-weighted fitness using unequal bin volumes and cover default behavior, invalid selections, and resume compatibility without changing RL reporting behavior.
- [ ] #5 CMA design, configuration, and exchange documentation explain objective selection and distinguish collected summary settings from the selected optimization objective if they differ.
<!-- AC:END -->
