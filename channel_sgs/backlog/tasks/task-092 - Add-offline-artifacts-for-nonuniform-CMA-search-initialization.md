---
id: TASK-092
title: Add offline artifacts for nonuniform CMA search initialization
status: Done
assignee:
  - '@pi'
created_date: '2026-11-12 18:37'
updated_date: '2026-11-12 22:35'
labels: []
dependencies: []
documentation:
  - docs/implement_cma_search_initialization.md
type: feature
ordinal: 89000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA currently starts with a single parameter search scale. Users need to compare magnitude-based and fixed-state actor-sensitivity approaches without repeating precursor simulations or performing analysis during training. Preserve a reusable, traceable reconstructed-input artifact per case and a separate actor-specific scale artifact. The agreed scope and implementation reference are in docs/implement_cma_search_initialization.md; implementation has not started.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Offline reconstruction produces a validated reusable pi5/pi10 input artifact from existing LOCAL_ACTOR exports, preserving source precision, identities and cell/time traceability; it samples equal cell counts uniformly per saved time, errors on insufficient cells or invalid sources/rows, and requires the existing reconstructed-versus-exported mu_sgs check to pass.
- [x] #2 An offline TOML selects the input artifact, analysis actor, magnitude or sensitivity method, validated settings and explicit output path; settings and justified defaults are documented, unsupported defaults require explicit values, and training performs none of this analysis.
- [x] #3 Magnitude analysis uses per-layer RMS weight baselines with a positive absolute weight_floor and per-bias RMS weighted-input baselines with a separate positive absolute bias_floor; the alternative bias perturbation-matching rule is documented as deferred.
- [x] #4 Sensitivity analysis uses s_i = RMS_samples(b_i * derivative(raw_output, parameter_i)) and u_i = b_i * clip(1/max(s_i, sensitivity_floor), minimum_adjustment, maximum_adjustment), with fixed reference 1, validated floors/bounds and bounds applied before RMS normalization.
- [x] #5 Immutable versioned scale artifacts contain positive finite RMS-1 scales, canonical parameter order, exact analysis-actor identity, source identities, settings, pre-normalization RMS and diagnostic summaries; incompatible or malformed inputs fail clearly.
- [x] #6 Fresh CMA training can explicitly select a saved scale artifact and applies initial coordinate standard deviations sigma0*d_i; uniform initialization remains the default, integrity/actor/layout/normalization incompatibilities fail before solver workers start, and perturbation response sizes are not loading acceptance thresholds.
- [x] #7 Campaign records preserve initialization identity and scales; resume restores the existing optimizer without recalculating or reapplying initialization and reproduces subsequent proposals even if the external scale file changes or is removed.
- [x] #8 Automated tests cover reconstruction and sampling/error rules, formulas and gradients, separate floors and bounds, artifact round trips and rejection cases, exact CMA coordinate-scale mapping, unchanged uniform behavior and resume; documentation includes offline and training examples, sigma0 interpretation and sampling limits.
- [x] #9 Optional offline diagnostics support both methods using seeded independent Gaussian perturbations sigma0*d_i*z_i at configurable sizes, draw counts and sample budgets; record RMS, maximum absolute and selected percentile changes in raw output and clipped action, plus capped viscosity where supported, or explicitly record that diagnostics were disabled; response sizes do not impose pass/fail thresholds.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add versioned immutable JSON input/scale artifacts with content identities and strict validation; reconstruct all source rows with the existing float32 functions and mandatory viscosity check, then sample equal counts per snapshot.
2. Add a strict offline TOML entry point for reconstruction and magnitude/sensitivity analysis, explicit numerical settings, balanced subsampling, and seeded optional response diagnostics.
3. Add optional training initialization selection, validate before workers, map scales through CMA_stds, retain initialization in campaign/checkpoints, and bypass the external artifact on resume.
4. Add analytical, artifact/reconstruction, startup and resume tests; run all development tests on debug-gpu. Document examples, tolerance, precision and limitations without overwriting the existing design edits.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Design review agreed: separate positive absolute weight/bias floors; exact reference-1 bounded inverse-sensitivity formula; bounds before RMS normalization; equal cell counts per time with errors for insufficient cells and invalid sources/rows; existing viscosity reconstruction check required. Perturbation checks are optional configurable diagnostics for either method, not acceptance thresholds. Numerical defaults must be justified from current conventions or required explicitly. Updated docs/implement_cma_search_initialization.md; implementation has not started.

Implemented immutable hashed JSON input/scale artifacts, offline TOML reconstruction and analytic magnitude/sensitivity methods, optional seeded raw/action/capped-viscosity diagnostics, training selection and campaign-owned resume provenance. Initial debug-gpu job 6229550 passed 166 existing/focused checks. Broader regression job 6229577 is running; final review and documentation are underway. Existing user changes to the implementation design document are untouched.

Final feature/controller/storage checks: debug-gpu job 6229824 passed 116 tests. Two broader-suite failures were reproduced unchanged against git HEAD in isolated debug-gpu baseline job 6229659: test_level0_campaign_settings_and_budget expects collection_steps=400000 while the existing config uses 250000; test_minimal_script_dispatches_one_controller[False-local] expects 20 CPUs but inherits the Slurm allocation value 4. These unrelated settings/tests are not changed. Exact nonuniform coordinate stds require canceling pycma full-sampler eigenvalue tie-breaking tilt using CMA_teststds while supplying requested d via CMA_stds; uniform options remain unchanged. Documentation is docs/cma-search-initialization.md.

Verification complete (all tests submitted to debug-gpu):
- Job 6229920: 117 feature/controller/storage tests passed on the final implementation. Log artifacts/task092/verified-6229920.log. AC1: manufactured pi5/pi10 source reconstruction, float64 volume preservation, traceability, seeded balanced selection, invalid/all-row checks, insufficiency/duplicate errors and mandatory independent viscosity rejection. AC2-4: TOML end-to-end analyses for both methods; analytic layer/bias expectations, separate floors, reference-1 sensitivity/bounds and finite-difference gradients. AC5-6: immutable artifact round trips, integrity/schema/actor/order/count/floor/nonfinite/RMS rejection, preparation-time failures and direct effective covariance/std mapping; uniform options unchanged. AC7: campaign/checkpoint retains full identity/scales; restored proposals match after external file alteration/removal, including generation-zero preparation using retained metadata. AC9: seeded both-method diagnostics, configurable sizes/draws/balanced sample budgets/percentiles, raw/clipped/capped-viscosity statistics and explicit disabled records. AC8: automated coverage above plus docs/cma-search-initialization.md with commands, TOMLs, normalization/sigma0 meaning and limits.
- Broad job 6229823: 949 passed, 41 skipped, 2 failures; artifacts/task092/final-6229823.log and regression-6229823.xml. Both failures reproduced against untouched git HEAD by baseline job 6229659; neither is caused by this task. Opt-in GPU/MPI/CUDA fixtures were not configured, and no real precursor or solver qualification was attempted.
- git diff --check passed. Existing design-document edits and unrelated precursor-input edits were left untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented reusable versioned reconstructed-input artifacts, strict offline TOML magnitude/reference-1 sensitivity analyses and optional seeded response diagnostics; fresh CMA validates exact actor-bound RMS-1 scales and applies sigma0*d with uniform behavior preserved. Campaign/checkpoint records embed initialization; resume restores optimizer/RNG without external scale dependence. Added usage documentation and debug-gpu test runner. Final focused verification: 117 passed; broad regression: 949 passed, 41 skipped, 2 independently confirmed baseline failures.
<!-- SECTION:FINAL_SUMMARY:END -->
