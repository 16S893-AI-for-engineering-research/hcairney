---
id: TASK-68
title: Add opt-in checkpoint-only training evidence for low-file-count runs
status: Done
assignee:
  - '@pi'
created_date: '2026-10-14 14:23'
updated_date: '2026-10-14 15:23'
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
TASK-40 example runs/task-40/task40-global-cells-replay-cells-s1 has 1,000 training evaluations and 101 selection checks. Each training evaluation previously wrote five input and seven store files (about 12,000 training files), exhausting filesystem limits. Add an opt-in mode that avoids training evaluation files while retaining all selection checks, exact checkpoint-based same-run resume, and truthful failure history. Default/full evidence behavior remains unchanged. Approved design: [outputs] training_evidence="checkpoint_only" (default "full") independent of save_debug_state; require performance checks and checkpoints; checkpoint replay must be self-contained. Final-only checkpoints support post-completion extension but cannot resume an interrupted run. New runs only: do not delete or alter existing TASK-40 runs, frozen configurations, or full-mode provenance. User authorized implementation and confirmed existing failure history is sufficient.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 TOML accepts strict optional [outputs] training_evidence="full" or "checkpoint_only", defaulting to full, with invalid/unknown values rejected; checkpoint_only requires enabled performance checks and checkpoints; resolved run and dry-run show effective mode; changing mode on same-run resume is rejected.
- [x] #2 In checkpoint_only mode, each completed training evaluation produces a complete validated learning group without writing per-training-evaluation inputs/ or store/evaluations/ files; no bogus publication manifest/path is logged; failures pause without learner updates and leave a useful history summary. Full mode retains its existing persisted-and-reloaded-before-admission behavior.
- [x] #3 Selection checks retain all selected actor files, references, evaluation inputs including solver result required for physical diagnostics, and published selection records. scripts/plot_training_history.py, scripts/plot_best_learned_profile.py and scripts/plot_best_learned_coefficients.py work on a bounded checkpoint_only run without training evaluation files.
- [x] #4 Checkpoint state owns and verifies retained replay groups for checkpoint_only mode, so periodic checkpoint resume reproduces uninterrupted replay sampling, learner/optimizer states, RNG state, counters and selection results at the same logical boundary without training evaluation files; final_only completes and extends after completion but is documented not to support interrupted-run recovery. Full-mode checkpoint file/hash checks remain unchanged.
- [x] #5 Two short runs with identical seeds and settings, differing only in training_evidence mode (and distinct output paths), produce matching evaluation outcomes, sampled batches, learner/optimizer states, work counters, selection scores and selected plot inputs, while checkpoint_only creates no per-training-evaluation inputs/store files and full mode retains them. Compare actual file categories/counts from these fixtures; the 1,000-evaluation TASK-40 run is illustrative only and must not be rerun to satisfy acceptance.
- [x] #6 Documentation distinguishes full versus checkpoint_only evidence guarantees, replay restoration, failure summaries, full selection retention and plotting needs, restart limitations and periodic checkpoint cadence, incompatibility of cleanup on existing run folders, and independent save_debug_state option.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused configuration, successful/failure-path, publication, selection plotting and exact periodic/final-only resume tests pass and test commands/results are recorded before closing.
- [x] #2 Run relevant existing full-evidence, training, selection, checkpoint and TOML regression tests and review the diff for unintended changes.
- [x] #3 A small paired real-solver fixture records matching training/selection results and differing file counts and categories across modes; no 1,000-evaluation campaign run, existing-run cleanup, or frozen TASK-40 configuration modifications.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review collection, replay, checkpoint and selection contracts; write bounded failing configuration/behavior tests. 2. Implement strict independent output mode and compatible restart identity. 3. Validate owned checkpoint-only training records without per-evaluation files; keep full mode and selection on their persisted paths. 4. Embed and verify retained replay records in checkpoint state; reject cross-mode resume. 5. Verify paired real-solver results/file counts, failure and resume paths, plots and regressions; update documentation and review diff.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented TOML opt-in mode, in-memory validated training collection/replay, self-contained hashed checkpoint replay groups, strict cross-mode resume rejection, unchanged persisted selection/full modes, documentation and bounded real-solver tests. Focused paired fixture: full 10 training input + 14 training store files vs checkpoint_only 0 + 0; selection input/store counts 15/21 in both. Regression command: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MPLBACKEND=Agg PYTHONPATH=python /home/gridsan/hcairney/.conda/envs/channel-rans-dev/bin/python -m pytest -q tests/python/test_toml_training.py tests/python/test_debug_outputs.py tests/python/test_replay.py tests/python/test_checkpoint.py tests/python/test_training.py tests/python/test_selection.py tests/python/test_training_failures.py tests/python/test_training_evidence.py --maxfail=1: 293 passed (before final small test additions/refactor). Focused final run: 6 passed, 46 deselected; includes plots, tamper, numerical failure, periodic/final_only resume.

Final verification: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MPLBACKEND=Agg PYTHONPATH=python /home/gridsan/hcairney/.conda/envs/channel-rans-dev/bin/python -m pytest -q tests/python/test_toml_training.py tests/python/test_debug_outputs.py tests/python/test_replay.py tests/python/test_checkpoint.py tests/python/test_training.py tests/python/test_selection.py tests/python/test_training_failures.py tests/python/test_training_evidence.py tests/python/test_scripted.py tests/python/test_scripted_failures.py tests/python/test_record_storage_failures.py --maxfail=1: 371 passed. Following final test additions: same environment pytest -q tests/python/test_training_evidence.py tests/python/test_toml_training.py -k "training_evidence or checkpoint_only_configuration" --maxfail=1: 7 passed; git diff --check clean. Bounded paired fixture: 80 files full (training input 10/store 14, selection input 15/store 21, other 20) vs 56 checkpoint_only (training 0/0, selection 15/21, other 20); matching solver outcomes, selections, plot inputs, sampled batches and learner states. No TASK-40 1000-evaluation run or existing-run cleanup.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-14 14:46
---
Implementation authorized by user. Clarifications: training_evidence and save_debug_state remain independent; existing failure history/run_stop summary is sufficient; in checkpoint_only do not publish/log nonexistent training artifact paths.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented opt-in checkpoint-only training evidence for new TOML runs. Retained full selection evidence and independent debug setting; replay groups are validated inside checkpoints, with cross-mode resume blocked. Bounded real-solver fixtures and all three plots passed; 371 relevant regression tests passed and final focused tests passed (7).
<!-- SECTION:FINAL_SUMMARY:END -->
