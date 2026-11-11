---
id: TASK-084
title: Support uniform mesh bins and prepare level0 eleven-bin configs
status: To Do
assignee: []
created_date: '2026-11-11 06:37'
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
