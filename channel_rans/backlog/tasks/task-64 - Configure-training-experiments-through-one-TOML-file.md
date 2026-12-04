---
id: TASK-64
title: Configure training experiments through one TOML file
status: Done
assignee:
  - '@pi'
created_date: '2026-10-13 17:00'
updated_date: '2026-10-13 17:21'
labels: []
dependencies: []
references:
  - configs/checkpoint_integration.json
  - configs/checkpoint_integration_experiment.json
  - python/channel_rans/train.py
  - python/channel_rans/experiment.py
  - python/channel_rans/scripted.py
  - python/channel_rans/checkpoint.py
  - scripts/prepare_scripted.py
documentation:
  - docs/task-38-checkpoints.md
  - docs/experiment-schema-v1.md
type: enhancement
ordinal: 64000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The current training examples require users to coordinate a run JSON file, a large experiment JSON file, and historical physical-input paths. Generated mesh and target data, hashes, repeated reward settings, and split checkpoint controls obscure the choices needed for a new experiment. The user approved a single editable TOML interface while explicitly requiring unchanged training functionality.

Agreed scope: retain the current Re550, 64-cell tanh mesh (stretching 2), solver settings, target, and fixed initial flow. Select these existing inputs through a named, versioned case (proposed name: re550-n64-a2-v1), rather than expose custom case bundle paths. Retain three explicit seeds with their existing roles. Keep the old JSON workflow supported. Generate an auditable resolved record and provide a readable dry-run summary.

Out of scope: new physical targets or cases, mesh/solver customization, changes to learning or numerical methods, seed derivation, configuration inheritance, experiment sweeps, and relaxed restart checks. Source changes may intentionally invalidate older checkpoints; cross-version resume compatibility is not promised.

REVIEW GATE: this task and its requested implementation plan are for user review only. Do not edit source, tests, examples, or documentation or start implementation until the user approves the task.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A new experiment can be configured and launched using one TOML file through the existing training --config entry point, without authoring a separate experiment JSON or embedding target arrays, mesh coordinates, or hashes.
- [x] #2 The TOML contract has a version and explicitly exposes run name/output, training budget, separate actor/critic observations and network settings, learning rates and update counts, exploration, replay, reward scope and applicable weighting, performance checks, checkpoints, and the three existing seed roles. All defaults and fixed generated rules are documented and visible in the resolved record.
- [x] #3 The named Re550 setup reuses and validates existing target, mesh, physics, numerical settings, and saved initialization. Users need not reference task-numbered preparation outputs in ordinary experiment files. Missing or inconsistent inputs fail with actionable errors; no preparation solve, target regeneration, or modification of retained evidence occurs silently.
- [x] #4 Configuration resolution rejects unknown keys, invalid types/values, conflicting or unsupported settings, and incompatible physical inputs before training. Relative paths are resolved against the TOML file directory.
- [x] #5 Reward and checkpoint settings each have one user-facing definition. Performance-check enablement and cadence are explicit and do not depend on a descriptive name or designation. Supported combinations retain existing behavior without adding new training features.
- [x] #6 New runs save the original submitted TOML, the fully resolved settings including defaults/generated rules, and physical-input identities/hashes sufficient to audit what was executed, while preserving existing evidence and overwrite safeguards.
- [x] #7 TOML dry-run validates and prints a concise case/model/update/budget/performance-check/checkpoint/output summary, with detailed machine-readable inspection available. It states that performance-check solves are additional to the training cap and identifies unenforced limits. It performs no solves, random draws, sampling, optimizer updates, or run-output creation.
- [x] #8 The first TOML example reproduces configs/checkpoint_integration.json and its companion experiment settings, including the original three seeds, 9 attempted training solves, selection interval 4, checkpoint interval 3, and learning settings; it does not substitute the illustrative 256-solve proposal.
- [x] #9 Equivalent legacy JSON and TOML definitions resolve to matching scientific/training settings and produce equivalent deterministic training behavior. Existing JSON examples, scripted evaluation paths, failure handling, and supported update schedules remain supported.
- [x] #10 TOML runs support existing same-run checkpoint/resume commands and restrictions, including explicit total-cap extension and checkpoint-cadence overrides, rejection of incompatible experiment/input changes, and preservation of prior evidence. Exact continuation is verified within the supported unchanged environment; old-source checkpoint compatibility is not claimed.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Automated tests cover TOML resolution, malformed/unknown/missing settings, path resolution, input mismatch/missing-input errors, generated records, and side-effect-free dry-run.
- [x] #2 Deterministic JSON/TOML parity and uninterrupted-versus-resumed continuation checks pass; relevant experiment, training, scripted, selection, checkpoint, and failure regressions are run with commands/results recorded in the task.
- [x] #3 A runnable commented TOML example and concise field/default guide explain common experiment changes, fixed Re550 scope, input prerequisites, dry-run/JSON inspection, resume commands, and legacy JSON support.
- [x] #4 The example dry-run and a short training/resume smoke test are verified in a fresh output directory without overwriting retained evidence; outcomes and any environment limitations are recorded.
- [x] #5 Final review confirms no unapproved training-method, physical-input, numerical-setting, seed-role, or restart-policy changes; implementation remains blocked until the user reviews this task.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Approved implementation plan:
1. Use the existing checkpoint example as the tested parity baseline (baseline training/experiment tests: 98 passed).
2. Add a strict version-1 TOML resolver with explicit required run/case/budget/seeds/performance/checkpoint choices and documented learning defaults. Pin existing case evidence by hash; reuse shared physical validation with an in-memory Experiment.
3. Feed resolved settings into TrainingRun without changing the training loop or legacy JSON loading. Preserve submitted TOML and full resolution in checkpoint-covered input evidence.
4. Add readable dry-run and --inspect-json, test malformed inputs and side effects, then deterministic JSON/TOML and resume parity.
5. Document the runnable 9/4/3 example and defaults; run relevant regressions and fresh-output smoke checks.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved implementation by asking to implement task 64.

