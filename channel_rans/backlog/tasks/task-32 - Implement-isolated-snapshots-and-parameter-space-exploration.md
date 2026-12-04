---
id: TASK-32
title: Implement isolated snapshots and parameter-space exploration
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-11 05:36'
labels: []
milestone: m-5
dependencies:
  - TASK-31
  - TASK-28
references:
  - implementation_guide.md
ordinal: 32000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Section 6.2; DECISIONS.md, D15.

An evaluation owns a frozen base actor (the live policy before exploration) and a separate frozen behavior actor (the policy actually executed after parameter noise). Both remain unchanged when the live learner changes.

Agreed design:
- Use one persistent, dedicated seeded CPU exploration generator. At each exploration snapshot, draw independent standard Gaussian noise for all trainable actor weights and biases in sorted named-parameter order, then apply behavior = base + sigma * noise. Every exploration snapshot consumes the same complete draw regardless of sigma, including sigma=0. Ordinary unperturbed checks use the base snapshot without consuming exploration draws.
- Require an explicit finite, nonnegative scalar sigma; do not introduce a production default. TASK-35 owns calibration and freezing of the production value, which does not block implementation of TASK-32.
- Base and behavior independently own parameters, buffers, observation transforms and action-map definitions. Use a private-model, inference-only wrapper with gradients disabled and detached, independently owned logging outputs.
- Save a versioned actor-only evaluation-policy artifact containing both base and behavior state dictionaries plus reconstruction metadata. It identifies and reconstructs the evaluated closure; it is not a training-resume checkpoint and contains no critic, optimizer or replay state. Use file-byte SHA-256 references consistent with EvidenceStore.
- Include dedicated-generator state export/restore for later checkpoint integration, artifact saving/loading, paired output generation and a focused EvidenceStore round-trip test.

Scope guard: no per-call action noise, selected-layer or adaptive noise, automatic backoff, redraw-until-success, live-weight perturb-and-restore, or behavior optimization. Do not implement replay, full training-loop integration (TASK-36), reconverged policy selection (TASK-37), full resume checkpoints (TASK-38), or flow-dependent solver integration (TASK-44). Preserve the guide contracts and milestone gate; software tests are not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Base and behavior snapshots independently own parameters, buffers, observation transforms and action-map definitions, with no mutable sharing with the live learner or each other. An inference-only interface keeps models private, disables parameter gradients and returns detached, independently owned logging outputs; live learner mutation cannot change either snapshot.
- [x] #2 A persistent dedicated seeded CPU generator perturbs only all trainable actor weights and biases with sigma times independent standard Gaussian noise, in sorted named-parameter order. Sigma is explicitly supplied, finite and nonnegative; buffers, transforms, bounds, critic and optimizer remain untouched, and global random state is unchanged.
- [x] #3 Every exploration snapshot consumes one complete draw even when sigma=0, using identical ordering and draw shapes as the nonzero case. Tests prove zero-noise output parity and identical subsequent generator state for zero/nonzero scales from the same starting state. Unperturbed base-policy checks consume no exploration draws.
- [x] #4 One frozen behavior function is reused across cell batches and all realizations of an evaluation, without inference-time resampling, action noise or updates. Tests prove repeated-call and split-batch consistency, reuse across realization calls, seeded sequence reproducibility and exact continuation after generator state export/restore.
- [x] #5 A versioned actor-only artifact stores actual base and behavior parameters/buffers, architecture, frozen transforms/action map, sorted parameter names/shapes/dtype schema, base version, evaluation/behavior/exploration IDs, seed provenance and noise scale/rule. Strict loading reconstructs both actors without redrawing noise; file-byte SHA-256 references identify artifacts, and malformed/incompatible or nonfinite content is rejected.
- [x] #6 Base and behavior are evaluated on identical observations with identical frozen transforms. Owned raw behavior, executed behavior and base physical-action outputs are suitable for existing evaluation records. Artifact save/load and EvidenceStore publication/reload tests prove preservation of the policy reference/hash, exploration metadata and paired outputs.
- [x] #7 Implementation documentation records the agreed draw-consumption rule, snapshot/artifact interface, persistence format and calibration boundary: TASK-32 implements explicit sigma, while TASK-35 calibrates it. It explains that same-observation comparisons are not reconverged base-policy performance and actor-only artifacts are not training checkpoints.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused snapshot/exploration tests pass and cover storage isolation, live mutation, buffers/transforms, zero-noise parity and draw consumption, global RNG isolation, shared inference, seeded reproducibility and generator-state continuation; test commands and results are recorded.
- [x] #2 Artifact reconstruction and EvidenceStore round-trip tests pass, including invalid scale, incompatible schema/weights, nonfinite content and corrupted artifact rejection; relevant existing model, action, experiment and record tests pass without regression.
- [x] #3 Documentation and relevant decision notes describe the approved design and TASK-35 calibration ownership, with no silent production sigma default or claim of physical validation.
- [x] #4 The implementation plan reflects the delivered scope and implementation notes list evidence and limitations; no full learner loop, replay, policy-selection or training-checkpoint work is included.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Confirm existing Actor, coordinate schemas, PhysicalActionMap and EvidenceStore interfaces; define the actor-only artifact schema and snapshot API without changing the established physical-action or evaluation contracts.
2. Add focused tests for independent base/behavior ownership, transform and buffer isolation, inference-only outputs, zero-noise parity and live-learner mutation isolation; implement production snapshot creation (suggested module: python/channel_rans/snapshots.py), leaving the private spike as test-only evidence.
3. Add tests and implement the dedicated CPU exploration stream (suggested module: python/channel_rans/exploration.py): explicit sigma validation, sorted trainable weight/bias draws, full draw consumption at sigma=0, no global RNG effects, and state export/restore. Verify the same subsequent stream position for zero/nonzero scales and exact continuation after restoration.
4. Add paired base/behavior inference with identical observations and frozen transforms. Test repeated calls, split cell batches and reuse across realization calls without resampling or mutation; return owned outputs suitable for raw_actions, executed_actions and base_actions.
5. Implement strict actor-only artifact creation/save/load with both actual state dictionaries and versioned reconstruction/exploration metadata. Record explicit names/shapes/order and IDs; use file-byte SHA-256 references. Test exact output reconstruction without noise regeneration and reject malformed, incompatible or nonfinite artifacts.
6. Exercise artifact publication/reload through EvidenceStore using focused evaluation fixtures, proving that hashes, exploration metadata and same-observation paired outputs survive persistence. Keep full collection/training wiring for TASK-36 and full RNG checkpoint orchestration for TASK-38.
7. Run the focused tests and relevant existing Python regressions. Document the API, persistence format, sigma=0 rule, unperturbed-check behavior and distinction between evaluation-policy artifacts and resume checkpoints; update relevant decision notes during implementation to place production sigma calibration in TASK-35. Record test commands/results and software-evidence limitations before requesting completion review.

