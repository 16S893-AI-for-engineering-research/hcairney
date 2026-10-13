---
id: TASK-65
title: Make per-evaluation debug-state output optional in training TOML
status: To Do
assignee: []
created_date: '2026-10-13 18:39'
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
- [ ] #1 TOML accepts optional [outputs] save_debug_state as a strict boolean; omission of the table or field resolves to true. Invalid types and unknown output fields are rejected through the normal validation path.
- [ ] #2 With save_debug_state=false, no per-evaluation *-replay.json or *-exploration.json files are written, including resumed-segment equivalents. With true or an omitted setting, existing debug output remains available. Suppression avoids writing the files rather than deleting them afterwards.
- [ ] #3 Resolved run metadata records the effective setting, and training history truthfully represents intentionally omitted debug state without referring to nonexistent files. Existing event ordering, update/failure evidence, and counters remain intact.
- [ ] #4 Both settings retain training and performance histories, input provenance, published evaluation records, selected actor weights and results, and complete resumable checkpoint state. No existing run files are deleted or rewritten.
- [ ] #5 Bounded same-seed tests show that toggling this output-only setting does not change sampled batches, learner updates, final model and optimizer state, replay or random-generator state, performance results, or solve accounting, excluding expected output metadata and path differences.
- [ ] #6 Final-only checkpoint publication and exact resume succeed with debug dumps disabled. Default output and existing checkpoint integrity checks remain supported; required missing or altered evidence is still rejected rather than weakening verification.
- [ ] #7 Documentation includes the new TOML field, its default, the exact omitted and retained files, its independence from checkpoint cadence, and warnings that editing TOML does not affect a running process and deleting checkpoint-referenced files can break resume.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused configuration, output, deterministic-equivalence, checkpoint/resume, and failure-path tests pass; commands and results are recorded in the task.
- [ ] #2 Relevant existing training, selection, and checkpoint regression tests pass, and the final diff has been checked for unintended scope changes.
- [ ] #3 A bounded fixture confirms reduced output and the absence of the two dump categories without campaign training or changes to the active run or frozen TASK-40 configurations.
- [ ] #4 User-facing documentation and implementation handoff clearly distinguish suppressing future debug writes from unsupported cleanup of existing runs.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Requested planning-only outline; recheck against current code before implementation. No source work is authorized yet.

1. Inspect TOML validation and resolved metadata, legacy training configuration paths, the two debug writes, history consumers, and checkpoint compatibility/evidence handling. Preserve defaults and existing checkpoint verification; keep existing-run cleanup outside scope.
2. Add failing focused tests for the optional strict boolean, default behaviour, disabled output, truthful history, and retained required artifacts using bounded fixtures.
3. Carry the resolved setting into training and run metadata. Gate only the standalone replay and exploration JSON exports; do not change random draws, replay admission, sampling, learner updates, or checkpoint state serialization.
4. Ensure history records intentional omission without dangling references. Verify checkpoint evidence collection handles absent optional dumps naturally without allowing missing required evidence or weakening hashes.
5. Add same-seed enabled/disabled comparisons and final-only save/exact-resume tests, including resumed output suppression and regression checks for default/legacy paths and failure handling.
6. Document the field, default, retained outputs, approximate observed savings, and running-job/checkpoint cleanup limitations. Do not alter frozen TASK-40 configs as part of this task.
7. Run focused and relevant regression suites, inspect the diff, and record commands, results, and bounded output-size evidence. Follow the finalization workflow only after implementation is separately authorized and verified.
<!-- SECTION:PLAN:END -->