Implemented strict version-1 single-file TOML loading, pinned named Re550 evidence, shared in-memory physical validation, unchanged legacy path, readable dry-run/JSON inspection, and submitted/resolved checkpoint-covered input records. Baseline: 98 training/experiment tests passed. Relevant regressions: 328 passed (training, experiment, scripted/failures, selection, checkpoint, critic schedule plus initial 25 TOML tests). Expanded TOML suite: 36 passed, including all enablement combinations, schedules, input errors, exact model/optimizer/replay numerical equality between JSON/TOML and boundary-6 resume, cap/cadence checks, evidence preservation and tamper rejection. CPU tests emit an existing CUDA-driver-too-old warning; no GPU execution required.

Verification commands (Python: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python; OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1):
- python -m pytest tests/python/test_training.py tests/python/test_experiment.py -q: baseline 98 passed.
- python -m pytest tests/python/test_toml_training.py tests/python/test_experiment.py tests/python/test_training.py tests/python/test_training_failures.py tests/python/test_scripted.py tests/python/test_scripted_failures.py tests/python/test_selection.py tests/python/test_checkpoint.py tests/python/test_critic_schedule.py -q: 328 passed in 166.48s (before 11 added TOML cases).
- python -m pytest tests/python/test_toml_training.py -q: final expanded suite 36 passed in 13.62s.
- python -m channel_rans.train --config configs/checkpoint_integration.toml --dry-run: correct 9/4/3 summary, unchanged seeds/model/update settings, no output creation.
- Fresh CLI smoke in /tmp/channel-rans-task64-lMyChn: copied single TOML with file-relative output=out; --dry-run left output absent; training completed 9 boundaries; --resume .../out --total-cap 10 --checkpoint-interval 1 completed 10 in segment-0001. Original submitted bytes verified. No retained runs overwritten.
- git diff --check: clean.
Environment: the editable checkout initially lacked an importable binding, so tests used a temporary source-package symlink to the existing build/task34-check binding; this test-only link is removed from the final working tree. Existing CPU CUDA-driver warning remains. Full project test suite was not run; the task-relevant suites above were run.
Acceptance evidence: AC1/8 CLI smoke and example/legacy equality; AC2 completed authoring/default/generated records plus docs/training-toml.md; AC3/4 pinned-input error cases, strict malformed cases, file-relative output checks and unchanged shared physical-validation regressions; AC5 all four control combinations with arbitrary run name and reward applicability tests; AC6 submitted/resolved evidence plus byte preservation and tamper rejection; AC7 guarded dry-run and RNG-state equality plus summary/JSON inspection; AC9 exact tensor/optimizer/replay-array equality and legacy regression suites; AC10 boundary-6-to-9 exact continuation, total-cap/cadence restrictions and incompatible-change rejection.
Final scope review: retained physical files and checkpoint policy code unchanged; no learning-loop, solver, numerical-setting, seed-role, target/preparation or source-compatibility bypass changes. User approval preceded implementation. Documentation and example reviewed against tested settings; standalone wheels without retained case evidence deliberately report prerequisites rather than silently preparing inputs.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added a strict versioned single-file TOML interface through training --config, with a pinned Re550 case, explicit independent controls/seeds, recorded defaults and resolved evidence, readable dry-run and detailed JSON inspection. Legacy JSON and training/restart methods remain unchanged. Verified 328 relevant regressions, 36 final TOML tests, exact JSON/TOML and checkpoint-continuation equality, and a fresh CLI 9-to-10-boundary training/resume smoke test. Added commented example and field/default/prerequisite/restart guide. CPU-only verification emitted the existing CUDA-driver warning; full project suite not run.
<!-- SECTION:FINAL_SUMMARY:END -->
