---
id: TASK-084
title: Support uniform mesh bins and prepare level0 eleven-bin configs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-11 06:37'
updated_date: '2026-11-11 06:37'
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
- [ ] #1 Exponent 1 supports uniform bins through construction, shared validation, reuse, and precursor/CMA collection preparation; existing stretched definitions retain their identities and checks.
- [ ] #2 Level0 and level0_coarse each have eleven-bin equal-spacing construct and validate configs; no real-mesh mappings are generated.
- [ ] #3 Tests cover equal spacing, invalid parameters, saved-edge integrity and downstream preparation; documentation explains the new option.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add fixture tests for exponent-1 construction, saved mapping validation/reuse, and precursor/CMA collection preparation; confirm the new behavior fails first.
2. Accept exponent >= 1 and retain finite positive widths for uniform bins, without changing stretched-bin edges or strict checks.
3. Add level0 and level0_coarse construct/validate configs and document usage; inspect configs without opening meshes.
4. Run CPU regressions and inspect the final diff. Do not generate real-mesh mappings or run/build a solver.
<!-- SECTION:PLAN:END -->
