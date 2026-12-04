---
id: TASK-034
title: Add optional exact-zero target exclusion and train an alternative actor
status: To Do
assignee: []
created_date: '2026-10-26 00:09'
labels: []
dependencies: []
references:
  - artifacts/production-four-one/manifest.json
  - artifacts/production-actor.json
  - artifacts/production-fit-result.json
documentation:
  - docs/dsm-training-data.md
  - docs/actor-pretraining.md
type: enhancement
ordinal: 35000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Initial pretraining results in artifacts/production-actor.json show narrowly concentrated predictions and closely tracking training/validation losses. The existing production-four-one dataset contains exactly zero cs2_raw targets in 27,643 of 532,479 training rows (5.19%) and 7,032 of 133,120 validation rows (5.28%). This motivates an optional positive-target-only pretraining experiment; it does not establish that zeros cause the observed fit behaviour.

Agreed scope: add an extraction option and execute one fresh, controlled CPU training run using the existing four-training/one-validation snapshot collection. Select the alternative actor using filtered positive-only validation raw MSE. Preserve the original full dataset and actor for later analysis. A separate comparison report, cross-evaluation of the two actors, adoption decision, multiple-seed study, solver runs and physical validation are explicitly outside this task. Completion means a tested option and a verified alternative actor, not an improvement claim. Execution must use explicit resource limits; historical budgets do not automatically authorize larger runs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Extraction has an explicit optional exact-zero target exclusion setting, disabled by default; omitted/disabled settings preserve existing extraction behaviour and existing datasets remain readable and valid.
- [ ] #2 When enabled, the setting excludes labels for which target.cs2_raw == 0.0, including both signed zeros, from both training and validation. Every otherwise eligible strictly positive target is retained regardless of magnitude; no approximate-zero threshold, viscosity test, label clipping or change to existing safety exclusions is introduced.
- [ ] #3 The filtering policy and exclusion counts are recorded per snapshot and split in dataset provenance, validated consistently with row counts and membership, and carried into actor provenance. Fixed-count sampling retains its existing insufficient-eligible-cells failure behaviour; an empty training or validation split fails clearly.
- [ ] #4 Automated tests cover default compatibility, enabled filtering in both splits, signed zeros, tiny positive targets, count/provenance validation and empty-split rejection. User-facing documentation explains the option and positive-only model-selection validation.
- [ ] #5 A new alternative dataset is extracted and validated from the same source snapshots and unchanged four-training/one-validation membership as artifacts/production-four-one, retaining all eligible cells after the additional zero-target exclusion. Original datasets, actors and source files are not overwritten or modified.
- [ ] #6 One fresh CPU actor fit uses the baseline features, architecture, raw-output MSE loss, optimizer settings, initialization/shuffle seeds, batch size, evaluation cadence, stopping rules and 50,000-update ceiling. Initialization is not a continuation of the existing actor; output bias follows the existing retained-training-target-mean rule. Model selection uses strictly positive validation targets only.
- [ ] #7 The alternative actor is saved at a fresh path and passes independent artifact verification against its filtered dataset and configuration. Saved progress records actual row counts, updates per epoch, completed epochs, selected update and stopping reason, making the increased passes through the smaller dataset visible.
- [ ] #8 Retained evidence includes extraction and fit configurations, explicit resource limits, logs, validation/verification outputs, dataset and actor identities and standard training metrics. No separate comparison report or cross-evaluation is required; original full validation data remains available for later comparison.
<!-- AC:END -->
