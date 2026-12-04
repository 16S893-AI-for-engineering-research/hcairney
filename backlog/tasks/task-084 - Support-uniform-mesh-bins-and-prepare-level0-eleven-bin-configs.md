---
id: TASK-084
title: Support uniform mesh bins and prepare level0 eleven-bin configs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-11 06:37'
updated_date: '2026-11-11 06:42'
labels: []
dependencies: []
ordinal: 82000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user wants eleven equal-width bins for level0 and level0_coarse. The existing power-law builder and shared reader reject exponent 1. Prepare configuration files only: generating mappings for the real meshes and running solvers are explicitly excluded.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Exponent 1 supports uniform bins through construction, shared validation, reuse, and precursor/CMA collection preparation; existing stretched definitions retain their identities and checks.
- [x] #2 Level0 and level0_coarse each have eleven-bin equal-spacing construct and validate configs; no real-mesh mappings are generated.
- [x] #3 Tests cover equal spacing, invalid parameters, saved-edge integrity and downstream preparation; documentation explains the new option.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add fixture tests for exponent-1 construction, saved mapping validation/reuse, and precursor/CMA collection preparation; confirm the new behavior fails first.
2. Accept exponent >= 1 and retain finite positive widths for uniform bins, without changing stretched-bin edges or strict checks.
3. Add level0 and level0_coarse construct/validate configs and document usage; inspect configs without opening meshes.
4. Run CPU regressions and inspect the final diff. Do not generate real-mesh mappings or run/build a solver.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Verification: 478 passed with .venv/bin/python -B -m pytest -q tests/test_power_bins.py tests/test_mesh_bins.py tests/test_mesh_cli.py tests/test_device_returns.py tests/test_returns.py tests/test_reference_profile.py tests/test_reference_cli.py tests/test_cma_config.py tests/test_precursor.py. Initial uniform tests failed on the old exponent > 1 guard as intended. Existing stretched boundary/mapping identities were recorded before changes and pinned in regression tests.
Both construct configs passed inspect; all four configs passed load_config and pairing checks. Both planned real-mesh output paths are absent. git diff --check passed. No real-mesh mapping generation, solver builds, solver runs, or dependency changes. Backlog remote refresh is unavailable due to SSH permissions; local task operations succeeded.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Enabled exponent 1 in shared power-law construction/validation while preserving stretched edges and checks. Added eleven-bin uniform construct/validate config pairs for level0 and level0_coarse, documentation, and saved-mapping/precursor/CMA preparation tests. Verified 478 CPU tests and config inspection; no real-mesh mappings generated.
<!-- SECTION:FINAL_SUMMARY:END -->
