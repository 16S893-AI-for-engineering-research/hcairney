---
id: TASK-073
title: Allow equal-bin absolute profile error for CMA training
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-09 06:31'
updated_date: '2026-11-09 07:14'
labels: []
dependencies: []
references:
  - src/channel_sgs/cma_config.py
  - src/channel_sgs/cma_exchange.py
  - src/channel_sgs/returns.py
  - native/include/channel_sgs/cma_collection.hpp
  - src/channel_sgs/device_returns.py
  - src/channel_sgs/cma_storage.py
  - src/channel_sgs/training_reporting.py
documentation:
  - docs/implement_cma_training.md
ordinal: 74000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA currently fixes its fitness to global-volume absolute profile error. The user wants the option to give each scored mesh bin equal importance instead. Existing returns.assign_returns arithmetic supports both aggregations; CMA configuration, native summary settings, admission checks, and scoring currently enforce volume weighting. Agreed design: expose evaluation.objective with global_volume as the backward-compatible default and global_equal_bin as the alternative; keep absolute error fixed. The selected objective must be consistent throughout prepared collection settings, native CMA validation, emitted summary labels, controller validation, and fitness calculation. Do not retain a global_volume summary label when optimizing equal-bin error. Reuse shared collection arithmetic without changing temporal averaging, within-bin volume averaging, reference normalization, or bin population. Preserve existing RL and precursor behavior and their accepted settings. Changing objective requires a new campaign rather than resuming existing optimizer state. Work belongs in the cma-development worktree; any builds must follow docs/build-charles.md with development-only checkout/build paths. Real solver runs require separate explicit approval. User approved this design; this task records future implementation, not authorization to run the solver.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 CMA evaluation.objective accepts global_volume and global_equal_bin; omission preserves current volume-weighted absolute behavior, and unsupported modes, types, and squared-error selections are rejected.
- [ ] #2 Equal-bin fitness is the positive arithmetic mean of normalized absolute errors over all currently scored bins, preserving existing temporal averaging, within-bin volume averaging, normalization floor, reference values, and mapping.
- [ ] #3 The configured objective is propagated consistently into prepared collector settings and native CMA summaries; neither mode is replaced with a hardcoded global_volume label. Controller admission rejects summaries whose settings differ from the expected objective.
- [ ] #4 CMA computes its positive fitness using existing return arithmetic with the configured mode, while existing RL reporting and RL/precursor accepted settings and behavior remain unchanged.
- [ ] #5 The selected objective is retained with campaign scientific settings; resuming with a different objective is rejected, and omitted selection remains compatible with existing volume-weighted campaigns.
- [ ] #6 Automated tests cover unequal-volume bins with distinct hand-checked equal-bin and volume-weighted scores, omitted/default selection, invalid configuration, native settings and summary labels for both modes, mismatched-summary rejection, and resume compatibility. No real solver execution occurs without separate approval.
- [ ] #7 CMA authoritative design, configuration, exchange/native-worker documentation, and example TOML describe both modes, their consistent summary labels, unchanged within-bin averaging, bin-layout implications, and the new-campaign requirement when changing objective.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for strict objective selection, hand-checked unequal-volume fitness, matching summary settings, and resume compatibility.
2. Propagate the selected absolute-error mode through CMA-only collector preparation, native validation/labels, controller admission, and shared return arithmetic; preserve RL/precursor restrictions.
3. Normalize the default for old campaign resume checks; update authoritative design, configuration, exchange, native-worker docs and example.
4. Run Python and CPU-native regression tests only; no solver launches.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented strict objective selection, CMA-only shared collector preparation, retained native summary labels, expected-settings admission, shared return scoring, and backward-compatible campaign comparison. Added hand-calculated 0.4 volume / 0.5 equal-bin cases, invalid settings, preparation, mismatch and resume tests. Initial local checks were stopped after user reminder; remaining verification runs in CPU-only debug-gpu allocation with documented include paths and short node-local TMPDIR. No real solver execution.

debug-gpu job 6197952 passed the focused 307-test suite. Broader checks exposed the native worker timing schema must not inherit evaluation.objective; worker JSON now explicitly retains only timing fields while collector JSON carries objective settings. Added full CLI substitute-worker fresh/resume coverage for both modes. First broad run also hit existing diagnostic path-length limits with nested pytest temp paths; rerunning with a short explicit node-local --basetemp rather than weakening the path checks.
<!-- SECTION:NOTES:END -->
