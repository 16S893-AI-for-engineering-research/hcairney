---
id: TASK-31
title: Build configurable actor and local critic modules
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 04:50'
labels: []
milestone: m-5
dependencies:
  - TASK-27
  - TASK-6
references:
  - implementation_guide.md
ordinal: 31000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.1; 6.3; DECISIONS.md D15.

Build small stateless, shared batched actor and local critic modules while preserving separate inference schemas and gradients through physical actions.

Approved construction choices: actor and critic independently select explicit hidden-width lists and either tanh or ReLU; [64, 64] is the provisional starting example, not an implicit production default. Tanh hidden layers use Xavier-uniform weights with gain 5/3. ReLU hidden layers use Kaiming-uniform weights with fan_in and ReLU gain. Hidden biases are zero. The critic has a linear scalar output with Xavier-uniform gain 1 weights and zero bias. The actor final head retains TASK-27 zero weights and bias kappa=0.4. Critic inputs concatenate its own schema-ordered observations followed by executed physical C.

Use separate actor/critic initialization generators and explicit seeds without changing global random state. Save versioned architecture, activation, initialization settings, inference schemas, action-map identifier and weights sufficient to reconstruct the same model. Supporting ReLU explicitly supersedes the earlier smooth-only preference. These approved construction choices are provisional; final calibrated settings belong to TASK-35.

Scope guard: reuse TASK-26 schemas and TASK-27 action map/head helper; CPU double precision, stateless inference and no hidden input scaling. No learner, optimizer, replay, parameter exploration, solver lifecycle or full training-checkpoint implementation in this task. Focused software tests do not establish physical-model validity.

All pre-implementation design choices discussed with the user are approved. No source implementation is authorized by this planning update.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Actor and critic require explicit, independently selectable hidden-width lists and tanh/ReLU activations, reuse separate TASK-26 inference schemas with preserved column order, and process cell batches on CPU float64 without changing global dtype/device defaults. The actor returns one action per cell and the local critic one scalar per cell; invalid settings and incompatible inputs produce clear errors.
- [x] #2 Hidden initialization follows the approved activation-specific rules: tanh uses Xavier-uniform gain 5/3; ReLU uses Kaiming-uniform fan_in with ReLU gain; all hidden biases are zero. The critic final layer is linear with Xavier-uniform gain 1 weights and zero bias. No recurrence, dropout, batch normalization or implicit feature scaling is introduced.
- [x] #3 The actor reuses TASK-27 baseline-head initialization and physical action mapping, exposes raw z, pre-bound C_raw and executed C without detaching the gradient path, and produces constant C=0.4 for varied finite schema-valid batches. Baseline coefficients match scripted evaluation; existing bounds, nonfinite rejection and installed clipping-gradient conventions remain unchanged.
- [x] #4 The critic concatenates its own schema-ordered observations followed by executed physical C, not raw actor output, and returns an unrestricted linear scalar prediction. Target/oracle information and automatic post-solve velocity profiles are excluded from inference inputs.
- [x] #5 Focused artificial-loss fixtures demonstrate gradients through critic action inputs and the shared physical action map to the actor. Tests cover the accepted initially zero hidden gradients with the zero actor head, available output-head gradients, and restored hidden-layer gradients with controlled nonzero head weights for both supported activations. Finite differences are used away from clipping boundaries and ReLU corners.
- [x] #6 Actor and critic initialize reproducibly using separate explicit generators/seeds. Construction does not change global random state; changing or consuming one initialization stream does not affect the other. Initialization settings and seed provenance are explicit and versioned.
- [x] #7 Versioned model serialization records independent actor/critic architecture, activation and initialization settings, inference schemas, action-map identity, seed provenance and weights. Round-trip reconstruction preserves outputs and gradient paths on fixed fixtures without altering global random state; incompatible or unsupported metadata is rejected clearly. Full optimizer/replay/resume checkpoints remain deferred.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused tests pass for both activations, independently configured actor/critic models, schema order, batched shapes, CPU float64 enforcement, invalid inputs, initialization rules, baseline actions, critic input layout and artificial-loss gradient paths.
- [x] #2 Reproducibility, independent random-stream/global-state checks and versioned serialization round-trip/rejection tests pass; verification records the interpreter and PyTorch version, commands and results.
- [x] #3 Relevant existing Python tests pass, including TASK-26 schema and TASK-27 action-map/head tests; any solver-dependent tests use the matched build/runner. Diff checks pass and regressions are investigated rather than bypassed.
- [x] #4 Component documentation and an executable small artificial-loss example explain explicit configuration, both initialization rules, critic linear output and physical action input, random-stream ownership, serialization and the initial actor hidden-gradient trade-off. During implementation, reconcile guide Section 6.1 and D15 with the exact approved gains and construction details.
- [x] #5 Implementation notes map evidence to acceptance criteria and record delivered scope and deferred integration. No calibrated training settings, full training resume, physical validation or performance superiority claim is made; criteria remain unchecked until verified.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add focused tests and implement explicit Actor/LocalCritic constructors using TASK-26 coordinate schemas and TASK-27 action mapping; local seed-owned generators and randomness-free Linear allocation.
2. Verify approved tanh/ReLU initialization, strict CPU float64 batches, schema order and baseline actions. Align experiment network choices with approved activations.
3. Test artificial-loss gradients and finite differences, initial blocked hidden gradients and controlled restored paths.
4. Add strict versioned model-pair metadata/weight serialization and reconstruction, independent-stream and global-state tests.
5. Document component and runnable artificial-loss example; reconcile Section 6.1 and D15 without overwriting existing edits.
6. Run focused and existing Python regression with matched extension/runner, record environment and evidence, then finalize against verified criteria.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Baseline TASK-26/27 tests: 113 passed. Initial model test failed as intended for missing channel_rans.models. Implemented explicit Actor/LocalCritic, activation-specific initialization, local seed-owned CPU generators with randomness-free Linear allocation, physical-action interfaces and versioned model records. Expanded fixtures cover initialization, contracts, critic layout, gradient paths, independent streams and reconstruction. Corrected a test fixture that supplied valid two-column critic observations while expecting rejection.

