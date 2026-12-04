---
id: TASK-53.4
title: Add wall-unit velocity comparisons to forcing sweeps
status: Done
assignee:
  - '@openai'
created_date: '2026-10-22 16:52'
updated_date: '2026-10-22 16:59'
labels: []
dependencies: []
parent_task_id: TASK-53
ordinal: 91000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Extend the existing LES fluctuation plots with a separate velocity-profile figure so users can inspect closure baseline, forcing spread, mean shift and agreement with a chosen DNS reference.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Each complete candidate produces a separate two-panel side-by-side figure with U+ horizontal and y+ vertical: realizations, matching unforced closure and ensemble mean on the left; DNS and ensemble mean on the right.
- [x] #2 Sweep TOML selects a DNS reference using existing project loading and fixed wall-unit conventions; invalid references fail clearly and existing configs remain usable.
- [x] #3 Existing LES plots and incomplete-ensemble safeguards are preserved; focused tests and user documentation cover the addition.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add optional top-level dns_reference path relative to sweep TOML, validate the existing percent-commented y/h, y+, U+ format before solves and retain reference data/hash. Existing configs stay usable without guessing a DNS case.
2. Test then add separate velocity-profiles.png for complete candidates: fixed sqrt(G*h) wall units, actual cell centres, ordinary matching-closure unforced baseline, all ordinary members and complete mean; side-by-side DNS comparison. Without a configured DNS, label its absence explicitly.
3. Preserve LES plots and incomplete safeguards, document config/output conventions and run focused regression tests plus a bounded real-solver check.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented in python/channel_rans/forcing_pilot.py, the existing scripts/sweep_forcing.py entry point. Complete candidates now write velocity-profiles.png alongside unchanged comparison.png. Fixed case u_tau=sqrt(G*h), actual cell centres, ordinary matching-evaluation-closure baseline, ordinary members only and complete-ensemble mean are used. Both panels are side-by-side with U+ horizontal/y+ vertical, linear axes. Incomplete candidates still receive no accepted mean or figures.
Optional top-level dns_reference resolves relative to TOML and reads the same native percent-commented y/h,y+,U+ column convention as scripts/plot_final_profile.py; malformed references fail before solves/output. Raw DNS wall units are retained without rescaling/projection. dns-reference.json stores samples/path/hash and report.json records identity. Without a reference older configs remain usable and the right panel explicitly labels the missing DNS. Updated four illustrative/smoke configs and docs/forcing-pilot.md.
Test-first checks reproduced missing config/plot behavior before implementation. Final verification: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python/test_forcing_pilot.py tests/python/test_forcing_pilot_sources.py tests/python/test_forcing_pilot_inverse.py tests/python/test_forcing.py tests/python/test_forced_solver.py tests/python/test_velocity_forcing.py -q => 199 passed; one expected NumPy warning from intentionally empty invalid-DNS fixture. Tests cover non-unit friction scale/nonuniform cells, exact plotted arrays/orientation/layout, absence of DNS, DNS persistence/paths/invalid contents, unchanged LES arrays/figures and incomplete suppression. All four bundled DNS profiles and four updated example configs parsed successfully. git diff --check passed.
Bounded software smoke: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 timeout 120 /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python scripts/sweep_forcing.py configs/forcing-pilot-smoke.toml --output runs/task-53-4-velocity-plot-smoke => 1/1 complete candidate; baseline, zero-field ordinary and tighter repeat all converged. Inspected emitted zero/velocity-profiles.png: legible side-by-side plots with correct axes, baseline/member/mean legend and selected Re550 DNS. No nonzero targeted pilot, training, production-selection or final-test work launched. Parent TASK-53 remains open.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added separate wall-unit velocity figures and configurable DNS references to forcing sweeps; retained LES plots and complete-ensemble safeguards. Verified by 199 passing tests, valid bundled DNS/example configuration checks, git diff --check, and an inspected bounded three-solve zero-forcing smoke under runs/task-53-4-velocity-plot-smoke. Parent TASK-53 remains In Progress.
<!-- SECTION:FINAL_SUMMARY:END -->
