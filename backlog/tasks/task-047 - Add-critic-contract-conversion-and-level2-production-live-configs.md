---
id: TASK-047
title: Add critic-contract conversion and level2 production live configs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-03 23:58'
updated_date: '2026-11-04 00:04'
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

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add CPU tests for strict TOML conversion, all supported critic schemas/activations, exact actor preservation, integrity and overwrite errors.
2. Implement a reusable conversion function and thin script using the existing artifact validator/writer; retain fitting history and attach conversion provenance under dataset_identity. Rebuild derived filtered-gradient requirements for pi10 critics.
3. Add level2 production live/solver inputs and conversion TOML; document minimal-wrapper three-day submission and reporting contents/limits.
4. Run focused regression tests and perform CPU-only artifact conversion/validation; do not prepare or launch the pending-restart run.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented strict TOML converter and thin script using existing artifact loading/writing. Conversion provenance is nested in dataset_identity; original fitting history and metrics remain unchanged. All five critic observation schemas and both activations tested. Created separate level2 pi5_eta actor; exact weights and predictions agree on 101 deterministic input rows. Added production config pair as BLOCKED DRAFT: discovered current update cap20 and 65536-byte control ceiling cannot support requested110 steps. No limits changed without approval. Added explicit retry_records101 with corresponding transport budgets. No live preparation/launch performed. Baseline fitting test initially hit its 30s wall budget with unconstrained BLAS threads; rerun with OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 passed. Focused regression: 214 passed.
<!-- SECTION:NOTES:END -->
