---
id: TASK-65
title: Make per-evaluation debug-state output optional in training TOML
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-13 18:39'
updated_date: '2026-10-13 18:41'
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
1. Recheck parser, training writes, history and checkpoint evidence handling; preserve legacy defaults and integrity checks.
2. Add and run failing output-option configuration tests, then implement strict resolution and output-only gating with truthful history and metadata.
3. Add bounded real-solver same-seed comparisons, final-only exact resume, retained-evidence integrity and failure-path tests.
4. Document omitted/retained files and limitations; run focused and relevant regression tests, measure bounded savings, review diff and finalize.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User authorized implementation and completion in this conversation; earlier planning-only restriction is superseded.
<!-- SECTION:NOTES:END -->
