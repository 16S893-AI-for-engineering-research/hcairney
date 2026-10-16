---
id: TASK-47
title: Add optional paired actor-update improvement diagnostics
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-16 21:18'
labels: []
milestone: m-7
dependencies:
  - TASK-46
references:
  - implementation_guide.md
  - docs/state-equilibrium-training.md
  - docs/task-71-stage2-readiness.md
ordinal: 47000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md Section 6.5; revised by user agreement in this conversation.

Purpose: occasionally check whether an actual actor update improves the converged flow objective, rather than only the frozen critic's prediction on stored observations. Integrate the check with existing scheduled unperturbed performance evaluations; do not build a separate offline diagnostic command.

Agreed sequence:
1. A successful scheduled unperturbed evaluation provides the pre-update actor and its directly measured objective/E_volume.
2. At the first individual actor update afterward, preserve the matching pre-update actor, critic and exact update batch. Critic updates and training-data collection may occur between the reference evaluation and this actor update, but no actor update may intervene.
3. Perform the real scheduled actor update. Compare the frozen matching critic's mean prediction on the same stored batch before and after that update. This is an actual optimizer displacement, not a hypothetical further Adam step.
4. Before any further actor update, independently reconverge the actual post-update actor using the study's same initial velocity, case/forcing, convergence tolerances and numerical budgets. State-only observations must evolve through the shared flow-dependent callback.
5. Report raw before/after values and changes for the critic prediction, directly measured matching training objective and E_volume. The measured objective must match the configuration's reward definition and weighting; E_volume remains a separate common metric.

Configuration: optional [actor_update_diagnostics] with enabled = true; omitted means disabled. Enabled diagnostics require enabled unperturbed performance evaluations. Inherit their existing schedule, with no separate interval. Reuse the reference solve and add only one post-update solve per paired check. Run automatically during training, not through a separate command.

Edge cases: if no subsequent actor update occurs (including warmup/end of training), record an unpaired reference without an extra solve. If another performance evaluation occurs before any actor update, retain the latest matching reference without duplicate checks. For multiple actor steps at a boundary, check the first individual step, not their combined displacement. Preserve pending comparisons and completed results across checkpoint/resume without lost or duplicated work.

Safety: diagnostic solves never enter replay or alter live learning parameters, optimizer state, random streams, promotion/selection semantics or the training schedule apart from the explicitly added solve and failure pause. Unexpected diagnostic failures stop further work for review; retain evidence and count attempted/failed/budget-exhausted work without silent retries. A worsening objective is a valid result, not a diagnostic failure.

Deliberate limitations: only the pre-update and actual post-update actors are solved. No negative offsets, small-step calibration, tighter-tolerance repeats, numerical-noise acceptance threshold, adjoint or exact sensitivity check. Report improvement/worsening as observed under the configured numerical tolerances; do not claim it exceeds numerical uncertainty. Zero changes are reported as zero, not improvement. These user-approved choices supersede the task's original positive/negative-probe and noise-check requirements. Align the implementation guide/documentation during future implementation, not in this planning-only update.

Scope: state-only training and all three TASK-46 critic contexts, while preserving existing coordinate-only/default behavior. Reuse applicable TASK-71 snapshot/reporting/isolation patterns without importing its proposed-step, perturbation or tighter-solve protocol. TASK-48 still owns the scientific comparison matrix and study settings. Passing software tests is not physical-model validation.

Authorization: update this Backlog task and its plan only. No source/configuration/documentation edits, implementation, training or experiment launches are authorized by this update. No major design decisions remain; implementation details must preserve the agreed behavior.

