---
id: TASK-081
title: Add readable CMA segment progress logs and sampled coefficient histograms
status: Done
assignee:
  - '@pi'
created_date: '2026-11-09 21:07'
updated_date: '2026-11-09 21:53'
labels: []
dependencies: []
references:
  - >-
    /home/gridsan/hcairney/ALD/PyCharLES_SGS_HC_MOD/logs/scratch/launch_scratch_20260806_165744.log
  - >-
    /home/gridsan/hcairney/ALD/channel_sgs/runs/cma-Re550-L1-13bins-sigma0-0p0003/segments/20261109T103049Z-d12d6b3a1537/records.jsonl
documentation:
  - docs/cma-configuration.md
  - docs/build-charles.md
type: feature
ordinal: 79000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA training needs a readable live account of progress without requiring users to inspect JSON records. Capture the requirements agreed in the logging design conversation: retain existing campaign outputs, add a clean per-segment progress log, and expose inexpensive sampled distributions of the applied clipped effective C_S^2 for inspecting network behavior. Use the legacy scratch launch log as inspiration only; use this project’s objective and coefficient terminology, not q and alpha.

Implement only in /home/gridsan/hcairney/ALD/channel_sgs-cma on cma-development, away from running training in the original channel_sgs checkout. Preserve existing unrelated worktree changes. Never overwrite the original checkout’s executables, libraries, or active-run inputs/outputs. Read docs/build-charles.md before builds; explicitly set CHANNEL_SGS_ROOT and CHANNEL_SGS_BUILD to this development checkout and its own native build directory, inspect configuration/symlinks, and preserve in-source solver builds. A shared .venv is read-only and imports must select this checkout. Real solver runs require separate explicit approval.

Existing records.jsonl fields and other artifacts remain intact; the agreed exception is additive per-candidate coefficient statistics and histogram data in records.jsonl. No implementation or solver runs are authorized by task creation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Each new training segment has one progress.log, updated and flushed promptly during training, while existing outputs and record fields remain available.
- [x] #2 The readable startup summary identifies the objective, population size, initial sigma, parameter count, and new/resumed training context. Worker connection success and episode starts identify the relevant worker, generation, and candidate.
- [x] #3 Every candidate’s observed training error is reported with the appropriate E_volume or E_group name. Each completed generation reports error mean/std/min/max, CMA sigma, best candidate, best-so-far error and improvements, elapsed time, and checkpoint saves. Failures, timeouts, and stopping reasons are readable.
- [x] #4 Training config supports coefficient_stats_interval_steps defaulting to 1000 solver steps and coefficient_stats_bin_width defaulting to 0.001; invalid settings and excessive histogram sizes are rejected with clear errors, and existing configs retain valid defaults.
- [x] #5 Coefficient samples use the actual clipped effective C_S^2 passed to viscosity calculation, before any separate viscosity cap. Samples exclude warmup, count intervals from the start of each candidate evaluation window, and reset between candidates. An evaluation shorter than the interval samples its final step once.
- [x] #6 Statistics combine all owned cell coefficient values at sampled evaluation steps with equal weight per cell value, not volume weighting. Sampling cadence is in solver steps rather than network calls; no per-step coefficient collection, additional network inference, or individual-cell record output is required.
- [x] #7 A fixed-size histogram spans the configured clipping bounds using the requested bin width, with a narrower final bin when needed and exact upper-bound values included in the final bin. Counts combine across sampled steps with bounded memory use; no full cell arrays are transferred to the CPU solely for logging.
- [x] #8 Each candidate record in records.jsonl includes histogram edges and integer counts, sampled-step and sampled-cell-value counts, sampling interval metadata, mean/std/min/max, approximate p10/p50/p90, and separate exact lower/upper clipping-limit counts. Empty or failed evaluations are represented explicitly rather than inventing statistics.
- [x] #9 progress.log contains compact coefficient mean/std/min/max, approximate p10/p50/p90 clearly labelled as approximate, and clipping-limit fractions, including a highlighted best-candidate generation summary; histogram arrays remain in records.jsonl rather than cluttering the readable log.
- [x] #10 Tests cover configuration defaults/validation, interval scheduling and short evaluations, warmup exclusion and candidate resets, applied clipping semantics, histogram edge inclusion and partial last bins, counts and statistical/percentile accuracy, unavailable statistics, record compatibility, and readable logging events. Documentation explains the settings, sampling population, approximate percentiles, and output locations. Real solver runs remain separately approval-gated.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add validated evaluation sampling settings and fixed-size native coefficient summaries from the clipped device values already used for viscosity. Schedule by evaluation solver step, exclude warmup, reset per candidate, and transfer only reduced statistics.
2. Add additive coefficient evidence to candidate records and a promptly flushed per-segment progress.log covering startup, connections, episodes, errors, generation/best summaries, checkpoints and termination. Preserve existing evidence and resume compatibility.
3. Add focused configuration, numerical, scheduling, compatibility and readable-event tests; run baseline and regression checks on debug-gpu only, with no solver episodes.
4. Document settings and outputs, review all acceptance criteria, and record test evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented native sampled clipped-coefficient reductions, solver-step scheduling/reset, additive candidate summaries, and flushed segment progress logs. Focused host check job 6204488 on debug-gpu passed 173 tests and built isolated native libraries/device fixtures. Initial wider attempts exposed test-environment issues (missing documented host include paths, then overlong temporary paths); corrected the environment and use a short explicit pytest base directory. Wider host regression and separate GPU fixtures are in progress. No solver executable or solver episode has been launched, and the original checkout/shared environment remain untouched.

