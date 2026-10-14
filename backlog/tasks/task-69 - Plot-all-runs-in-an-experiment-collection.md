---
id: TASK-69
title: Plot all runs in an experiment collection
status: To Do
assignee: []
created_date: '2026-10-14 19:13'
labels: []
dependencies: []
references:
  - scripts/plot_training_history.py
  - scripts/plot_best_learned_profile.py
  - scripts/plot_best_learned_coefficients.py
ordinal: 69000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The task-40-extended study contains many nested training runs; invoking three per-run plot commands manually is impractical and risks omitting reference curves or mixing output files. Provide a reusable collection-level script without starting the large study automatically.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Given a collection with nested training runs, the script invokes the three existing plot commands for each run and writes four distinct figures under collection/plots/ without filename collisions.
- [ ] #2 Best velocity figures include the correct DNS reference and best coefficient figures include the van Driest reference.
- [ ] #3 Failed runs are reported without preventing subsequent runs; the command exits unsuccessfully when plots fail, and empty collections are reported.
- [ ] #4 Automated tests exercise discovery, command options, paths, and failure handling without running the full collection; usage is documented.
<!-- AC:END -->