Minimal diagnostic file I/O (user-approved): publish only one JSON and one .pt file per diagnostic check under <run_directory>/update_diagnostics/, using a common stable update-based stem such as update-000050. The JSON holds reference/update identities, before/after metrics and critic predictions, numerical settings/identities, status and diagnostic work counts. The .pt holds pre/post actor parameters, matching critic state, exact update batch and reconstruction metadata; include any retained post-update fields/failure data there, not in separate artifacts. Do not duplicate reference-evaluation files or create a separate post-update solver-output directory. Keep intermediates in memory and avoid unnecessary repeated writes. Diagnostic .pt files do not contain optimizer state; normal training checkpoints remain responsible for continuation and pending comparison state. Existing normal run logs/checkpoints may still update as usual. Failed/incomplete attempts use the same file pair with explicit status and available evidence. Safe replacement may briefly use temporary files; interruption/reload must not mistake a partial or mismatched pair for a successful check. Unpaired references with no actual update need no extra diagnostic artifact pair; their status can remain in normal run/checkpoint reporting. This constraint applies to diagnostic-specific publication, not existing run output.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An optional [actor_update_diagnostics] TOML section with enabled=true enables the feature; omitted/disabled preserves existing behavior. Enabling without unperturbed performance evaluations fails clearly. Inspection/dry-run exposes the setting, inherited schedule and one additional solve per paired check without running solves.
- [ ] #2 A successful existing scheduled unperturbed evaluation supplies the pre-update reference. The first subsequent individual actual actor update is paired with it, with actor identity checked and no intervening actor update. The matching critic and exact batch used for that update are preserved; this is not a proposed extra optimizer step or a comparison spanning multiple actor updates.
- [ ] #3 Before further actor updates, the actual post-update frozen actor receives one additional unperturbed solve using the reference case/forcing, study initial velocity and identical numerical settings/budgets. State-only observations update through the shared callback during convergence; all three TASK-46 critic contexts are supported.
- [ ] #4 Persistent paired results identify both actors, the actual update, reference evaluation and matching critic/batch, and report raw before/after values and changes for frozen-critic mean prediction, directly measured matching training objective and separate E_volume. Objective direction and weighting are explicit; zero change is not labelled improvement.
- [ ] #5 Diagnostics do not admit records to replay, mutate live learner/optimizer/random state beyond the actual scheduled training update, or promote/select policies through a new path. Unexpected diagnostic failure pauses further work for review, retains failure evidence and accounts separately for attempts, failures, exhausted budgets and unavailable work without silent retries. Objective worsening alone does not pause training.
- [ ] #6 Checkpoint/resume retains pending reference/update/result state and required provenance so paired results and continued scheduled training are reproducible without silently duplicating or losing diagnostic work.
- [ ] #7 Only pre-update and actual post-update solves are required: no negative/small probes, tighter repeats or numerical-noise pass threshold. Reports state that raw changes are observations at common configured tolerances, not evidence of improvement beyond numerical uncertainty or physical-model validation.
- [ ] #8 Checks inherit the existing performance-evaluation schedule and run automatically during training. If no subsequent actor update occurs, record the reference as unpaired without an extra solve; repeated references before an update use the latest matching evaluation without duplicate checks. Multiple actor steps are handled individually, with the first checked before later steps.
- [ ] #9 Diagnostic-specific publication is limited to one JSON and one .pt file per check in <run_directory>/update_diagnostics/ with a shared update-based stem. JSON contains metrics, identities, status and work counts; .pt contains pre/post actor parameters, matching critic, exact batch and reconstruction metadata, plus any retained fields/failure data, but no optimizer state. Reuse reference artifacts; do not publish separate post-update solver directories or intermediate files. Existing normal logs/checkpoints remain allowed. Failures use the same pair; safe temporary replacement must not allow partial/mismatched files to be interpreted as success.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Focused automated tests verify configuration/default compatibility, invalid combinations and inspection/dry-run behavior without hidden solves.
- [ ] #2 Tests verify exact reference/update identity, matching critic/batch prediction comparisons, first-step timing, inherited cadence, warmup/final unpaired references, repeated-reference handling and multiple actor updates.
- [ ] #3 Bounded integration tests cover shared state-only callback solves and all three critic contexts, matching initial/numerical settings, objective/E_volume reporting, diagnostic isolation and separate work accounting; failure and budget-exhaustion paths are exercised.
- [ ] #4 Checkpoint/resume tests cover pending and completed comparisons and demonstrate no duplicate/lost diagnostic work or unintended changes to subsequent scheduled learning/random draws. Relevant existing training, replay, selection, configuration and checkpoint regressions pass.
- [ ] #5 TOML examples, user documentation and implementation_guide.md Section 6.5 describe the agreed paired protocol, extra solve cost, failure handling, resume behavior and same-tolerance/no-noise-qualification limitation consistently. No larger study or experimental launch is implied.
- [ ] #6 Implementation notes record commands/results and evidence for each acceptance criterion, remaining limitations and any approved compatibility changes. Criteria stay unchecked until verified; no physical-validation claim is made. Final implementation plan matches delivered behavior.
- [ ] #7 Tests verify the one-JSON/one-.pt diagnostic output layout, required contents and reload parity without optimizer payloads, absence of duplicated reference/solver artifacts, same-pair failure reporting and interrupted-write/resume handling. Documentation explains this minimal-I/O layout and that normal logs/checkpoints remain separate.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Planning only — implementation and experiment execution are not authorized by this task update.

