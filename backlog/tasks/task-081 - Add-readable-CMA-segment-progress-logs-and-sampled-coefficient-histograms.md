---
id: TASK-081
title: Add readable CMA segment progress logs and sampled coefficient histograms
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-09 21:07'
updated_date: '2026-11-09 21:37'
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
- [ ] #1 Each new training segment has one progress.log, updated and flushed promptly during training, while existing outputs and record fields remain available.
- [ ] #2 The readable startup summary identifies the objective, population size, initial sigma, parameter count, and new/resumed training context. Worker connection success and episode starts identify the relevant worker, generation, and candidate.
- [ ] #3 Every candidate’s observed training error is reported with the appropriate E_volume or E_group name. Each completed generation reports error mean/std/min/max, CMA sigma, best candidate, best-so-far error and improvements, elapsed time, and checkpoint saves. Failures, timeouts, and stopping reasons are readable.
- [ ] #4 Training config supports coefficient_stats_interval_steps defaulting to 1000 solver steps and coefficient_stats_bin_width defaulting to 0.001; invalid settings and excessive histogram sizes are rejected with clear errors, and existing configs retain valid defaults.
- [ ] #5 Coefficient samples use the actual clipped effective C_S^2 passed to viscosity calculation, before any separate viscosity cap. Samples exclude warmup, count intervals from the start of each candidate evaluation window, and reset between candidates. An evaluation shorter than the interval samples its final step once.
- [ ] #6 Statistics combine all owned cell coefficient values at sampled evaluation steps with equal weight per cell value, not volume weighting. Sampling cadence is in solver steps rather than network calls; no per-step coefficient collection, additional network inference, or individual-cell record output is required.
- [ ] #7 A fixed-size histogram spans the configured clipping bounds using the requested bin width, with a narrower final bin when needed and exact upper-bound values included in the final bin. Counts combine across sampled steps with bounded memory use; no full cell arrays are transferred to the CPU solely for logging.
- [ ] #8 Each candidate record in records.jsonl includes histogram edges and integer counts, sampled-step and sampled-cell-value counts, sampling interval metadata, mean/std/min/max, approximate p10/p50/p90, and separate exact lower/upper clipping-limit counts. Empty or failed evaluations are represented explicitly rather than inventing statistics.
- [ ] #9 progress.log contains compact coefficient mean/std/min/max, approximate p10/p50/p90 clearly labelled as approximate, and clipping-limit fractions, including a highlighted best-candidate generation summary; histogram arrays remain in records.jsonl rather than cluttering the readable log.
- [ ] #10 Tests cover configuration defaults/validation, interval scheduling and short evaluations, warmup exclusion and candidate resets, applied clipping semantics, histogram edge inclusion and partial last bins, counts and statistical/percentile accuracy, unavailable statistics, record compatibility, and readable logging events. Documentation explains the settings, sampling population, approximate percentiles, and output locations. Real solver runs remain separately approval-gated.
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
<!-- SECTION:NOTES:END -->
