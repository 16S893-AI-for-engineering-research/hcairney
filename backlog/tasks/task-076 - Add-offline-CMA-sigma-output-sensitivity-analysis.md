---
id: TASK-076
title: Add offline CMA sigma output-sensitivity analysis
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-09 08:38'
updated_date: '2026-11-09 08:39'
labels: []
dependencies: []
ordinal: 76000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Select an initial CMA search scale around a pretrained actor using representative copied training data before spending solver time. Compare equal absolute Gaussian parameter perturbations with the baseline without modifying inputs or launching CFD.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 CLI accepts actor, relocated original dataset, sigma values, candidates, seed and sample/batch controls, validating inputs and dataset identity.
- [ ] #2 Reports reproducible raw/applied output changes, mean shifts, tail changes and clipping with per-candidate JSON and aggregate console summaries.
- [ ] #3 Analytical and CLI tests plus usage documentation cover the analysis and its offline limitations.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse validated actor loading, canonical parameter layout and original-dataset identity checks.
2. Add CPU-only CLI with seeded paired Gaussian directions, configurable row subsampling, raw/applied metrics and JSON results.
3. Test analytical metrics and reproducibility/errors, run a bounded check on the copied dataset, and document usage/limitations.
<!-- SECTION:PLAN:END -->
