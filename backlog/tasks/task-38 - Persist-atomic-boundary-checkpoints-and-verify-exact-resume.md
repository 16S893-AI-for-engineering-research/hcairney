---
id: TASK-38
title: Persist atomic boundary checkpoints and verify exact resume
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-13 05:05'
labels: []
milestone: m-5
dependencies:
  - TASK-37
references:
  - implementation_guide.md
ordinal: 38000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Section 6.9.

Purpose: safely continue the whole training process from a fully committed evaluation boundary, preserving exploration, replay sampling and optimizer continuation. Actor-only exports are inference artifacts, not restart checkpoints. Future actions/updates are recomputed and compared in restart tests; they are not additional checkpoint payloads.

Agreed restart contract:
- Versioned JSON manifest plus tensor-state files, with file hashes. Verify a temporary generation before atomic publication on the same filesystem. Initially resume is supported only within the original run folder, referencing preserved immutable evaluation evidence; movable standalone checkpoints are out of scope.
- Retain CPU/float64. Explicitly fix and record thread settings and enable deterministic operations. Record software/build identities and reject required environment mismatches on normal resume. Require exact restart equality in the supported same environment; investigate failures rather than silently introducing tolerance. Cross-platform identity is not promised.
- Checkpoint cadence is configurable in completed training evaluations, independently of performance-check cadence. Save only after admission, scheduled learning and any due performance check succeed. Also save initial and final completed boundaries. No partial solve/update/selection boundary is resumable.
- Resume defaults to the latest fully published generation; an older generation may be selected explicitly. Missing/corrupt contents fail loudly, without silent fallback. In-progress temporary generations are not published checkpoints.
- Resume creates a new uniquely identified output segment, linked to its checkpoint and parent segment. Logical evaluation numbering continues from the checkpoint; segment-qualified artifact/attempt identities prevent collisions. Preserve all old and interrupted evidence without overwriting or deleting it.
- The requested training budget is a total cap, not an additional allowance. Explicit extension is supported and recorded; the resumed cap must exceed the restored budget-used count. Work after the selected checkpoint is excluded from restored training state and does not consume the resumed budget. Example: checkpoint at 200, seven later solves discarded, resume total cap 512 leaves 312 training solves.
- Keep actual-work reporting across segments separate from the retained-sequence budget. Include discarded/interrupted work and report unavailable work honestly. Performance-check solves remain separately counted and do not consume the training-solve budget.
- Resume may change explicitly permitted operational settings (total budget and checkpoint cadence), not model, features, target/case, replay or learning settings. Restore selection history/cadence and counters without duplicated completed checks. Restored randomness may reproduce work performed after the checkpoint; this is expected explicit continuation, not an automatic retry within a failed run.
- No transfer in resume and no transfer implementation in this task. Changed experiments require a separately identified experiment; reject mismatches rather than silently reusing weights, resetting optimizers or padding observations. Model-only inference remains clearly distinct.