User authorized implementation in this conversation. Delivered models.py, model serialization helpers, approved experiment activation/initialization validation, focused tests, docs/task-31-models.md and python/examples/artificial_model_loss.py; reconciled Section 6.1 and D15 while preserving prior edits.
Evidence mapping: AC1 explicit independent settings/schema order/CPU-double/input errors and default-state tests; AC2 exact seeded initializer comparisons and layer/output fixtures; AC3 all coordinate schemas baseline, scripted C parity and existing clipping/nonfinite tests; AC4 hand-computed critic layout/unrestricted output and schema leakage rejection; AC5 artificial-loss initial head/zero-hidden and restored-hidden gradients plus central differences for both activations (step 1e-6, tolerance 1e-9 away from corners); AC6 reproducibility, independent constructions and unchanged global RNG/defaults; AC7 mixed/independent construction metadata, save/load exact outputs/gradients, storage ownership and malformed-record rejection.
Final environment: build/task-4-dev-venv/bin/python, Python 3.11.15 (conda-forge/GCC 14.3.0), torch 2.14.1+cu130. PYTHONPATH=python $PY -m pytest tests/python/test_models.py tests/python/test_actions.py tests/python/test_experiment.py -q: 169 passed. Full tests staged current Python sources with build/python/cp311-cp311-linux_x86_64/Release extension and TASK25_RUN_SOLVER=$PWD/build/task29-release/run_solver: 374 passed, no skips. Existing old-CUDA-driver warning only; all component tensors are CPU. Artificial example ran successfully (baseline .4, head bias gradient .9, restored hidden gradient norm .005506, output/gradient round-trip). git diff --check passed. Exact commands and environment troubleshooting recorded in docs/task-31-models.md.
An initial default interpreter lacked pytest; a TASK-5 editable environment resolved source rather than staged extension and failed full-suite collection. Switched to the documented TASK-4 dev interpreter with matched Release artifacts; all tests passed without skips.
Deferred: optimizers, learner, replay, exploration, solver lifecycle, full training/resume/atomic checkpoints and TASK-35 calibration. No physical validation or performance superiority claim; C++ unchanged.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-11 04:36
---
User approved supporting both tanh and ReLU with activation-specific initialization. Guide Section 6.1 and D15 updated to record the provisional design. No network implementation requested or performed; task remains To Do. Exact construction details are still to be pinned down.
---

author: @pi
created: 2026-10-11 04:38
---
User approved all remaining construction recommendations: tanh Xavier-uniform gain 5/3; ReLU Kaiming-uniform fan_in/ReLU gain; agreed biases and final heads; independent explicit configurations and initialization streams; physical C appended after critic observations; versioned reconstruction metadata. Updated description, acceptance criteria, Definition of Done and implementation plan only. Task remains To Do; no source edits or implementation authorized yet.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented explicit independent CPU float64 actor/local critic modules with approved tanh/ReLU initialization, TASK-27 baseline physical actions, separate seed-owned initialization streams and strict versioned reconstruction. Added software gradient/serialization tests, runnable artificial-loss example and documentation; reconciled guide/D15. Verified 169 focused and 374 full Python tests, executable example and clean diff checks. Training integration, calibration, full resume and physical validation remain deferred.
<!-- SECTION:FINAL_SUMMARY:END -->
