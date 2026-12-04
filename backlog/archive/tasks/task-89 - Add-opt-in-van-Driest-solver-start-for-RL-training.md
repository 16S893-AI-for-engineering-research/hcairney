---
id: TASK-89
title: Add opt-in van Driest solver start for RL training
status: To Do
assignee: []
created_date: '2026-10-21 18:43'
labels: []
dependencies: []
references:
  - docs/task-22-baselines.md
  - python/channel_rans/initialization.py
  - python/channel_rans/scripted.py
  - python/channel_rans/run_scripted.py
  - python/channel_rans/training_config.py
  - python/channel_rans/update_diagnostics.py
ordinal: 87000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
RL training solves currently all start from the saved unforced C=0.4 profile (docs/task-22/initialization.json). Starting from the converged van Driest profile may speed up convergence of the solves. The converged profile, the replay rows (built from the final converged velocity) and the rewards should not depend on the start, so experiment interpretation stays unchanged. The user will judge speed-up with a later training run. The C=0.4 file must stay the baseline for rewards, calibration and diagnostics comparisons; the van Driest file is only an extra solver-start input. Scope: Re550, N64, tanh a=2 only. Source profile: docs/task-22/physical/re550_van_driest_main.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A van Driest initialization file in the same format as docs/task-22/initialization.json is built from the retained re550_van_driest_main run by a script that refuses to overwrite and runs the existing publish checks with closure widened to van Driest
- [ ] #2 The shared validator accepts constant C=0.4 or van Driest closure; the baseline slot requires C=0.4 and the solver-start slot requires van Driest, and swapping them is rejected
- [ ] #3 Training TOML has an optional setting (e.g. [initial_condition] profile = "van_driest"); the default is unchanged C=0.4 behaviour and existing configs give identical results
- [ ] #4 With the option on, training solves and periodic selection solves start from the van Driest profile; baseline for rewards, calibration and update-diagnostic comparisons stays the C=0.4 profile
- [ ] #5 problem.json, initialization records and update-diagnostic reconstruction records state which start profile was used; hashes for C=0.4 runs are unchanged
- [ ] #6 Resume rejects a checkpoint whose start choice differs from the current config
- [ ] #7 Wrong physics, wrong mesh or edited van Driest file is rejected by the loader
- [ ] #8 Tests cover the validator roles, TOML option, default behaviour, resume mismatch, and a short run starting from van Driest
<!-- AC:END -->
