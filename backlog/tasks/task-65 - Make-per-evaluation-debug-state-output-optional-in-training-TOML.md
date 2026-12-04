---
id: TASK-65
title: Make per-evaluation debug-state output optional in training TOML
status: Done
assignee:
  - '@pi'
created_date: '2026-10-13 18:39'
updated_date: '2026-10-13 18:52'
labels:
  - implementation
dependencies: []
references:
  - python/channel_rans/training_config.py
  - python/channel_rans/train.py
  - python/channel_rans/checkpoint.py
  - python/channel_rans/replay.py
  - configs/task-40/task40-local-replay-cells-s1.toml
type: enhancement
ordinal: 65000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user noticed excessive saved output in the running TASK-40 job runs/task-40/task40-local-replay-cells-s1. Inspection at about 296 completed evaluations found approximately 293 MiB of full replay-buffer JSON dumps and 11 MiB of exploration-state JSON dumps, versus approximately 81 MiB of other files. The replay dumps repeatedly duplicate retained evaluation records and are not resumable checkpoints. Suppressing these two diagnostic categories would have avoided about 79% of saved bytes at that snapshot.

Agreed scope: an explicit [outputs] save_debug_state boolean, defaulting to true, that avoids writing these optional dumps when false. Preserve useful training evidence and the complete state needed for resume. Existing checkpoint manifests hash the diagnostic files when present, so deleting files from existing runs is not a safe substitute.

Out of scope: existing-run cleanup or migration, changing the active job or frozen TASK-40 configurations, trimming history or published evaluation records, altering checkpoint cadence, launching campaign training, and broad production-mode presets. The user has authorized task creation and a recorded implementation plan only; source implementation awaits separate authorization.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 TOML accepts optional [outputs] save_debug_state as a strict boolean; omission of the table or field resolves to true. Invalid types and unknown output fields are rejected through the normal validation path.
- [x] #2 With save_debug_state=false, no per-evaluation *-replay.json or *-exploration.json files are written, including resumed-segment equivalents. With true or an omitted setting, existing debug output remains available. Suppression avoids writing the files rather than deleting them afterwards.
- [x] #3 Resolved run metadata records the effective setting, and training history truthfully represents intentionally omitted debug state without referring to nonexistent files. Existing event ordering, update/failure evidence, and counters remain intact.
- [x] #4 Both settings retain training and performance histories, input provenance, published evaluation records, selected actor weights and results, and complete resumable checkpoint state. No existing run files are deleted or rewritten.
- [x] #5 Bounded same-seed tests show that toggling this output-only setting does not change sampled batches, learner updates, final model and optimizer state, replay or random-generator state, performance results, or solve accounting, excluding expected output metadata and path differences.
- [x] #6 Final-only checkpoint publication and exact resume succeed with debug dumps disabled. Default output and existing checkpoint integrity checks remain supported; required missing or altered evidence is still rejected rather than weakening verification.
- [x] #7 Documentation includes the new TOML field, its default, the exact omitted and retained files, its independence from checkpoint cadence, and warnings that editing TOML does not affect a running process and deleting checkpoint-referenced files can break resume.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused configuration, output, deterministic-equivalence, checkpoint/resume, and failure-path tests pass; commands and results are recorded in the task.
- [x] #2 Relevant existing training, selection, and checkpoint regression tests pass, and the final diff has been checked for unintended scope changes.
- [x] #3 A bounded fixture confirms reduced output and the absence of the two dump categories without campaign training or changes to the active run or frozen TASK-40 configurations.
- [x] #4 User-facing documentation and implementation handoff clearly distinguish suppressing future debug writes from unsupported cleanup of existing runs.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Recheck parser, training writes, history and checkpoint evidence handling; preserve legacy defaults and integrity checks.
2. Add and run failing output-option configuration tests, then implement strict resolution and output-only gating with truthful history and metadata.
3. Add bounded real-solver same-seed comparisons, final-only exact resume, retained-evidence integrity and failure-path tests.
4. Document omitted/retained files and limitations; run focused and relevant regression tests, measure bounded savings, review diff and finalize.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User authorized implementation and completion in this conversation; earlier planning-only restriction is superseded.

Implementation: resolved strict optional outputs.save_debug_state (default true); carried it into inspect/run/resolved metadata and dry-run. Gated only standalone replay/exploration exports, with null exploration_state in snapshot history when omitted. Checkpoint payload and evidence/hash validation are unchanged. Output setting is excluded from scientific compatibility, allowing future-write suppression on explicit compatible resume without rewriting earlier evidence. Legacy JSON defaults remain enabled and accept the optional strict top-level boolean. Documentation: docs/training-toml.md. Tests: tests/python/test_debug_outputs.py.

Verification environment: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python with OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1. System Python lacked pytest; switched to the documented project environment. Initial test-first run of test_debug_outputs.py plus test_toml_training.py: 4 intended resolution failures, 51 passes (existing TOML regressions passed).

Final focused command: $PY -m pytest tests/python/test_debug_outputs.py -q — 18 passed in 13.92s. Covers strict boolean/table validation and defaults, real-solver enabled/disabled output with forbidden-write guard, history event ordering and exact sample/update evidence, exact models/optimizers/replay arrays and generator state/global RNG/performance and work equality, final-only checkpoint and disabled resume extension, preserved original bytes, missing/altered required evidence rejection, retained diagnostic hash checks after switching output mode, and actor failure after successful critic updates.

Regression command: $PY -m pytest tests/python/test_toml_training.py tests/python/test_training.py tests/python/test_training_failures.py tests/python/test_selection.py tests/python/test_checkpoint.py tests/python/test_task39.py -q — 211 passed in 161.94s. Initial 120-second invocation timed out; repeated successfully with 300-second allowance. Both successful suites reported only the existing old NVIDIA-driver CUDA warning; tests use CPU.

Bounded fixture: three training solves, replay warmup 1, final-only save, performance checks enabled; enabled output 1,646,967 bytes versus disabled 1,314,787 bytes (332,180 bytes, about 20.2% less). This includes required evidence and full checkpoints, not just diagnostics. Disabled original and resumed segments have zero replay/exploration dumps. Five-boundary uninterrupted comparison exactly matches disabled resume model/optimizer/replay/RNG and training work; extension naturally retains one extra final performance check at boundary 3, explicitly accounted for in the test. Software equality is not physical validation.

Final review: git diff --check passed; inspected source/docs diff and new test file. No campaign training launched; all runs used pytest temporary folders. No active-run files or frozen TASK-40 configurations changed. Full unrelated test suite was not run. Existing source/environment compatibility checks still apply: this update does not promise cross-version resume. This feature suppresses future writes, never cleans up existing output.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added optional [outputs] save_debug_state boolean, default true. False skips only per-evaluation replay/exploration debug JSON writes, including resumed segments; metadata/history remain truthful and complete resumable state and evidence verification remain intact. Documented exact omissions/retained files, independent checkpoint cadence and running-process/cleanup warnings. Verified 18 focused tests and 211 relevant regressions; bounded real-solver fixture reduced saved bytes by about 20.2% with unchanged same-seed training state and exact resume. Active run and frozen TASK-40 configurations were not changed.
<!-- SECTION:FINAL_SUMMARY:END -->
