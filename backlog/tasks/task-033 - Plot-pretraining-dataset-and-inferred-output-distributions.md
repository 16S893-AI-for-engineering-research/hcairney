---
id: TASK-033
title: Plot pretraining dataset and inferred output distributions
status: To Do
assignee: []
created_date: '2026-10-25 23:30'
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