Implementation follows the approved seven steps. Use FrozenActor / EvaluationPolicy plus ExplorationStream, with strict actor-only tensor records and file-byte references; test with build/task-4-dev-venv/bin/python. Persistent registered CPU float64 buffers are reconstructed from an explicit buffer schema; unsupported actor subclasses are rejected.

Delivered buffer handling also preserves nonpersistent registered live buffers in the actor-only artifact, restoring them as persistent evaluation state; all inference buffers require finite CPU float64. Full existing Python suite additionally exercised using a temporary source-package copy and the existing compiled binding.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented python/channel_rans/snapshots.py (FrozenActor, EvaluationPolicy, paired owned outputs, strict actor-only artifacts) and exploration.py (persistent dedicated CPU generator, explicit sigma, sorted complete draws including sigma=0, owned export/restore). Added 27 focused tests in tests/python/test_snapshots.py and docs/task-32-snapshots.md; updated D15 and guide Section 6.2.
Evidence: baseline relevant suite 238 passed. Final command: PYTHONPATH=python build/task-4-dev-venv/bin/python -m pytest tests/python/test_snapshots.py tests/python/test_models.py tests/python/test_actions.py tests/python/test_experiment.py tests/python/test_records.py tests/python/test_record_storage_failures.py -q -> 265 passed. Full suite: copy python/channel_rans into a temporary package, add build/task31-check/package/channel_rans/_channel_rans*.so, then PYTHONPATH=<temporary package> TASK25_RUN_SOLVER=$PWD/build/task29-release/run_solver build/task-4-dev-venv/bin/python -m pytest tests/python -q -> 401 passed. git diff --check passed. Existing CUDA driver warning only; tests use CPU. System Python lacked Torch; established development interpreter used.
AC evidence: ownership/live mutation/transform/buffer/output tests prove #1; independent sorted Gaussian expectation and invalid-scale/global RNG checks prove #2; zero/nonzero stream state equality and base inference checks prove #3; split-batch/repeated realization calls, seeded sequences and exact restore prove #4; strict reconstruction/malformed schema, shape, dtype, nonfinite, buffer and corruption tests prove #5; EvidenceStore publication/reload preserves references, exploration metadata and exact paired outputs for #6; API/format/calibration/limitations documentation and D15/guide updates satisfy #7.
Limitations: standard stateless Actor only; finite CPU float64 buffers, including nonpersistent buffers serialized as persistent evaluation state. Cross-version generator reproducibility is not promised. Extreme finite sigma producing nonfinite state raises after consuming the draw, with no retry. TASK-35 owns production sigma calibration. Actor artifacts are not resume checkpoints; same-observation base output is not reconverged performance. No learner loop, replay, selection, full checkpoints or flow-dependent solver integration added. Software evidence is not physical-model validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented independently owned frozen base/behavior inference, explicit parameter-space exploration with full zero-scale draw consumption and generator continuation, strict versioned actor-only artifacts with file-byte SHA-256 references, and paired-output EvidenceStore round trips. Added API/design documentation and calibration boundaries. Verified 27 focused snapshot tests, 265 relevant regression tests, and 401 full Python-suite tests; git diff --check passed. Production noise calibration remains TASK-35; no physical-validation claim or later lifecycle work included.
<!-- SECTION:FINAL_SUMMARY:END -->
