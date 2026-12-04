---
id: TASK-38
title: Persist atomic boundary checkpoints and verify exact resume
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-13 05:33'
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
- [x] #1 Complete boundary state includes actor/critic weights and model definitions, both optimizer states/moments/steps, learner and work counters, completed boundary and next logical ID, replay groups/admission history/sampling state, exploration and all relevant RNG states, transforms/action map/schemas/dtypes, resolved settings, input/case/target hashes, software/build/thread settings, completed evidence references and unperturbed selection history/bookkeeping.
- [x] #2 Versioned JSON manifests and tensor-state files are verified by hashes before atomic same-filesystem publication. Load never mixes generations; interrupted publication preserves the previous usable checkpoint. Resume stays within the original run folder and validates referenced immutable evidence.
- [x] #3 Checkpoint cadence is configurable independently of performance checks. Initial, periodic and final checkpoints represent only fully successful boundaries, including any due selection work. Partial solves, optimizer work and failed selection/publication are not presented as resumable boundaries.
- [x] #4 In a fresh process under the documented CPU/float64, fixed-thread deterministic environment, restart exactly matches actions, next exploration draw, replay samples/IDs/cells/ages, and the next optimizer update and resulting model/optimizer state. Required software/build/execution-setting mismatches reject normal resume; no cross-platform equality claim or silently relaxed tolerance.
- [x] #5 Resume defaults to the latest fully published generation and permits explicit selection of an older one. Missing/corrupt files or evidence reject loading without silent fallback; unpublished temporary generations are ignored. Actor-only inference artifacts cannot be loaded as training checkpoints.
- [x] #6 Each resume creates a unique segment with checkpoint/parent provenance. Logical evaluation numbers continue from the checkpoint while segment-qualified execution/artifact identities avoid collisions. Old and interrupted evidence is preserved, and post-checkpoint work is clearly excluded from the resumed state/history branch.
- [x] #7 Resume can explicitly extend the total training-solve cap and change checkpoint cadence, with changes recorded. The cap must exceed the restored budget-used count. Post-checkpoint work does not consume the resumed budget; checkpoint at 200 plus seven discarded solves and total cap 512 permits 312 further training solves. Other experiment/replay/learning settings remain unchanged.
- [x] #8 Budget-used counters restore from the selected checkpoint. Separate actual-work reports retain discarded/interrupted work across segments and identify unavailable solver work; performance-check solves remain outside the training budget. Selection best/latest/history, work counters and cadence continue consistently without repeating already committed checks.
- [x] #9 Normal resume rejects incompatible model/features/action map, case/target/input identities and other non-permitted configuration changes. No transfer or silent model/optimizer/replay resets are supported; documentation distinguishes compatible resume from actor-only inference and separately identified changed experiments.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests cover full-state round trips and fresh-process exact continuation after replay warmup and nonzero optimizer state, for the supported update schedules.
- [x] #2 Failure tests cover interrupted publication, mixed generations, corrupt/missing payloads or evidence, partial boundary failures, environment/configuration incompatibility, and actor-only artifacts rejected as resume.
- [x] #3 Integration tests cover initial/periodic/final saves, selection continuation, default and explicit older-checkpoint resume, repeated resumes with collision-free segments, total-budget extension and separate discarded-work accounting.
- [x] #4 Document the checkpoint schema, original-folder limitation, fixed thread/environment settings, exact comparison rule, allowed overrides, retained-budget versus actual-work counts, and interrupted-work/segment semantics; record agreed decisions in the project decision record during implementation.
- [x] #5 Provide tested configuration and save/resume examples, including the 200-to-512 budget example, without claiming physical-model validation; preserve existing relevant regression tests and record commands/results in implementation notes.
- [x] #6 Acceptance criteria have objective evidence, the implementation plan matches delivered behavior, and no transfer, concurrency or unrelated source changes are bundled into this task.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve existing sequential collection, stop-on-failure rules, learning schedules and legacy unsupported configurations. Implement the approved restart contract without transfer or concurrency.
2. Add test-first full-state and live-versus-fresh-process exact continuation coverage using real replay/evidence and nonzero Adam state; support paired, multiple-pair, critic-first and zero schedules.
3. Store versioned JSON manifest plus tensor/basic-metadata state, reconstruct fresh owned models/optimizers/replay/exploration, and validate RNGs, completed solve/admission/update/selection state, immutable evidence and required CPU/software/build identity. Require thread environment variables=1, PyTorch intra/inter-op threads=1 and deterministic algorithms.
4. Verify/fsync temporary generations and referenced evidence, atomically rename the complete directory on the same filesystem, fsync publication, retain interrupted candidates and previous generations, and default to latest without corrupt-file fallback.
5. Enable explicit initial/periodic/final completed-boundary saves independently of selection cadence; add compatible same-original-folder latest or named-generation CLI resume.
6. Create unique UUID resume segments linked to selected checkpoint/parent, continue logical numbering with segment-qualified physical identities, preserve all earlier/interrupted evidence and exclude post-checkpoint work from restored state.
7. Permit only explicit total-cap extension and checkpoint-cadence overrides; restore retained counters/selection bookkeeping, separately report actual/discarded/interrupted work across all segments and unavailable work honestly.
8. Exercise corruption/mixed generations, failed publication/directory durability, partial optimizer/selection/solve failures, environment/configuration mismatch, inference/movable-artifact rejection, repeated segments, selection continuation and budget arithmetic.
9. Publish tested configuration/new/latest/older-resume examples and the 200-to-512 arithmetic example; update DECISIONS.md D21 and checkpoint/schema/user guides. Run relevant and complete Python regression suites, existing CTest checks, record objective evidence and finalize TASK-38 only.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Planning update approved by the user: storage/environment/restart decisions resolved; interrupted work after the selected checkpoint does not consume the resumed total budget. Transfer is excluded. Task remains To Do; no source implementation or verification performed.