Scope guard: preserve sequential execution, existing stop-on-failure rules, guide contracts and the milestone gate. No concurrency, in-flight solve recovery or physical-model validation claims. Decisions above supersede the original decision-needed blockers; exact thread values and format/API details are implementation details to document and verify.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Complete boundary state includes actor/critic weights and model definitions, both optimizer states/moments/steps, learner and work counters, completed boundary and next logical ID, replay groups/admission history/sampling state, exploration and all relevant RNG states, transforms/action map/schemas/dtypes, resolved settings, input/case/target hashes, software/build/thread settings, completed evidence references and unperturbed selection history/bookkeeping.
- [ ] #2 Versioned JSON manifests and tensor-state files are verified by hashes before atomic same-filesystem publication. Load never mixes generations; interrupted publication preserves the previous usable checkpoint. Resume stays within the original run folder and validates referenced immutable evidence.
- [ ] #3 Checkpoint cadence is configurable independently of performance checks. Initial, periodic and final checkpoints represent only fully successful boundaries, including any due selection work. Partial solves, optimizer work and failed selection/publication are not presented as resumable boundaries.
- [ ] #4 In a fresh process under the documented CPU/float64, fixed-thread deterministic environment, restart exactly matches actions, next exploration draw, replay samples/IDs/cells/ages, and the next optimizer update and resulting model/optimizer state. Required software/build/execution-setting mismatches reject normal resume; no cross-platform equality claim or silently relaxed tolerance.
- [ ] #5 Resume defaults to the latest fully published generation and permits explicit selection of an older one. Missing/corrupt files or evidence reject loading without silent fallback; unpublished temporary generations are ignored. Actor-only inference artifacts cannot be loaded as training checkpoints.
- [ ] #6 Each resume creates a unique segment with checkpoint/parent provenance. Logical evaluation numbers continue from the checkpoint while segment-qualified execution/artifact identities avoid collisions. Old and interrupted evidence is preserved, and post-checkpoint work is clearly excluded from the resumed state/history branch.
- [ ] #7 Resume can explicitly extend the total training-solve cap and change checkpoint cadence, with changes recorded. The cap must exceed the restored budget-used count. Post-checkpoint work does not consume the resumed budget; checkpoint at 200 plus seven discarded solves and total cap 512 permits 312 further training solves. Other experiment/replay/learning settings remain unchanged.
- [ ] #8 Budget-used counters restore from the selected checkpoint. Separate actual-work reports retain discarded/interrupted work across segments and identify unavailable solver work; performance-check solves remain outside the training budget. Selection best/latest/history, work counters and cadence continue consistently without repeating already committed checks.
- [ ] #9 Normal resume rejects incompatible model/features/action map, case/target/input identities and other non-permitted configuration changes. No transfer or silent model/optimizer/replay resets are supported; documentation distinguishes compatible resume from actor-only inference and separately identified changed experiments.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests cover full-state round trips and fresh-process exact continuation after replay warmup and nonzero optimizer state, for the supported update schedules.
- [ ] #2 Failure tests cover interrupted publication, mixed generations, corrupt/missing payloads or evidence, partial boundary failures, environment/configuration incompatibility, and actor-only artifacts rejected as resume.
- [ ] #3 Integration tests cover initial/periodic/final saves, selection continuation, default and explicit older-checkpoint resume, repeated resumes with collision-free segments, total-budget extension and separate discarded-work accounting.
- [ ] #4 Document the checkpoint schema, original-folder limitation, fixed thread/environment settings, exact comparison rule, allowed overrides, retained-budget versus actual-work counts, and interrupted-work/segment semantics; record agreed decisions in the project decision record during implementation.
- [ ] #5 Provide tested configuration and save/resume examples, including the 200-to-512 budget example, without claiming physical-model validation; preserve existing relevant regression tests and record commands/results in implementation notes.
- [ ] #6 Acceptance criteria have objective evidence, the implementation plan matches delivered behavior, and no transfer, concurrency or unrelated source changes are bundled into this task.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect current training, model reconstruction, replay/exploration restoration, evidence paths, audit and selection behavior and existing tests. Define the versioned state/manifest schema, segment layout, compatibility rules and permitted operational overrides without changing learning mechanics.
2. Add focused test-first coverage for full state round trips and next-step parity with populated replay and Adam state. Establish and document explicit CPU thread values/deterministic settings and required environment identity; use fresh-process tests and exact comparisons.
3. Implement checkpoint serialization/validation and learner/selection state restoration, reusing existing model/replay/exploration helpers. Save all state and immutable evidence/history references; validate into fresh owned objects before continuation. Adapt replay/evidence path assumptions for same-run segmented outputs.
4. Implement immutable checkpoint generations: temporary writes, flush/fsync, hash and structural verification, atomic manifest publication on the same filesystem and appropriate directory durability. Add interruption/corruption/mixed-generation tests. Never reinterpret partial work as a checkpoint.
5. Integrate explicit checkpoint configuration and initial/periodic/final save points after all due boundary work. Preserve stop-on-failure rules and separate performance-check cadence; support normal resume through the CLI with latest or explicit generation selection and no silent fallback.
6. Create a unique output segment on each resume, linking parent/checkpoint identities and qualifying physical execution/artifact names separately from logical evaluation IDs. Preserve prior evidence and distinguish retained training history from discarded work, including resume from an older checkpoint and repeated resumes.
7. Restore retained-sequence budget counters and support recorded total-cap extension and cadence overrides only. Maintain separate actual-work summaries across segments, including interrupted/discarded costs and unavailable work; restore selection state/cadence without duplicate committed checks.
8. Run fresh-process uninterrupted-versus-resumed integration tests for actions, noise, replay sampling and next optimizer state; exercise supported schedules, selection, failure handling, collisions, budget extension and compatibility rejection. Investigate any equality failure before proposing a contract change.
9. Update decision records and focused user documentation/configuration examples with agreed storage, environment, budget and segment contracts and the inference-versus-resume distinction. Run relevant regression checks and record verification evidence; task finalization follows only after implementation. No source edits are authorized by this planning update.

Implementation details after inspection: keep legacy unsupported configurations working unchanged. Enable checkpoints explicitly with checkpoint="enabled", resume="same_run" and resolved experiment checkpoint.directory="checkpoints" plus a positive interval. Store each immutable generation as manifest.json + state.pt under the original run; atomic directory rename is publication. New runs keep their existing root evidence layout; resumed runs use unique segments. Restore replay using existing checked absolute evidence paths. Fix PyTorch intra/inter-op threads to 1 and deterministic algorithms; record CPU/platform/source/build identity. Resume CLI selects latest or a named generation and permits only explicit total-cap/cadence overrides.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning update approved by the user: storage/environment/restart decisions resolved; interrupted work after the selected checkpoint does not consume the resumed total budget. Transfer is excluded. Task remains To Do; no source implementation or verification performed.

Implemented opt-in same-run boundary generations, owned full-state reconstruction, deterministic CPU threads=1, SHA-256 validation/atomic directory publication, unique resume segments, explicit total-cap/cadence overrides, selection continuation and all-segment actual-work accounting. Legacy unsupported inputs remain unchanged. Test-first missing-API failure followed by 146 focused checkpoint/training/selection/failure checks passing. Fresh-process tests compare live uninterrupted next-step state exactly and run older-checkpoint continuation for paired, multiple-pair, critic-first and zero schedules. Final documentation/regressions and additional hardening are in progress.
<!-- SECTION:NOTES:END -->
