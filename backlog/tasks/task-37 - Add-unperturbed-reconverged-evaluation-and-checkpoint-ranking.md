---
id: TASK-37
title: Add unperturbed reconverged evaluation and checkpoint ranking
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-13 03:32'
labels: []
milestone: m-5
dependencies:
  - TASK-35
references:
  - implementation_guide.md
ordinal: 37000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 1.4; 6.6; 6.8; actor-artifact/checkpoint boundary in Section 6.9.

Purpose: add operational noise-free policy evaluation, best-policy selection and a complete performance history to the existing training loop. Exploring behavior rewards and base-actor outputs on behavior-produced flows are not deployed-policy performance. A separate fresh steady solve under a frozen unperturbed actor measures that performance. Select with common training-case E_volume independently of training reward and replay weights.

User-approved rules:
- Cadence is an explicit configurable positive interval in completed training evaluations, after their associated learner updates, not actor optimizer steps. Evaluate the initial actor at boundary 0 and the final actor on normal completion. Reuse a scheduled result at the same final boundary rather than solve twice. Initial, periodic and final evaluations are all eligible for selection.
- No separate run-level selection-evaluation budget or cap. Selection solves do not consume the training collection cap. Existing per-solve convergence/work limits remain in force. Report selection attempts/work separately and combined total cost, including failures and unavailable work.
- Any valid strictly smaller E_volume replaces the best; an exactly equal score also replaces it, keeping the later actor. No tolerance or secondary metric influences ranking.
- Any selection failure stops training with a clear error and retained diagnostics, without promotion, retries or recovery. Final evaluation is required on normal completion only; do not launch it after training/evaluation/storage failure or interruption.
- Selection is measurement only: no exploration draws, replay admission/sampling or optimizer work.
- Preserve every scheduled evaluation result, not merely improvements, so both actual performance changes and best-so-far performance are inspectable. Keep latest evaluated policy and best evaluated policy distinct.
- Save actual evaluated actor weights, feature transformations, action map and compatibility/provenance metadata sufficient for safe reload and potential use as the starting policy of a future fresh training run. These actor-only artifacts are not resumable checkpoints. Fresh-run initialization/loading and full consistent checkpoints/exact resume belong to TASK-38; fresh-run replay, optimizers, counters and RNG streams are not restored from an actor-only artifact.

Scope: initial unforced coordinate-only training case using the existing shared evaluation/scoring path, target and saved unforced C=kappa baseline. No held-out data enters selection. Flow-dependent callbacks and forcing ensembles remain later-task work. Operational cadence is not inherited from TASK-35's offline every-16 calibration diagnostics; later compared configurations use a common declared cadence. Study sizes, training budgets and seed counts remain later study-design decisions, not blockers to this capability.

