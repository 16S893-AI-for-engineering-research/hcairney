---
id: TASK-87
title: >-
  Add bounded training resampling after convergence failures with compact
  reporting
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-20 18:44'
updated_date: '2026-10-20 22:44'
labels: []
dependencies: []
references:
  - python/channel_rans/train.py
  - python/channel_rans/training_config.py
  - python/channel_rans/run_scripted.py
  - python/channel_rans/exploration.py
  - python/channel_rans/checkpoint.py
  - docs/task-30-stop-exclusion.md
type: feature
ordinal: 86000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
An isolated exploratory training solve that fails to converge currently pauses the whole run. Allow explicitly enabled, bounded fresh exploration so occasional numerical failures do not interrupt otherwise useful training, while retaining failed-work accounting and excluding unfinished solutions from learning. This revises the training pause-on-first-failure policy; it does not relax standalone scripted evaluation, performance-check or actor-update diagnostic failure handling. The agreed scope is parameter-noise resampling around the unchanged learned actor, not actor reinitialization, solver backoff, larger solver allowances or failure penalties. Keep failed-attempt disk output minimal. Resume uses only its selected checkpoint: no information after that checkpoint is retained or consulted.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 RL experiment TOML exposes [training.failure_recovery] with max_consecutive_resamples and max_total_resamples. Both are nonnegative integers defaulting to 0; invalid values are rejected and omitted settings preserve pause-on-first-failure behaviour. Effective settings are included in resolved configuration/reporting.
- [ ] #2 Only exploratory training convergence failures caused by the callback-call limit, maximum solver retries or maximum step attempts qualify for recovery. Their distinct reasons are recorded but all use the same recovery action. Other numerical failures, programming/configuration errors, invalid data, interruptions and storage errors do not trigger recovery; existing explicit stopping/error behaviour remains.
- [ ] #3 After an eligible failure, the learned actor and learner state remain unchanged; no failed evaluation enters replay, receives a training return or triggers learner updates. A permitted replacement draws fresh parameter noise at the configured exploration scale around the same learned actor and restarts from the prescribed initial flow state, without solver-setting changes or reuse of unfinished flow fields.
- [ ] #4 Limits count replacement draws actually made, excluding the original draw. A consecutive limit of 3 permits up to three replacements after an original failure; failure of the third replacement pauses before another draw. Successful training collection resets the consecutive count only. Total replacements are bounded within the current start/resume window, and either limit of 0 prevents replacement. Distinct attempts have unique identities even when no successful training boundary advances.
- [ ] #5 Every invoked failed or successful training solve consumes attempted_solve_limit using existing accounting. No replacement is drawn when that budget is exhausted. Exhaustion ends normally with reason attempted_solve_limit even if the last solve failed; this reason takes priority if a recovery limit is reached simultaneously. Otherwise an exhausted recovery allowance pauses with an explicit reason identifying the relevant limit(s).
- [ ] #6 Recovery is not applied to standalone scripted evaluations, unperturbed performance checks or actor-update diagnostics. Their failure handling remains unchanged, as do successful-evaluation output behaviour and learning schedules.
- [ ] #7 Each eligible failed attempt has a compact entry in the existing history.jsonl containing attempt/evaluation identity, learned actor version, failure reason, available final residual and solver work, recovery counters, and the decision to resample, pause or finish for budget exhaustion. Missing diagnostics remain explicitly unavailable. No separate failed-attempt reports/directories, arrays, coefficient or velocity fields, residual histories, actor files or per-attempt debug dumps are written by default, in either full or checkpoint_only training-evidence mode. This task does not change existing audit flush/fsync frequency.
- [ ] #8 Existing run summaries report failure counts by reason, resamples and stopping reason, with failed work included in solver-work totals. Keep lifetime failure/resample counts separate from the counters that enforce recovery limits; no separate per-failure summary files are required.
- [ ] #9 Checkpoints retain the exploration random state and reporting counts needed for consistent continuation. Resume restores only the selected checkpoint, discards all post-checkpoint progress, and resets both recovery-limit counters to zero, while retaining lifetime counts up to that checkpoint. It continues the checkpoint random sequence rather than restarting exploration; post-checkpoint draws may legitimately repeat. A resume entry in history.jsonl records the reset and effective recovery limits and attempted-solve budget, including an increased budget when requested. max_total_resamples is documented as per start/resume window, not lifetime.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Add focused automated tests for TOML defaults/validation, all three eligible failure reasons, excluded error classes, successful recovery, both resample limits and off-by-one rules, unchanged actor/replay/learner state on failure, distinct attempt identities, budget accounting and stopping-reason precedence.
- [ ] #2 Add checkpoint/resume tests demonstrating reset enforcement counters, retained checkpoint lifetime counts, continued checkpoint random state, increased attempted-solve budget, and no use of post-checkpoint information.
- [ ] #3 Verify compact failed-attempt output in both evidence modes, including no default failed-attempt debug dumps, unchanged successful output, and explicit stopping on audit/storage errors; exercise an actual numerical budget-exhaustion case as well as injected failures.
- [ ] #4 Document TOML examples, limit semantics, failure eligibility, attempted-budget accounting, output trade-offs and checkpoint-only resume semantics. Update conflicting training pause-on-first-failure documentation without weakening standalone, selection or diagnostic contracts.
- [ ] #5 Run relevant configuration, training, replay/exclusion, checkpoint/resume and reporting regression tests plus git diff --check; record exact commands/results and review scope before completion. Passing tests are software/numerical checks, not physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add validated failure-recovery settings and focused tests for defaults and limits.
2. Defer training evidence publication until convergence, report eligible failures compactly, and implement bounded fresh-noise replacement with attempted-budget precedence.
3. Retain lifetime reporting and exploration state in checkpoints; reset enforcement counters on selected-checkpoint resume.
4. Add failure, output, budget, state-exclusion and resume coverage; update documentation and run relevant regression tests.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented validated recovery settings, deferred full-mode training publication, compact eligible failure entries, budget-first bounded replacement, and checkpoint lifetime counts with reset enforcement counters. Focused recovery/output/error tests passed apart from an expected interruption-output assertion, now updated to retain the existing interrupt artifact contract. Resume reporting no longer scans discarded history; actual_work report is explicitly retained-lineage scoped, while the offline audit helper remains available.
Environment discovery: base Python lacks pytest; channel-rans-dev editable install points at another checkout. Tests use this checkout via PYTHONPATH=$PWD/python with build/task-4-dev-venv/bin/python and a temporary local extension symlink, plus all three fixed-thread variables. Initial wrong-environment runs are not implementation regression results.
<!-- SECTION:NOTES:END -->