Final verification (all on debug-gpu, development imports verified, shared environment read-only):
- Host CMA regression job 6204682: 668 passed, 30 skipped. Skips were opt-in device and CUDA-compiler checks; separate GPU execution below covers the device checks. Log: build/task081/regression-6204682.log.
- Final focused host job 6204892: 241 passed, covering campaign startup/resume/failure logs, config validation, record preservation, native scheduling/warmup/reset, arithmetic, approximate percentiles and unavailable data. Log: build/task081/final-host-6204892.log.
- Follow-up focused summary/record checks: 20 passed, including the final added available-statistics record round-trip and validation of unreported statistics. Log: build/task081/final-summary-tests.log.
- Isolated native build job 6204997 succeeded for both libraries and device/bridge/coefficient fixtures. Final GPU job 6204999 on a V100: 21 passed. This verifies applied clipping before the viscosity cap, exact interior/lower/upper edge placement, partial final bins, integer counts, moments, repeated candidate resets and sampled owned-cell totals. Logs: build/task081/build-6204997.log and build/task081/gpu-6204999.log.
- git diff --check passed. Documentation and illustrative TOML explain the settings, output paths, equal-cell-value population, clipping counts, and nearest-rank occupied-bin-midpoint approximate percentiles.
Implementation details: only sampled solver steps trigger reductions; all inference batches contribute, and repeated complete calls within a step retain the final call. Histograms are capped at 4096 bins and only reduced arrays/moments reach the CPU. Legacy result records receive explicit unavailable coefficient data; unfinished failed evaluations are identified as unavailable in the stopping log rather than fabricated successful results. Diagnostic settings are excluded from scientific resume compatibility.
No numerical-flow solver episode, solver executable build/relink, original-checkout write, shared dependency installation or editable-environment change was performed.

Subsequent explicit user request authorized rebuilding/relinking the development solver (build only, no solver execution). Completed clean native-library and in-source CharLES rebuild under debug-gpu job 6205270 on d-7-5-1, exit 0, elapsed 2m41s. All solver make commands explicitly selected CHANNEL_SGS_ROOT=/home/gridsan/hcairney/ALD/channel_sgs-cma and CHANNEL_SGS_BUILD=/home/gridsan/hcairney/ALD/channel_sgs-cma/build/native-cma. Preflight confirmed active campaigns use the original checkout; the pending TASK-074 probe builds only its own tiny C program, not the solver. No shared writable build paths/symlinks were found.
Result: charles/src/BFM_RL_HC_TEST/charles_ig_gpu.exe, SHA256 bf16c6755c0d0059a3e781fc9d1604e451e0e4156d98e41a1844b08b6ebca563. Non-executing checks passed: ldd found no missing libraries; cuobjdump lists sm_70 ELF and PTX; nm confirms collect_coefficients and Device::configure_stats are linked. SHA256 verification proved the original executable, common libraries, and native archives unchanged. Git status before/after was identical, preserving all existing source changes. Log: build/task081/relink-6205270.log; detailed evidence: build/task081/relink-6205270/. No solver was launched or active-run configuration changed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented flushed per-segment progress.log reporting and bounded, solver-step-sampled applied clipped C_S^2 histograms/statistics in candidate records. Added validated defaults, preserved existing evidence and resume compatibility, and documented outputs and approximate percentiles. Verified on debug-gpu: 668 host regression tests passed, 241 final focused host checks passed, 20 follow-up summary checks passed, and 21 final V100 device/bridge checks passed; native libraries and fixtures built successfully. No solver executable was rebuilt or run, and the original checkout/shared environment were left untouched.

Follow-up at the user’s explicit request: development solver cleanly rebuilt and relinked on debug-gpu (job 6205270, exit 0). Dependency, sm_70 image, and new coefficient-symbol inspections passed. Original builds and existing source changes were verified unchanged; no solver execution occurred.
<!-- SECTION:FINAL_SUMMARY:END -->
