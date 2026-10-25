---
id: TASK-033
title: Plot pretraining dataset and inferred output distributions
status: In Progress
assignee:
  - '@codex'
created_date: '2026-10-25 23:30'
updated_date: '2026-10-25 23:31'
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
- [ ] #1 Dataset script writes one PNG per stored input feature and one raw C_S squared target PNG using every row in both splits.
- [ ] #2 Actor script locates and checks the original dataset, performs batched CPU inference, and saves the raw predicted output distribution for both splits.
- [ ] #3 Commands, output paths, dependencies and histogram interpretation are documented and checked on the production data.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Read all dataset rows once into compact arrays, checking file hashes and split counts; share histogram drawing between the scripts. 2. Restore the saved CPU float64 actor, locate the recorded dataset (with an override for moved files), check its saved identity and infer in batches. 3. Document normalized histograms and commands, run both scripts on production data, and check row coverage, prediction errors and images.
<!-- SECTION:PLAN:END -->