Implemented opt-in same-run boundary generations, owned full-state reconstruction, deterministic CPU threads=1, SHA-256 validation/atomic directory publication, unique resume segments, explicit total-cap/cadence overrides, selection continuation and all-segment actual-work accounting. Legacy unsupported inputs remain unchanged. Test-first missing-API failure followed by 146 focused checkpoint/training/selection/failure checks passing. Fresh-process tests compare live uninterrupted next-step state exactly and run older-checkpoint continuation for paired, multiple-pair, critic-first and zero schedules. Final documentation/regressions and additional hardening are in progress.

Final verification (approved implementation completed):
- Environment: existing matched Release binding/runner from build/task34-check; /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python; PYTHONPATH=build/task34-check/package; TASK25_RUN_SOLVER=build/task34-check/run_solver; OMP_NUM_THREADS=MKL_NUM_THREADS=OPENBLAS_NUM_THREADS=1. Source package copied with cp python/channel_rans/*.py build/task34-check/package/channel_rans/.
- python -m pytest tests/python -q: 783 passed, one existing CUDA-driver warning; final run 593.30 s. Earlier 600-second command timeout had no reported failure and was superseded by the completed run with 1800-second allowance. CPU tensors only.
- Relevant regression command covering checkpoint/training/training_failures/selection/snapshots/models/replay/learner/scripted/scripted_failures/records/record_storage_failures: 443 passed, including all 48 checkpoint tests. Earlier focused training/selection/failure command: 146 passed before final coverage additions.
- ctest --test-dir build/task34-check --output-on-failure: 29/29 passed. git diff --check passed.
- Tested configs/checkpoint_integration.json dry-run, new cap9, latest resume --total-cap 12, and older boundary3 resume --total-cap 15 --checkpoint-interval 2. Results: retained/actual training9/9,12/12,15/24; older branch reports nine excluded attempts and retained/actual selection5/9. Original evidence preserved. Reports: /tmp/task38-{new,resume,older-resume}.json; generated evidence remains in ignored runs/task-38/.
- AC1/4 evidence: initial/final full-state round trips and live uninterrupted next-operation versus fresh-process exact actions/noise/replay IDs/cells/ages/admission steps/global RNG draws/next model and Adam states; fresh CLI older-resume versus uninterrupted full continuation for all four supported schedules. No tolerance relaxation.
- AC2/3/5 evidence: independent save/selection cadence, initial/periodic/final generations, temporary candidate ignored, corrupt/missing/mixed payload/manifest/evidence/history rejection, before-rename and directory-fsync failures retaining prior checkpoint, partial optimizer/selection/interrupted-solve exclusion, original-folder and actor-only rejection.
- AC6/7/8 evidence: repeated UUID segments, continued logical IDs, byte-for-byte preserved old evidence, explicit budget/cadence changes, exact returned-work accounting with restored offsets, selection continuation without duplicate completed checks, unavailable solver invocation reporting, direct 200-to-512 arithmetic permits312 further solves.
- AC9 evidence: rejection tests for model/features/action-map/case/target/initialization/numerical/replay/rates/reward/exploration/selection and unapproved operational changes; required environment/software/source/build/thread mismatch tests.
- Documentation/decisions: docs/task-38-checkpoints.md specifies storage, supported environment, exact equality, original-folder/inference distinction, overrides, segments/work and tested examples; DECISIONS.md D21 records agreed contracts. README.md, implementation_guide.md and legacy task36 guide link delivered behavior. No transfer, concurrency, physical-model validation claim or milestone closure; TASK-39 remains separate.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented opt-in atomic full-state boundary checkpoints and exact same-run resume, with strict environment/configuration/evidence checks, unique output segments, explicit total-cap/cadence overrides, selection continuation and separate actual/discarded work. Added tested configuration and schema/decision/user guides. Verified 48 checkpoint tests within 443 relevant and 783 complete Python checks, 29/29 CTest checks, and real new/latest/older-resume examples. All acceptance and done criteria satisfied; no transfer, concurrency, physical-validation claim or TASK-39 gate closure.
<!-- SECTION:FINAL_SUMMARY:END -->