1. Re-read current TOML/configuration, training/performance-evaluation scheduling, actor/critic update, state-only collection, work-ledger and checkpoint paths, plus their tests. Read the test-first skill before implementation. Use TASK-71 only as a source of reusable isolation/provenance patterns; do not inherit its hypothetical-step or multi-probe protocol. Preserve TASK-46 feature/context contracts and existing default behavior.
2. Test-first, add optional [actor_update_diagnostics].enabled (default false), strict boolean/configuration validation and the requirement for performance evaluations. Expose the resolved flag, inherited cadence and additional solve cost through inspection/dry-run. Establish disabled/omitted parity before adding execution behavior.
3. Design a small explicit pending-comparison state machine. Successful existing initial/periodic/final unperturbed evaluations can supply references under the existing schedule; retain the latest reference for an unchanged actor. Persist reference actor identity, direct objective/E_volume and numerical/initialization provenance. Record an unpaired outcome if no later actor update occurs.
4. Hook the first subsequent individual scheduled actor update. Capture the pre-update actor plus frozen matching critic and exact batch; calculate pre-update mean Q, perform only the real scheduled update, then calculate post-update mean Q using the same critic/batch/observations. Retain actual before/after identities/displacement and counters. Run the post-update diagnostic before another actor step, including within multi-step learner schedules. No hypothetical additional optimizer step is allowed.
5. Reuse the shared unperturbed collection/callback path to solve an independent post-update actor copy from the same study initial velocity with identical case/forcing and numerical controls. Reuse the prior reference result, requiring only one additional solve. Support the state-only actor and its three critic contexts; do not freeze the flow-dependent observations during the solve. Keep diagnostic outcomes out of replay and avoid changing existing policy-selection/promotion paths.
6. Add machine-readable paired reports with raw mean-Q, directly measured matching objective and E_volume before/after/differences, explicit sign/weighting conventions, actor/update/evaluation/critic/batch provenance and separate diagnostic attempt/work accounting. Include zero, worsening, unpaired and failed outcomes. Pause on unexpected failure without retries or advancing further updates; worsening is a normal result. State the same-tolerance/no-noise-qualification limitation explicitly.
7. Extend compatible checkpoint/resume handling for pending reference, update and result stages. Ensure resume does not silently duplicate solves, lose comparisons, mismatch actors or change future training draws. Define durable attempt/result boundaries and report uncertain interrupted work honestly. Preserve omitted/disabled compatibility; document any necessary explicit checkpoint schema changes rather than silently misreading old state.
8. Build focused tests incrementally for configuration, schedule/identity, multiple actor steps, same-batch critic comparisons, numerical/initialization matching, state-only contexts, raw objective signs/zero changes, failure/budget handling, non-mutation and checkpoint/resume. Use bounded solver software fixtures only when implementation is authorized; do not run a scientific campaign as a test. Run relevant existing regressions and record commands/results and known work-accounting limitations.
9. During authorized implementation, align implementation_guide.md Section 6.5 and state-equilibrium/training TOML documentation/examples with this user-approved simplification. Explain automatic execution, one extra solve, failure pause, checkpoint behavior and limitations. Do not freeze TASK-48 study choices or launch experiments.
10. Review against every acceptance criterion and Definition of Done item using objective evidence and the finalization guide. Record a concise implementation handoff and remaining limitations; only then check verified items and close the task.

Minimal-I/O requirement applying to steps 3–9: keep pending/reference/intermediate data in memory and ordinary checkpoints; publish only update_diagnostics/update-NNNNNN.json and matching .pt per actual check. Store metrics/status/work in JSON and actor/critic/batch/reconstruction data plus any retained fields in .pt; omit optimizer state from diagnostic payloads. Reuse reference artifacts and suppress separate post-update solver-output publication. Use safe file replacement and pair identity/validation so partial writes are never accepted as successful results; keep failed/incomplete evidence in the same pair. Test success/failure/interruption/resume file inventories and payload reloads, minimize repeated writes, and document the layout. Existing normal logs/checkpoints may update; unpaired references need no diagnostic pair.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved planning revision: replace positive/negative direction probes and numerical-noise checks with an actual pre/post-update comparison. Reuse each eligible existing unperturbed evaluation and add one post-update solve at the next individual actor update. Optional TOML enablement, inherited cadence, same initial velocity/tolerances, failure pause and checkpoint continuity agreed. This edit updates task scope/criteria/plan only; status remains To Do, no source edits or execution authorized.

User approved minimal additional training file I/O: one JSON and one .pt per diagnostic check under update_diagnostics, with no separate solver-output directory or duplicated reference artifacts. Failures use the same pair; temporary safe-write files and existing normal logs/checkpoints are permitted. Diagnostic payloads omit optimizer state; continuation remains in ordinary checkpoints. Specification-only update; no source edits or solves.
<!-- SECTION:NOTES:END -->