Dependency gate: TASK-35 must finish freezing initial learner/exploration settings before implementation begins. Preserve fixed solver, physical-fit and failure contracts. Tests establish software behavior, not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An explicitly configured positive cadence schedules checks every N completed training evaluations after associated learner updates. Boundary-0 and normal-completion final actors are always evaluated and eligible for selection; a scheduled check at the same final boundary is reused without a duplicate solve. Cadence is not measured in actor steps or inherited silently from calibration.
- [ ] #2 Each check freezes and persists the actual unperturbed actor, resets a fresh solver to the saved unforced C=kappa baseline, reconverges on the training case and reports E_volume, E_cells, E_volume_abs, E_cells_abs, stress diagnostics, bulk error, coefficient/action saturation and success/failure evidence through the shared physical evaluation/scoring path.
- [ ] #3 Only finite valid reconverged training-case E_volume selects the best policy, independently of training reward/replay weights. Any strictly smaller score replaces the best; exact equality keeps the later actor. Initial and final checks use the same rule. No tolerance, secondary metric or held-out dataset affects selection.
- [ ] #4 No separate run-level selection cap is imposed and selection solves do not consume the training collection cap. Existing per-solve limits remain enforced. Selection and training attempts/work, failed attempts and unavailable work are reported separately, with combined totals that do not fabricate missing work as zero.
- [ ] #5 Any invalid, failed or incomplete selection evaluation, or evaluation/artifact/history persistence failure, stops training with a clear error and available diagnostics. No invalid result promotes a policy, no successful-only fallback or retry occurs, and no final evaluation is launched after failure/interruption. Preserve prior best policy and prior history without presenting them as successful run completion.
- [ ] #6 Selection checks do not draw exploration noise, admit or sample replay, step optimizers, modify live actor/critic parameters or advance training counters. Behavior-flow base outputs remain separately labelled and cannot substitute for reconverged performance.
- [ ] #7 An append-only machine-readable performance history retains every scheduled initial/periodic/final evaluation, including non-improvements and failures/incomplete checks where recording is possible. Records identify completed training boundary, actor version/artifact hash, phase, metrics or explicit unavailability, status/reason, solver work and promotion outcome. Best-so-far and latest evaluated references remain distinct and performance regressions are visible.
- [ ] #8 Every evaluated actor is retained as an identifiable reloadable actor-only artifact with weights, model/feature/action-map schemas, physical input identities and boundary/version metadata. Best-policy and latest-policy references link to the corresponding evaluation evidence. Artifacts preserve raw/executed action parity on reload and are clearly labelled non-resumable; full training state and fresh-run loading support are deferred to TASK-38.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests cover cadence validation, boundary-0 checks, post-update scheduling, replay-warmup boundaries, cadence measured in completed evaluations rather than actor steps, mandatory final evaluation and final/scheduled deduplication.
- [ ] #2 Ranking/history tests prove strict improvement and exact-tie replacement, rejection of worse/invalid/nonfinite/incomplete results, initial/final eligibility, independence from reward/replay weights, and retention of non-improving results with distinct latest/best references.
- [ ] #3 Isolation and cost-accounting tests prove unchanged live parameters, RNG streams, replay and optimizer/training counters; selection does not reduce the training collection cap; existing per-solve limits, failure counts and honest missing-work accounting remain intact.
- [ ] #4 Failure-injection tests cover solve rejection/exception/interruption, invalid scoring and actor/history/reference persistence failures; verify immediate stop, clear diagnostics, no promotion/retry/final-check-after-error, retained prior evidence and honest incomplete status.
- [ ] #5 Actor-artifact tests verify actual saved weights, owned frozen storage, metadata/hash validation, safe reload and raw/executed action parity; demonstrate the artifacts cannot be represented as exact-resume checkpoints.
- [ ] #6 A short real-solver integration check and relevant training/failure/snapshot/model/replay/learner/scripted/evidence regressions pass in a matched CPU-float64 binding/build environment. Exact commands, environment and results are recorded; checks are not claimed as physical validation or study evidence.
- [ ] #7 Documentation and example configuration describe cadence, initial/final timing, exact ranking/ties, unbudgeted but accounted selection cost, full performance-history inspection, failure behaviour and actor-only versus TASK-38 resume/fresh-run boundaries. Implementation notes and plan match delivered behaviour; all acceptance/Done items remain unchecked until objective implementation evidence exists.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Verify the dependency and execution baseline before starting implementation.
Keep TASK-37 To Do during this planning-only update. After TASK-35 is complete, read its frozen configuration/evidence, TASK-36/38, implementation_guide.md Sections 1.4 and 6.6-6.9, and relevant model/snapshot/replay/training/calibration documentation. Inspect current source/tests and working-tree changes before touching files. Mark/assign execution only when implementation is authorized and the dependency gate is satisfied.

2. Define explicit operational configuration and boundary scheduling, test first.
Extend strict configuration validation for a positive cadence in completed training evaluations; do not conflate it with full-checkpoint save cadence or adopt a numeric default from calibration. Use frozen TASK-35 settings in examples. Specify boundary 0, each completed boundary after its learner work (including boundaries where warmup skips updates), and normal final completion. Deduplicate only the same already-evaluated final boundary. Keep existing training collection budget semantics; no selection cap or reserved evaluation budget is introduced.

3. Reuse the existing shared evaluation path with an independently frozen actor.
Inspect python/channel_rans/{train,experiment,snapshots,run_scripted,scripted,rewards,records}.py and current calibration tools; reuse compatible building blocks without a second training loop, solver algorithm or metric implementation. Capture/export an actual unperturbed actor without calling the exploration draw path, identify the exact boundary/version, and validate frozen ownership. Reset a fresh solver from the saved baseline, retain actual policy/raw solve evidence and score only valid training-case reconvergence. Keep behavior-flow base outputs explicitly separate. Do not admit diagnostic evaluation groups to replay even if shared evidence marks a valid group otherwise eligible.

4. Implement best-policy selection and the complete performance history, test first.
Create append-only records for check start/outcome and link actor artifacts, boundary/version, phase, metrics/status, work and promotion. Initialize the best from the valid initial check. For every valid score promote on E_volume <= current best, using exact equality with no tolerance or secondary tie-breaker. Persist every non-improving check too. Provide separate best and latest-evaluated references and sufficient history to inspect actual errors and best-so-far changes over training. Treat missing/unavailable metrics explicitly, never invent a valid failure score.

