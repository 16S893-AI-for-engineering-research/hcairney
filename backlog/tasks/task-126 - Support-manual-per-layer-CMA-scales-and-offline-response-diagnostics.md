---
id: TASK-126
title: Support manual per-layer CMA scales and offline response diagnostics
status: Done
assignee:
  - '@pi'
created_date: '2026-11-17 08:28'
updated_date: '2026-11-17 08:56'
labels: []
dependencies: []
references:
  - configs/constant_0p0289_Re2000_scale_analysis/magnitude.toml
documentation:
  - docs/cma-search-initialization.md
type: feature
ordinal: 124000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The constant actor in artifacts/constant-0p0289/actor.json has 129 parameters in a 5-8-8-1 ReLU network, all zero except output bias 0.0289. Magnitude scales therefore reflect numerical floors, while local derivatives vanish except for the output bias. Allow explicit relative exploration scales that keep hidden-layer parameters near 1 while reducing final-layer weights and output-bias changes, and inspect finite perturbations on the existing Re2000 fields before training.

Scope: Python-only configuration, initialization, offline diagnostics, artifact/report support, tests and documentation. No solver/native code or rebuild, solver launch, training launch, or production analysis run. Existing magnitude config and results must remain untouched. Relevant code: src/channel_sgs/cma_initialization.py, cma_initialization_offline.py, cma_config.py, cma_run.py, cma_storage.py; the controller already accepts per-parameter CMA_stds. Existing reporting: scripts/extract_scale_analysis_report.py. Prior functionality is tracked by completed TASK-092, TASK-095 and TASK-096.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Training accepts [initialization] mode="manual" with weight_scales and bias_scales, each containing exactly one finite positive standard-deviation multiplier per forward layer. Reject missing values, wrong lengths, invalid numbers and incompatible mode-specific settings, including an artifact path with manual mode. No per-parameter overrides are required.
- [x] #2 Training and offline analysis use identical expansion in canonical parameter order (each layer W[out,in] row-major, then b[out]) and automatic RMS-1 normalization of the complete vector, preserving requested ratios. Initial perturbation standard deviation is sigma0 times normalized scale; scales are initial values, not permanent limits. Direct manual initialization requires no reconstructed flow inputs.
- [x] #3 Campaign metadata retains requested layer scales, normalized parameter scales and actor/layout identity. Fresh training passes these scales through existing CMA_stds support; resume validates retained metadata and restores optimizer state without recomputing or reapplying initial scales. Existing campaigns, uniform initialization and magnitude/sensitivity artifacts remain compatible.
- [x] #4 Offline analyze accepts method="manual" with weight_scales and bias_scales in [settings], alongside existing cells_per_time and seed. Reject magnitude/sensitivity-only settings for this method. Use existing actor/input compatibility checks and diagnostics settings (including enabled=false), sampling, seeds, sigma sizes, draws and percentiles; report changes in raw output, clipped action and capped viscosity globally and at exact y planes.
- [x] #5 Offline manual results are honestly identified manual scale artifacts, retaining requested/normalized scales, actor/input identities and provenance, normalization information and optional diagnostics. They load through training mode="artifact" and work with the existing Markdown/CSV/PNG/PDF report extraction. Manual and artifact initialization using the same scales give identical initial parameter standard deviations; do not relabel edited magnitude artifacts as manual results.
- [x] #6 Add configs/constant_0p0289_Re2000_scale_analysis/manual.toml using the constant actor, existing artifacts/cma_Re2000_level0_scale_analysis_v3/inputs.json, weight_scales=[1.0,1.0,0.1] and bias_scales=[1.0,1.0,0.01]. Match the sibling magnitude.toml sampling and diagnostic settings; write to a distinct manual-scales.json output without overwriting existing artifacts. These numerical choices are illustrative, not calibrated recommendations.
- [x] #7 Tests cover expansion/order, ratio preservation and RMS normalization, invalid settings, training/offline equivalence, optimizer forwarding, actor/layout mismatch rejection, artifact/report round trips, fresh-campaign bookkeeping and resume, plus regressions for existing modes and legacy artifacts. Tests do not require solver execution or a native rebuild.
- [x] #8 Update docs/cma-search-initialization.md with direct training and offline TOML examples, artifact reuse/report commands, normalization and sigma0 semantics, and the fact that finite perturbations can activate paths with zero local gradients. Diagnostics remain descriptive fixed-state evidence, not automatic scale selection or pass/fail thresholds for CFD stability; reused Re2000 states are not a constant-actor trajectory.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add shared validation, canonical layer expansion and RMS normalization for manual scales, with focused tests.
2. Connect direct training configuration, retained campaign metadata and existing CMA_stds/resume behavior.
3. Add offline manual artifacts and report support, preserving existing modes and legacy artifacts.
4. Add the illustrative manual config and documentation; run Python-only regression tests without solver/training/production analysis.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented shared manual layer expansion/RMS normalization, direct training and retained metadata validation, offline manual artifacts and report support. Added illustrative config and documentation. First debug-gpu regression: 225 passed, two new tests failed because they supplied two scales to a three-layer fixture; corrected those test inputs. No solver, training or production analysis launched.

Verification: debug-gpu job 6270749 completed successfully: 233 tests passed across manual/legacy initialization, offline/training equivalence, artifact/report round trips, configuration, controller, storage, run preparation and scale-analysis configs. One existing zero-response logarithmic-plot warning.
Additional synthetic campaign/integration/recovery/run/resume regression: job 6270759, 79 passed. Initial run used long default temporary paths and hit the existing diagnostic-path length limit in two tests; rerunning with --basetemp=/tmp/task126-$SLURM_JOB_ID resolved both without code changes. These tests use synthetic worker fixtures, not the solver or production training.
AC evidence: #1-2 manual kernel/settings/preparation tests and manual offline workflow; #3 retained-metadata, fresh campaign CMA_stds and checkpoint continuation tests; #4 enabled/disabled offline manual diagnostics using existing sampling/response routines; #5 true manual algorithm identity, mismatches, direct/artifact equality and generated Markdown/CSV/PNG/PDF; #6 config comparison test confirms paths, ratios, diagnostic/sampling parity and distinct output; #7 above regressions including legacy artifacts; #8 documentation reviewed for both TOML paths, report/reuse commands and scientific limitations. git diff --check passed. No native changes/rebuild, solver execution, production training or production analysis. Existing magnitude config/results untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added direct per-layer manual CMA initialization with canonical expansion and RMS-1 normalization, retained campaign metadata/resume validation, genuine offline manual artifacts and existing report extraction support. Added illustrative constant-actor manual.toml and documentation. Verified on debug-gpu: 233 focused tests plus 79 synthetic campaign/resume regression tests passed. No solver, native rebuild, production training or production analysis performed.
<!-- SECTION:FINAL_SUMMARY:END -->
