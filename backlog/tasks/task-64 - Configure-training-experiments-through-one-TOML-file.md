---
id: TASK-64
title: Configure training experiments through one TOML file
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-13 17:00'
updated_date: '2026-10-13 17:04'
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
- [ ] #1 A new experiment can be configured and launched using one TOML file through the existing training --config entry point, without authoring a separate experiment JSON or embedding target arrays, mesh coordinates, or hashes.
- [ ] #2 The TOML contract has a version and explicitly exposes run name/output, training budget, separate actor/critic observations and network settings, learning rates and update counts, exploration, replay, reward scope and applicable weighting, performance checks, checkpoints, and the three existing seed roles. All defaults and fixed generated rules are documented and visible in the resolved record.
- [ ] #3 The named Re550 setup reuses and validates existing target, mesh, physics, numerical settings, and saved initialization. Users need not reference task-numbered preparation outputs in ordinary experiment files. Missing or inconsistent inputs fail with actionable errors; no preparation solve, target regeneration, or modification of retained evidence occurs silently.
- [ ] #4 Configuration resolution rejects unknown keys, invalid types/values, conflicting or unsupported settings, and incompatible physical inputs before training. Relative paths are resolved against the TOML file directory.
- [ ] #5 Reward and checkpoint settings each have one user-facing definition. Performance-check enablement and cadence are explicit and do not depend on a descriptive name or designation. Supported combinations retain existing behavior without adding new training features.
- [ ] #6 New runs save the original submitted TOML, the fully resolved settings including defaults/generated rules, and physical-input identities/hashes sufficient to audit what was executed, while preserving existing evidence and overwrite safeguards.
- [ ] #7 TOML dry-run validates and prints a concise case/model/update/budget/performance-check/checkpoint/output summary, with detailed machine-readable inspection available. It states that performance-check solves are additional to the training cap and identifies unenforced limits. It performs no solves, random draws, sampling, optimizer updates, or run-output creation.
- [ ] #8 The first TOML example reproduces configs/checkpoint_integration.json and its companion experiment settings, including the original three seeds, 9 attempted training solves, selection interval 4, checkpoint interval 3, and learning settings; it does not substitute the illustrative 256-solve proposal.
- [ ] #9 Equivalent legacy JSON and TOML definitions resolve to matching scientific/training settings and produce equivalent deterministic training behavior. Existing JSON examples, scripted evaluation paths, failure handling, and supported update schedules remain supported.
- [ ] #10 TOML runs support existing same-run checkpoint/resume commands and restrictions, including explicit total-cap extension and checkpoint-cadence overrides, rejection of incompatible experiment/input changes, and preservation of prior evidence. Exact continuation is verified within the supported unchanged environment; old-source checkpoint compatibility is not claimed.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Automated tests cover TOML resolution, malformed/unknown/missing settings, path resolution, input mismatch/missing-input errors, generated records, and side-effect-free dry-run.
- [ ] #2 Deterministic JSON/TOML parity and uninterrupted-versus-resumed continuation checks pass; relevant experiment, training, scripted, selection, checkpoint, and failure regressions are run with commands/results recorded in the task.
- [ ] #3 A runnable commented TOML example and concise field/default guide explain common experiment changes, fixed Re550 scope, input prerequisites, dry-run/JSON inspection, resume commands, and legacy JSON support.
- [ ] #4 The example dry-run and a short training/resume smoke test are verified in a fresh output directory without overwriting retained evidence; outcomes and any environment limitations are recorded.
- [ ] #5 Final review confirms no unapproved training-method, physical-input, numerical-setting, seed-role, or restart-policy changes; implementation remains blocked until the user reviews this task.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Proposed implementation plan, recorded at the user's explicit request for review. Task remains To Do and unassigned; no implementation is authorized until review approval.

1. After approval, re-read the relevant loaders, checkpoint compatibility code, physical-input preparation, and tests. Establish the existing checkpoint example as the parity baseline. Inventory each field as an explicit experiment choice, a fixed rule, or generated evidence.
2. Define the versioned TOML contract and field-to-existing-setting mapping. Use Python 3.11 tomllib; retain three explicit seeds and file-relative paths. Document supported combinations and required choices. Keep the first example at the existing cap 9 / selection 4 / checkpoint 3 settings.
3. Work test-first: add failing contract and parity tests, then a single in-memory resolution step that expands TOML into the existing validated scientific/training settings. Preserve strict checks rather than writing temporary editable experiment JSON files. Generate schema labels, coordinate transforms, activation-dependent initialization, action-map constants, and identities without changing their current meanings.
4. Introduce the named fixed Re550 setup, resolving existing validated target, numerical, and initialization evidence without exposing historical task paths to ordinary users. Audit data availability/packaging and retain source provenance; do not copy restricted DNS data into version control, regenerate targets, or run baseline preparation implicitly. Provide actionable prerequisite errors.
5. Connect the resolved settings to TrainingRun and shared physical-input validation with minimal changes outside loading. Retain legacy JSON and scripted loading. Define reward/checkpoint controls once and map explicit performance checks independently of run labels, while preserving the current supported behavior and training loop.
6. Add submitted-TOML preservation, full resolved records, and input identities to original/resume evidence. Audit consumers of collection.paths, raw file hashes, inspect output, and checkpoint compatibility so generated in-memory settings do not weaken identity or overwrite checks.
7. Add readable TOML dry-run output and an explicit detailed JSON inspection option, retaining existing legacy machine-readable behavior. Summarize transformed features, update order, training-only budget, extra performance solves, checkpoint cadence, output path, and unenforced limits. Verify inspection is free of solve/RNG/output-writing side effects.
8. Verify same-run resume from new TOML runs, explicit budget/cadence overrides, incompatible-change rejection, exact continuation, and evidence retention. Preserve existing CLI restrictions; do not bypass source/environment checks to make older checkpoints load.
9. Publish the commented equivalent TOML example and concise usage/field/default guide. Run deterministic JSON/TOML parity, uninterrupted/resumed tests, relevant regressions, and a fresh-directory smoke test. Record commands and results; confirm that only configuration authoring/loading/reporting changed before requesting final review.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved implementation by asking to implement task 64.
<!-- SECTION:NOTES:END -->