5. Persist reusable actor-only artifacts and define the TASK-38 handoff.
Retain evaluated weights and versioned model/features/action-map metadata, physics/mesh/target/numerical identities, hashes and boundary/counters as provenance. Reuse existing actor serialization where compatible, distinguishing operational artifacts from calibration-only purpose labels. Test safe reload, metadata/hash checks and raw/executed action parity. Publish selection references only after complete actor/evaluation evidence is safely persisted; stop on failures and never overwrite earlier evidence. Document that artifacts preserve a policy for a potential fresh run, but do not contain replay, optimizers or RNG state for resume. Leave the fresh-run initialization command/configuration and atomic full-state checkpoints/exact resume to TASK-38; expose stable artifact/history references for that work.

6. Integrate checks and independent work accounting into the existing sequential loop.
Run the initial check before collection, scheduled checks after completed training evaluations and associated updates, and final check only after normal completion. Selection attempts do not decrement the training collection cap. Maintain separate training/selection and combined attempt/work accounting, including failed/interrupted invocations and unavailable returned work under existing conventions. Keep per-solve limits. Tests compare runs with/without checks to prove no exploration RNG consumption, replay changes, optimizer work or changed learning schedule.

7. Preserve stop-on-failure contracts and verify difficult boundaries.
Stop on solve/action/scoring/artifact/history/reference errors or interruptions, retain available diagnostics, report a clear failing phase and do not promote, retry, redraw, reset, rollback or run a final check. Preserve prior best/history but mark the run failed or incomplete. Exercise failures at boundary 0, periodic and final checks, including persistence errors and incomplete/torn audit evidence. Respect existing poisoned-audit handling and do not promise a final record when storage is unavailable.

8. Verify and document the delivered capability.
Run focused scheduling/ranking/history/isolation/artifact/failure tests, relevant existing regressions and a short real-solver integration check in a verified matched CPU-float64 environment. Record exact commands/results and inspect persisted history for non-improvements, ties and clear best/latest references. Update training/schema/example documentation and the guide as needed to reflect approved semantics, cost accounting and TASK-38 handoff. No physical-fit study, held-out tuning, new study sizes or scientific-validation claim belongs here. Follow task-finalization instructions and check completion items only against objective evidence.

Execution refinement: preserve legacy provisional/calibration inputs unchanged; introduce explicit selection-integration-check training designation requiring a positive selection_interval_evaluations field, separate from checkpoint cadence. Add an isolated selection owner using shared evaluate/scoring and snapshot reconstruction, append-only outcome history and exclusive per-boundary reference generations. Integrate initial/post-update/final scheduling into the existing loop, with separate unlimited selection SolveWork and combined honest accounting. Test real solver boundaries, ranking, isolation, reload and injected failures; document frozen-settings example and TASK-38 handoff.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Sequencing updated by user approval: TASK-34 -> TASK-36 (loop with provisional settings) -> TASK-35 (calibration and freeze) -> TASK-37. Loop availability remains a transitive dependency.

Planning-only update approved by the user: configurable completed-training-evaluation cadence; mandatory initial and normal-completion final checks with same-boundary deduplication; no separate selection budget, but separate/combined cost reporting and existing per-solve limits; exact E_volume ranking with later actor winning exact ties; stop on failure; measurement-only isolation; full performance history including non-improvements; reloadable actor-only artifacts with resume and fresh-run loading deferred to TASK-38. Replaced acceptance criteria, added Definition of Done and implementation plan. Operational decisions in this task are resolved; removed decision-needed label. TASK-37 remains To Do, dependent on completion of TASK-35, with every checklist item unchecked. No source edits, implementation tests or runs performed for this update. Existing unrelated working-tree changes were left untouched.

Implemented explicit selection-integration-check cadence, isolated FrozenActor-based selection, actual actor-only artifacts with safe tensor-only reload/compatibility checks, exact E_volume ranking, append-only performance history and exclusive reference generations requiring a successful history commit. Initial/periodic/final checks share evaluate/scoring and baseline reset; no exploration/replay/optimizer access. Separate unlimited selection work plus combined returned/unavailable/failure accounting. Existing provisional/calibration inputs remain unchanged. Baseline training suite passed (23); initial ranking test failed on missing API, then focused training/failure/selection tests passed (72). Expanded selection suite passed 35 after fixing nonfinite failure logging. Real frozen-settings example completed 9 training + 4 selection solves (0/4/8/9), 2 actor/16 critic steps, 146 accepted steps/1549 nonlinear iterations; this is software evidence only.
<!-- SECTION:NOTES:END -->
