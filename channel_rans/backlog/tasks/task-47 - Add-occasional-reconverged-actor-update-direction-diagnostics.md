---
id: TASK-47
title: Add optional paired actor-update improvement diagnostics
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-16 21:49'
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
- [x] #1 An optional [actor_update_diagnostics] TOML section with enabled=true enables the feature; omitted/disabled preserves existing behavior. Enabling without unperturbed performance evaluations fails clearly. Inspection/dry-run exposes the setting, inherited schedule and one additional solve per paired check without running solves.
- [x] #2 A successful existing scheduled unperturbed evaluation supplies the pre-update reference. The first subsequent individual actual actor update is paired with it, with actor identity checked and no intervening actor update. The matching critic and exact batch used for that update are preserved; this is not a proposed extra optimizer step or a comparison spanning multiple actor updates.
- [x] #3 Before further actor updates, the actual post-update frozen actor receives one additional unperturbed solve using the reference case/forcing, study initial velocity and identical numerical settings/budgets. State-only observations update through the shared callback during convergence; all three TASK-46 critic contexts are supported.
- [x] #4 Persistent paired results identify both actors, the actual update, reference evaluation and matching critic/batch, and report raw before/after values and changes for frozen-critic mean prediction, directly measured matching training objective and separate E_volume. Objective direction and weighting are explicit; zero change is not labelled improvement.
- [x] #5 Diagnostics do not admit records to replay, mutate live learner/optimizer/random state beyond the actual scheduled training update, or promote/select policies through a new path. Unexpected diagnostic failure pauses further work for review, retains failure evidence and accounts separately for attempts, failures, exhausted budgets and unavailable work without silent retries. Objective worsening alone does not pause training.
- [x] #6 Checkpoint/resume retains pending reference/update/result state and required provenance so paired results and continued scheduled training are reproducible without silently duplicating or losing diagnostic work.
- [x] #7 Only pre-update and actual post-update solves are required: no negative/small probes, tighter repeats or numerical-noise pass threshold. Reports state that raw changes are observations at common configured tolerances, not evidence of improvement beyond numerical uncertainty or physical-model validation.
- [x] #8 Checks inherit the existing performance-evaluation schedule and run automatically during training. If no subsequent actor update occurs, record the reference as unpaired without an extra solve; repeated references before an update use the latest matching evaluation without duplicate checks. Multiple actor steps are handled individually, with the first checked before later steps.
- [x] #9 Diagnostic-specific publication is limited to one JSON and one .pt file per check in <run_directory>/update_diagnostics/ with a shared update-based stem. JSON contains metrics, identities, status and work counts; .pt contains pre/post actor parameters, matching critic, exact batch and reconstruction metadata, plus any retained fields/failure data, but no optimizer state. Reuse reference artifacts; do not publish separate post-update solver directories or intermediate files. Existing normal logs/checkpoints remain allowed. Failures use the same pair; safe temporary replacement must not allow partial/mismatched files to be interpreted as success.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused automated tests verify configuration/default compatibility, invalid combinations and inspection/dry-run behavior without hidden solves.
- [x] #2 Tests verify exact reference/update identity, matching critic/batch prediction comparisons, first-step timing, inherited cadence, warmup/final unpaired references, repeated-reference handling and multiple actor updates.
- [x] #3 Bounded integration tests cover shared state-only callback solves and all three critic contexts, matching initial/numerical settings, objective/E_volume reporting, diagnostic isolation and separate work accounting; failure and budget-exhaustion paths are exercised.
- [x] #4 Checkpoint/resume tests cover pending and completed comparisons and demonstrate no duplicate/lost diagnostic work or unintended changes to subsequent scheduled learning/random draws. Relevant existing training, replay, selection, configuration and checkpoint regressions pass.
- [x] #5 TOML examples, user documentation and implementation_guide.md Section 6.5 describe the agreed paired protocol, extra solve cost, failure handling, resume behavior and same-tolerance/no-noise-qualification limitation consistently. No larger study or experimental launch is implied.
- [x] #6 Implementation notes record commands/results and evidence for each acceptance criterion, remaining limitations and any approved compatibility changes. Criteria stay unchecked until verified; no physical-validation claim is made. Final implementation plan matches delivered behavior.
- [x] #7 Tests verify the one-JSON/one-.pt diagnostic output layout, required contents and reload parity without optimizer payloads, absence of duplicated reference/solver artifacts, same-pair failure reporting and interrupted-write/resume handling. Documentation explains this minimal-I/O layout and that normal logs/checkpoints remain separate.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Implementation authorized by the user request (supersedes the earlier planning-only restriction).
1. Test-first add optional strict diagnostics configuration and inspection, preserving disabled compatibility.
2. Capture successful scheduled selection evidence as a checkpoint-owned pending reference; hook each individual real actor step and preserve matching critic/batch.
3. Run the shared in-memory evaluation path once after the first matching step, with separate accounting and no replay/selection effects.
4. Publish a hash-linked JSON/PT pair; checkpoint references/results and validate existing pairs on resume. Failed or uncertain interrupted attempts require review rather than retries.
5. Add bounded state-context, timing, isolation, failure, publication and resume tests; run existing regressions.
6. Update examples and protocol documentation, then verify criteria and record evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved planning revision: replace positive/negative direction probes and numerical-noise checks with an actual pre/post-update comparison. Reuse each eligible existing unperturbed evaluation and add one post-update solve at the next individual actor update. Optional TOML enablement, inherited cadence, same initial velocity/tolerances, failure pause and checkpoint continuity agreed. This edit updates task scope/criteria/plan only; status remains To Do, no source edits or execution authorized.

