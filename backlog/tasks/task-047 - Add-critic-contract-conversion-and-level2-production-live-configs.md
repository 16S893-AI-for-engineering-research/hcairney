---
id: TASK-047
title: Add critic-contract conversion and level2 production live configs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-03 23:58'
updated_date: '2026-11-03 23:58'
labels: []
dependencies: []
ordinal: 50000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The level2 pretrained actor records an eta-only critic contract. The user needs a TOML-driven script to reuse its exact actor weights with any supported critic, plus a 100-episode level2 live configuration sourced from the pending TXE1 precursor. Configuration only; no solver preparation or launch. Use the minimal Slurm wrapper with a three-day submission override.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Conversion accepts a small strict TOML with source/output and supported critic observation, hidden widths and activation; paths resolve relative to TOML
- [ ] #2 Converted artifact loads normally, preserves actor weights and non-critic contract exactly, validates source integrity, refuses overwrite and records source provenance
- [ ] #3 Tests cover supported critic choices, unchanged predictions, invalid settings, corrupt source and overwrite protection
- [ ] #4 Production config pair and conversion config record the agreed schedule, assets, physical settings, tracking, training, checkpoint and export choices; docs explain three-day submission and reporting limits
<!-- AC:END -->
