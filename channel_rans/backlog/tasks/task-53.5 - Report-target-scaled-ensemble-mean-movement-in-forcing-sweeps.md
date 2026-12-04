---
id: TASK-53.5
title: Report target-scaled ensemble mean movement in forcing sweeps
status: Done
assignee:
  - '@openai'
created_date: '2026-10-22 17:57'
updated_date: '2026-10-22 18:03'
labels: []
dependencies: []
parent_task_id: TASK-53
ordinal: 92000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Assess whether adding realizations moves the ensemble mean much less than its error against the physical RL target, using identical fixed target scaling rather than comparing dimensional movement with a dimensionless score.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Optional scoring_target validates saved RL target identity, mesh and physics before solves and retains a copied target and hash.
- [x] #2 Complete prefix reports preserve absolute metrics and add E_volume, sqrt_E_volume, target-scaled previous/maximum movement and ratios using current-prefix error; undefined ratios are null with reasons.
- [x] #3 Absent targets and incomplete ensembles retain prior behavior; no automatic convergence threshold is introduced.
- [x] #4 Focused tests and documentation cover formulas, edge cases, preflight and saved outputs; example config references runs/task-29/target.json.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add tests for target-scaled prefix metrics and optional target preflight/artifacts, preserving existing behavior.
2. Reuse RL target loading/scoring, add fixed-scale movement ratios and target evidence.
3. Update example config/docs, run focused regressions and record results; no production sweep.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented optional scoring_target in forcing_pilot.py using the shared RL projection loader and scoring function. Exact target bytes are read once, validated against case faces/physics, copied to scoring-target.json and hashed in report.json. Complete prefixes retain dimensional diagnostics and add E_volume/sqrt_E_volume plus target_scaled_rms, movement_to_target_error_ratio and ratio_unavailable_reason in both movement comparisons. Ratios use current-prefix target error; zero/nonfinite denominators/results have explicit null ratios, with no floor or automatic convergence threshold. Absent targets and incomplete candidates retain prior behavior.

Updated docs/forcing-pilot.md and both main/velocity-inversion example configs. This checkout has no runs/task-29/target.json; examples explicitly reference ../../channel_rans/runs/task-29/target.json, the retained user-approved target. Read-only resolve + prepare_context + load_scoring_target checks passed for both configs (64 cells; sha256:618698f3646759d12def52d7ae5bc53fefe9c09ff3748fe9a73728be477b1b05). No solver advance, forcing generation or production sweep was performed by that preflight.

Test-first evidence: initial metric tests failed on missing target keyword; subsequent integration tests failed on unrecognized scoring_target before implementation. Final verification in channel-rans-dev with OMP/MKL/OPENBLAS threads=1: python -m pytest tests/python/test_forcing_pilot.py tests/python/test_forcing_pilot_sources.py tests/python/test_forcing_pilot_inverse.py tests/python/test_forcing_pilot_scoring.py tests/python/test_rewards.py tests/python/test_forcing.py tests/python/test_forced_solver.py -q => 210 passed, 1 skipped (optional standalone TASK-20 runner absent), 1 existing empty-DNS loadtxt warning. New tests include independent hand-calculated nonuniform/nonunit scaling, RL-score agreement, skipped prefix counts, tiny nonzero errors, zero and nonfinite ratios, strict target preflight, retained bytes/hash, incomplete candidates and saved report/summary consistency. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added optional fixed-RL-target scoring and mean-movement/error ratios to forcing sweep prefix reports, retaining prior absolute metrics and complete-ensemble policy. Documented config/output semantics and limitations, and pointed two examples to the retained task-29 target. Verified by 210 passing focused/regression tests (one optional-input skip), clean diff checks and compatible read-only preflight of both examples. No production sweep or convergence threshold; parent TASK-53 remains open.
<!-- SECTION:FINAL_SUMMARY:END -->