User approved minimal additional training file I/O: one JSON and one .pt per diagnostic check under update_diagnostics, with no separate solver-output directory or duplicated reference artifacts. Failures use the same pair; temporary safe-write files and existing normal logs/checkpoints are permitted. Diagnostic payloads omit optimizer state; continuation remains in ordinary checkpoints. Specification-only update; no source edits or solves.

Implemented strict optional TOML/legacy enablement and inspection; successful Selection references feed a checkpoint-owned pending state. Each actual individual actor step captures matching critic/batch and executes one in-memory shared-callback post solve before later steps. Results use a hash-linked update JSON/PT pair, with durable started/final publication, available failure evidence, no optimizer payload and separate work/cost accounting. Disabled learning/optimizer/exploration/replay/selection parity and supported boundary-resume parity are covered.
Validation so far: configuration slice 49 passed; training/checkpoint/selection/state/TOML/evidence/failure/schedule suite 309 passed; expanded diagnostics plus replay/learner/snapshots/scripted/config suite 267 passed. CPU tests emit the existing Torch NVIDIA-driver warning; no CUDA work or scientific campaign was launched.
Continuation limitation is explicit: this preserves the existing boundary-only checkpoint contract, not mid-optimizer recovery. Failed/uncertain pairs or temporary publication remnants pause resume for review without retries. Completed out-of-checkpoint pairs may be reused only for an identical actual update/critic/exact batch; mismatches pause rather than silently losing or duplicating diagnostic work. Normal checkpointed pending references/completed results resume reproducibly.

Final verification: 564 passed in 214.81 s using the current Python sources and retained TASK-46 Debug binding, with OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 PYTHONPATH=/tmp/task47-clean-env /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest -q --tb=short over test_update_diagnostics, test_training, test_checkpoint, test_selection, test_state_training, test_toml_training, test_training_evidence, test_training_failures, test_critic_schedule, test_replay, test_learner, test_snapshots, test_scripted, test_scripted_failures and test_experiment. Focused diagnostics: 26 passed. CLI example dry-run exposes inherited cadence/additional solve and creates no run directory. git diff --check passes. One existing Torch NVIDIA-driver warning; CPU only.
Evidence for AC1-9 and DoD1-7, exact commands/environment, output contract, compatibility and recovery limits are mapped in docs/task-47-verification.md. docs/actor-update-diagnostics.md, docs/training-toml.md, docs/state-equilibrium-training.md, implementation_guide.md Section 6.5 and configs/state_update_diagnostics.toml now agree with the actual paired protocol. No negative/small probes, tighter repeats or noise threshold; no physical-validation claim or study launch. No C++ changes, new Release build or unrelated full-suite run. Temporary binding import links were removed from the repository.
Final interruption regression verifies a completed pair outside the last checkpoint is retained unchanged: resumed boundary replay with different exact row identities pauses explicitly, neither misassigning the old measurement nor repeating its solve. Normal checkpointed resume matches uninterrupted actor/critic/Adam, exploration/global RNG and next replay rows. Failed/incomplete/hash-mismatched publication pauses for review without retry.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented optional automatic paired actor-update diagnostics with strict configuration, scheduled reference reuse, exact real-step critic/batch comparisons, one independent common-settings callback solve, minimal hash-linked JSON/PT publication, separate failure/work accounting and checkpoint-owned references/results. Added 26 focused cases; 564 relevant tests pass, CLI dry-run and diff checks pass. Updated protocol docs and bounded example. Boundary-only recovery remains explicit: uncertain/failed/mismatched out-of-checkpoint work pauses for review, never silently retries. No study launch or physical-validation claim.
<!-- SECTION:FINAL_SUMMARY:END -->
