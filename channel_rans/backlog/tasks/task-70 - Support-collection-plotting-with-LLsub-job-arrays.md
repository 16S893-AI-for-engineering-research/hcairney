---
id: TASK-70
title: Support collection plotting with LLsub job arrays
status: Done
assignee:
  - '@hcairney'
created_date: '2026-10-14 23:57'
updated_date: '2026-10-14 23:59'
labels: []
dependencies: []
references:
  - 'https://mit-supercloud.github.io/supercloud-docs/job-array-triples/'
modified_files:
  - scripts/plot_experiment_collection.py
  - scripts/submit_plot_experiment_collection.sh
  - scripts/README.md
  - tests/test_plot_experiment_collection.py
ordinal: 70000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Collection plotting currently processes every run serially. The user wants Supercloud triples workers to share the collection and a matching submit script, without submitting or launching jobs during implementation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Sorted runs are divided by zero-based rank and worker count without overlap; serial usage still works, invalid ranks fail, and idle workers succeed.
- [x] #2 An executable LLsub triples submit script passes worker rank/count and collection, uses the project Python environment, and supports headless plotting.
- [x] #3 Tests and documentation cover array assignment, submit-script wiring and failure handling without launching plotting or scheduler jobs.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add and test optional zero-based rank/size arguments, assigning sorted runs by stride while preserving serial behavior and failures. 2. Add an executable triples worker script using channel-rans-dev, one library thread, headless plotting and a private temporary Matplotlib cache. 3. Document usage and run isolated tests and syntax checks; do not submit jobs or plot a real collection.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verified 9 collection tests, 3 best-profile tests and 5 final-profile tests. Collection tests use fake subprocesses and a fake Python executable: no collection plotting or scheduler jobs launched. bash -n and git diff --check passed. Submit script preserves worker exit status and cleans its private Matplotlib cache. Documented fixed run membership during an array and avoiding concurrent arrays for the same collection.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added optional rank/size collection plotting and an executable Supercloud triples submit script using channel-rans-dev and headless plotting. Documented usage; verified with 17 focused tests, shell syntax and diff checks. No jobs submitted or real collection plotted.
<!-- SECTION:FINAL_SUMMARY:END -->
