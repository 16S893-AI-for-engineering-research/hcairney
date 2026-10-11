---
id: TASK-31
title: Build configurable actor and local critic modules
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 04:43'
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
- [ ] #1 Actor and critic require explicit, independently selectable hidden-width lists and tanh/ReLU activations, reuse separate TASK-26 inference schemas with preserved column order, and process cell batches on CPU float64 without changing global dtype/device defaults. The actor returns one action per cell and the local critic one scalar per cell; invalid settings and incompatible inputs produce clear errors.
- [ ] #2 Hidden initialization follows the approved activation-specific rules: tanh uses Xavier-uniform gain 5/3; ReLU uses Kaiming-uniform fan_in with ReLU gain; all hidden biases are zero. The critic final layer is linear with Xavier-uniform gain 1 weights and zero bias. No recurrence, dropout, batch normalization or implicit feature scaling is introduced.
- [ ] #3 The actor reuses TASK-27 baseline-head initialization and physical action mapping, exposes raw z, pre-bound C_raw and executed C without detaching the gradient path, and produces constant C=0.4 for varied finite schema-valid batches. Baseline coefficients match scripted evaluation; existing bounds, nonfinite rejection and installed clipping-gradient conventions remain unchanged.
- [ ] #4 The critic concatenates its own schema-ordered observations followed by executed physical C, not raw actor output, and returns an unrestricted linear scalar prediction. Target/oracle information and automatic post-solve velocity profiles are excluded from inference inputs.
- [ ] #5 Focused artificial-loss fixtures demonstrate gradients through critic action inputs and the shared physical action map to the actor. Tests cover the accepted initially zero hidden gradients with the zero actor head, available output-head gradients, and restored hidden-layer gradients with controlled nonzero head weights for both supported activations. Finite differences are used away from clipping boundaries and ReLU corners.
- [ ] #6 Actor and critic initialize reproducibly using separate explicit generators/seeds. Construction does not change global random state; changing or consuming one initialization stream does not affect the other. Initialization settings and seed provenance are explicit and versioned.
- [ ] #7 Versioned model serialization records independent actor/critic architecture, activation and initialization settings, inference schemas, action-map identity, seed provenance and weights. Round-trip reconstruction preserves outputs and gradient paths on fixed fixtures without altering global random state; incompatible or unsupported metadata is rejected clearly. Full optimizer/replay/resume checkpoints remain deferred.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused tests pass for both activations, independently configured actor/critic models, schema order, batched shapes, CPU float64 enforcement, invalid inputs, initialization rules, baseline actions, critic input layout and artificial-loss gradient paths.
- [ ] #2 Reproducibility, independent random-stream/global-state checks and versioned serialization round-trip/rejection tests pass; verification records the interpreter and PyTorch version, commands and results.
- [ ] #3 Relevant existing Python tests pass, including TASK-26 schema and TASK-27 action-map/head tests; any solver-dependent tests use the matched build/runner. Diff checks pass and regressions are investigated rather than bypassed.
- [ ] #4 Component documentation and an executable small artificial-loss example explain explicit configuration, both initialization rules, critic linear output and physical action input, random-stream ownership, serialization and the initial actor hidden-gradient trade-off. During implementation, reconcile guide Section 6.1 and D15 with the exact approved gains and construction details.
- [ ] #5 Implementation notes map evidence to acceptance criteria and record delivered scope and deferred integration. No calibrated training settings, full training resume, physical validation or performance superiority claim is made; criteria remain unchecked until verified.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect current TASK-26 schema/configuration code, TASK-27 action-map/head helpers, existing model/toy fixtures and Python test conventions. Keep this approved scope; do not implement until separately authorized.
2. Add failing focused tests for explicit independent model configurations, tanh/ReLU initialization, schema order, batch/input contracts and baseline C=0.4 behavior. Specify a small versioned model-construction contract that reuses existing schema/action-map identities.
3. Implement the shared batched actor and local scalar critic with activation-specific hidden initialization, approved final-layer rules and separate initialization generators. Avoid global random-state/default changes, including randomness consumed by layer constructors.
4. Add artificial-loss gradient tests and implement only the necessary graph-preserving interfaces. Verify executed C is the critic action input, initial head/hidden gradient behavior and controlled restored hidden paths; use finite differences only away from nonsmooth points.
5. Add independent-stream/global-state tests and versioned serialization/reconstruction tests. Persist explicit construction metadata and weights; reject incompatible metadata. Keep full training checkpoints, exploration and learning out of scope.
6. Document usage with an executable small example; reconcile implementation_guide.md Section 6.1 and DECISIONS.md D15 with approved gain/mode, critic layout and reproducibility details during implementation, not this planning-only update.
7. Run focused and relevant existing Python tests plus diff checks; record exact commands, versions, results and limits. Read the task-finalization guide before checking criteria or closing the task against evidence.
<!-- SECTION:PLAN:END -->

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
