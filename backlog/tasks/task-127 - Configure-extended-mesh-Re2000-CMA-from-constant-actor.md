---
id: TASK-127
title: Configure extended-mesh Re2000 CMA from constant actor
status: Done
assignee:
  - '@pi'
created_date: '2026-11-17 17:08'
updated_date: '2026-11-17 17:11'
labels: []
dependencies: []
ordinal: 125000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User approved a new configuration based on the 23-bin fresh-process Re2000 campaign, starting from constant C_S^2=0.0289 and the extended DSM restart. Use the reviewed manual scales with sigma0 0.1; configuration only, no campaign launch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 New config selects constant actor, extended mesh and requested DSM restart, manual scales and sigma0 0.1
- [x] #2 Each candidate uses 100k warmup and 150k collection with matching probe timing; other template settings retained
- [x] #3 README records settings and local validation succeeds without campaign preparation or submission
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the reviewed campaign into a separate configuration and update agreed inputs and timings. 2. Document settings and run read-only input validation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Read-only prepare_cma_config passed with 129 parameters and manual scale artifact, validating actor identity, extended mesh/mapping/reference, DSM restart and solver input. mesh-bins-validate and reference-validate passed; no running-solver or physical validation claimed. Scripted comparison verified retained template settings and all four probes: 300 collection samples from 100500 to 250000. git diff --check passed. No campaign directory created or job submitted. Existing user edit to scale-analysis manual.toml left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Created separate extended-level0 Re2000 CMA configuration with constant-0.0289 starting network, saved manual scales, sigma0 0.1, 100k warmup and 150k collection. README includes inputs, limitations and future submission command. Verified through read-only campaign input validation, mesh/reference validators and template/timing assertions; no campaign prepared or launched.
<!-- SECTION:FINAL_SUMMARY:END -->
