---
id: TASK-68
title: Add opt-in checkpoint-only training evidence for low-file-count runs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-14 14:23'
updated_date: '2026-10-14 15:10'
labels: []
dependencies: []
references:
  - python/channel_rans/training_config.py
  - python/channel_rans/train.py
  - python/channel_rans/replay.py
  - python/channel_rans/checkpoint.py
  - python/channel_rans/run_scripted.py
  - python/channel_rans/selection.py
  - scripts/plot_training_history.py
  - scripts/plot_best_learned_profile.py
  - scripts/plot_best_learned_coefficients.py
  - docs/training-toml.md
type: enhancement
ordinal: 68000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-40 example runs/task-40/task40-global-cells-replay-cells-s1 has 1,000 training evaluations and 101 selection checks. Each training evaluation currently writes five inputs files and seven store files (about 12,000 files across training), exhausting filesystem file limits. The user needs selection history, best learned profile and applied coefficients plots, not permanent per-training-evaluation evidence. An opt-in mode should avoid creating these files while retaining all selection checks, exact checkpoint-based same-run resume, and a truthful summary of failures. Default/full-evidence behavior must remain unchanged. Approved design: [outputs] training_evidence="checkpoint_only" (default "full") independent of save_debug_state; require performance checks and checkpoints; checkpoint replay must be self-contained. Final-only checkpoints support post-completion extension but cannot resume an interrupted run. This is for new runs only; do not delete or alter existing TASK-40 runs, frozen configurations, or provenance contracts of full mode. Planning only is authorized so far; no source edits yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 TOML accepts strict optional [outputs] training_evidence="full" or "checkpoint_only", defaulting to full, with invalid/unknown values rejected; checkpoint_only requires enabled performance checks and checkpoints; resolved run and dry-run show effective mode; changing mode on same-run resume is rejected.
- [ ] #2 In checkpoint_only mode, each completed training evaluation produces a complete validated learning group without writing per-training-evaluation inputs/ or store/evaluations/ files; no bogus publication manifest/path is logged; failures pause without learner updates and leave a useful history summary. Full mode retains its existing persisted-and-reloaded-before-admission behavior.
- [ ] #3 Selection checks retain all selected actor files, references, evaluation inputs including solver result required for physical diagnostics, and published selection records. scripts/plot_training_history.py, scripts/plot_best_learned_profile.py and scripts/plot_best_learned_coefficients.py work on a bounded checkpoint_only run without training evaluation files.
- [ ] #4 Checkpoint state owns and verifies retained replay groups for checkpoint_only mode, so periodic checkpoint resume reproduces uninterrupted replay sampling, learner/optimizer states, RNG state, counters and selection results at the same logical boundary without training evaluation files; final_only completes and extends after completion but is documented not to support interrupted-run recovery. Full-mode checkpoint file/hash checks remain unchanged.
- [ ] #5 Two short runs with identical seeds and settings, differing only in training_evidence mode (and distinct output paths), produce matching evaluation outcomes, sampled batches, learner/optimizer states, work counters, selection scores and selected plot inputs, while checkpoint_only creates no per-training-evaluation inputs/store files and full mode retains them. Compare actual file categories/counts from these fixtures; the 1,000-evaluation TASK-40 run is illustrative only and must not be rerun to satisfy acceptance.
- [ ] #6 Documentation distinguishes full versus checkpoint_only evidence guarantees, replay restoration, failure summaries, full selection retention and plotting needs, restart limitations and periodic checkpoint cadence, incompatibility of cleanup on existing run folders, and independent save_debug_state option.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused configuration, successful/failure-path, publication, selection plotting and exact periodic/final-only resume tests pass and test commands/results are recorded before closing.
- [ ] #2 Run relevant existing full-evidence, training, selection, checkpoint and TOML regression tests and review the diff for unintended changes.
- [ ] #3 A small paired real-solver fixture records matching training/selection results and differing file counts and categories across modes; no 1,000-evaluation campaign run, existing-run cleanup, or frozen TASK-40 configuration modifications.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Recheck current training, persisted-evidence, selection, replay and checkpoint contracts; write bounded failing tests for TOML resolution, required toggles, selected plots, file counts, interruption and resume.
2. Add the strict opt-in output mode (default full), mode identity in run metadata/checkpoint compatibility, and truthful audit events; keep full-evidence behavior unchanged.
3. For training collection only, build and validate complete owned learning records without writing per-evaluation inputs/store files; preserve pause-on-failure, counters and no-retry semantics. Keep selection on the existing persisted path, including result.json for diagnostics.
4. Teach replay admission/serialization to accept the new validated in-memory training records only in checkpoint_only mode; embed the retained replay groups in the checkpoint payload, validate their hashes/shape/compatibility on restore, and limit checkpoint evidence references to files actually retained. Reject cross-mode resume; preserve unchanged full-mode publication validation.
5. Run same-seed bounded full/checkpoint_only comparisons, periodic exact-resume and final-only extension tests, negative tamper/failure tests, all three plot scripts, file-count check and relevant regressions. Document guarantees and limits; review the diff. No source edits until separately authorized.

Implement with separate owned checkpoint-only replay records; keep existing full publication checks and selection persistence untouched.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented TOML opt-in mode, in-memory validated training collection/replay, self-contained hashed checkpoint replay groups, strict cross-mode resume rejection, unchanged persisted selection/full modes, documentation and bounded real-solver tests. Focused paired fixture: full 10 training input + 14 training store files vs checkpoint_only 0 + 0; selection input/store counts 15/21 in both. Regression command: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MPLBACKEND=Agg PYTHONPATH=python /home/gridsan/hcairney/.conda/envs/channel-rans-dev/bin/python -m pytest -q tests/python/test_toml_training.py tests/python/test_debug_outputs.py tests/python/test_replay.py tests/python/test_checkpoint.py tests/python/test_training.py tests/python/test_selection.py tests/python/test_training_failures.py tests/python/test_training_evidence.py --maxfail=1: 293 passed (before final small test additions/refactor). Focused final run: 6 passed, 46 deselected; includes plots, tamper, numerical failure, periodic/final_only resume.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-14 14:46
---
Implementation authorized by user. Clarifications: training_evidence and save_debug_state remain independent; existing failure history/run_stop summary is sufficient; in checkpoint_only do not publish/log nonexistent training artifact paths.
---
<!-- COMMENTS:END -->
