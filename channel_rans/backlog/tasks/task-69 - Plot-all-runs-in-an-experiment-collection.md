---
id: TASK-69
title: Plot all runs in an experiment collection
status: Done
assignee:
  - '@hcairney'
created_date: '2026-10-14 19:13'
updated_date: '2026-10-14 19:14'
labels: []
dependencies: []
references:
  - scripts/plot_training_history.py
  - scripts/plot_best_learned_profile.py
  - scripts/plot_best_learned_coefficients.py
modified_files:
  - scripts/plot_experiment_collection.py
  - scripts/README.md
  - tests/test_plot_experiment_collection.py
ordinal: 69000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The task-40-extended study contains many nested training runs; invoking three per-run plot commands manually is impractical and risks omitting reference curves or mixing output files. Provide a reusable collection-level script without starting the large study automatically.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Given a collection with nested training runs, the script invokes the three existing plot commands for each run and writes four distinct figures under collection/plots/ without filename collisions.
- [x] #2 Best velocity figures include the correct DNS reference and best coefficient figures include the van Driest reference.
- [x] #3 Failed runs are reported without preventing subsequent runs; the command exits unsuccessfully when plots fail, and empty collections are reported.
- [x] #4 Automated tests exercise discovery, command options, paths, and failure handling without running the full collection; usage is documented.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Test nested run discovery, plot command arguments/paths, DNS selection, and per-run failure reporting in small temporary collections. 2. Add a lightweight collection CLI that calls the existing plotters and preserves relative paths under plots/. 3. Document the command and run focused tests without plotting the full collection.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added the collection plot CLI, read-only run discovery and DNS selection, per-plot failure handling, focused unit tests and usage docs. Focused unittest suites passed (4 collection, 3 best-profile, 5 final-profile). Did not run the 1,944-run collection.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added a collection-level plot script with nested per-run outputs, matching DNS and van Driest references, and failure reporting. Verified with 4 new collection tests plus 8 existing plotting tests; did not run the full study.
<!-- SECTION:FINAL_SUMMARY:END -->
