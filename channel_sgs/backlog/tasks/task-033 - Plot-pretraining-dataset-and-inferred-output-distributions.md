---
id: TASK-033
title: Plot pretraining dataset and inferred output distributions
status: Done
assignee:
  - '@codex'
created_date: '2026-10-25 23:30'
updated_date: '2026-10-25 23:33'
labels: []
dependencies: []
ordinal: 34000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Review the full training and validation input/target distributions and the saved actor predictions on its original dataset, using standalone plotting scripts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Dataset script writes one PNG per stored input feature and one raw C_S squared target PNG using every row in both splits.
- [x] #2 Actor script locates and checks the original dataset, performs batched CPU inference, and saves the raw predicted output distribution for both splits.
- [x] #3 Commands, output paths, dependencies and histogram interpretation are documented and checked on the production data.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read all dataset rows once into compact arrays, checking file hashes and split counts; share histogram drawing between the scripts. 2. Restore the saved CPU float64 actor, locate the recorded dataset (with an override for moved files), check its saved identity and infer in batches. 3. Document normalized histograms and commands, run both scripts on production data, and check row coverage, prediction errors and images.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Ran both CLIs on production-four-one and production-actor.json: six dataset PNGs plus one raw prediction PNG generated. Confirmed all 532479 training and 133120 validation rows contribute, histogram counts cover every row, and each split density integrates to one. Inference raw MSE matches saved selected metrics (train 6.55513747046e-05, validation 6.50438565033e-05); checked partial batches and rejection of modified data/wrong manifest identity. Visually inspected input, target and prediction PNGs. CLI help and git diff --check pass.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added the two requested distribution scripts with full-row, shared-bin histograms for both splits. Dataset script writes five input PNGs and one target PNG. Actor script verifies saved dataset identity and performs batched CPU float64 inference before plotting raw predictions. Documented commands/options and verified output, row coverage, normalization and prediction metrics on the production artifacts.
<!-- SECTION:FINAL_SUMMARY:END -->
