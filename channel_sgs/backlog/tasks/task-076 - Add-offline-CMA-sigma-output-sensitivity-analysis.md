---
id: TASK-076
title: Add offline CMA sigma output-sensitivity analysis
status: Done
assignee:
  - '@pi'
created_date: '2026-11-09 08:38'
updated_date: '2026-11-09 08:44'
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
- [x] #1 CLI accepts actor, relocated original dataset, sigma values, candidates, seed and sample/batch controls, validating inputs and dataset identity.
- [x] #2 Reports reproducible raw/applied output changes, mean shifts, tail changes and clipping with per-candidate JSON and aggregate console summaries.
- [x] #3 Analytical and CLI tests plus usage documentation cover the analysis and its offline limitations.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse validated actor loading, canonical parameter layout and original-dataset identity checks.
2. Add CPU-only CLI with seeded paired Gaussian directions, configurable row subsampling, raw/applied metrics and JSON results.
3. Test analytical metrics and reproducibility/errors, run a bounded check on the copied dataset, and document usage/limitations.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added scripts/analyze_cma_sigma.py and docs/cma-configuration.md usage. Reuses original dataset identity reader (training/plotting extras), canonical actor layout and float64 CPU inference. Paired Gaussian directions across scales; independent row RNG; no optimizer or solver. Analytical metric/single-neuron tests, relocated-data CLI reproducibility/input preservation, all-row sampling, bad input and hash/overwrite rejection tests pass. Targeted regression: 32 passed in 6.81s; git diff --check passed. Real copied-dataset run: 32 candidates/scale, seed17, 20000 validation rows/sample seed42; output /tmp/channel-sgs-cma-sigma-analysis-task076.json. Applied relative RMS median: .0264676/.0794221/.264961 for sigma .0001/.0003/.001; .001 maximum lower-clipping fraction .15485. No CFD/GPU/build or source input modifications.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented configurable offline CMA sigma analysis with per-candidate JSON, console summaries and usage documentation. Verified analytical expectations and CLI behavior with 32 passing targeted tests plus a 32-candidate/three-scale check on the copied production dataset. Results measure offline sensitivity only, not solver stability.
<!-- SECTION:FINAL_SUMMARY:END -->
