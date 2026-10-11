---
id: TASK-36
title: 'Connect sequential collection, commit and learning with audit logs'
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-11 19:50'
labels:
  - implementation
milestone: m-5
dependencies:
  - TASK-34
references:
  - implementation_guide.md
ordinal: 35000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 6.4; 6.7; 8.

The order evaluate/finalize/commit/train/next-snapshot is a scientific and reproducibility boundary.

User-approved sequencing: implement the collection/update loop after TASK-34, before TASK-35 calibration. Use explicit, versioned, intentionally provisional learner, replay and exploration settings. These enable software checks and short calibration pilots, not comparison studies or claims of calibrated defaults. TASK-35 uses this same loop to select and freeze initial settings.

Decision status: preserve existing versioned contracts; this task does not resolve numeric calibration choices.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The training CLI supports --config and --dry-run. Dry-run validates and reports resolved inputs/settings without solves, exploration draws, replay sampling or optimizer steps. Actual runs require a new run directory; existing directories and resume requests are rejected without overwriting history.
- [x] #2 Each coordinate-only evaluation allocates a unique ID, takes one independent base snapshot and one frozen parameter perturbation, performs one unforced solve from the saved C=kappa baseline, scores/finalizes/publishes complete evidence, admits the eligible complete group, performs configured updates, and only then takes the next snapshot. Duplicate evaluation IDs are rejected.
- [x] #3 Learned-policy collection records the actual frozen behavior artifact/hash, exploration provenance, base and executed actions on the same observations, actor versions and separate actor/critic counters. A shared collection routine preserves the existing scripted command and its evidence/failure contracts rather than duplicating the lifecycle.
- [x] #4 The initial schedule requires equal nonnegative actor/critic update counts and rejects unequal counts before collection. Once replay is ready, each configured pair samples a fresh batch, steps the critic first, then steps the actor through the updated critic using that same batch. Before replay warmup, collection/admission continues but updates are skipped with a recorded reason; there is no catch-up schedule or additional update gating.
- [x] #5 Solver/callback paths cannot optimize, draw exploration, emit replay transitions or calculate training rewards. Failed, rejected or interrupted evaluations stop the run with preserved attempt evidence and no learner updates, including from older eligible replay groups. No retry, noise redraw, automatic backoff, actor reset or partial-evaluation admission occurs.
- [x] #6 Interruption/error handling covers snapshot creation, solve, publication, replay admission and learning. Update failures stop without retry or rollback, preserving and reporting successful earlier steps, including a critic step followed by actor failure. Partial or uncertain work is never reported as a completed training boundary. Persistence failures stop processing; available evidence and unavailable counters are reported honestly.
- [x] #7 Append-only run/evaluation manifests and update history connect evaluation IDs, behavior hashes, collection/ingestion actor versions, admissions/evictions, sampled evaluation/cell IDs and per-step successful counters. Update logs persist losses, gradient norms, critic action sensitivity, sampled record ages and saturation using existing learner measurement conventions. Starts, successes, failures and final stop reasons distinguish incomplete work from completed steps.
- [x] #8 An explicit positive attempted-solve limit bounds collection; failed and interrupted solve invocations consume the budget, while pre-solve validation does not. No next evaluation starts after exhaustion. Attempt and returned solver-work totals are recorded, with unavailable work explicitly marked. Existing per-solve numerical/time limits remain in force; a separate run-level wall-time limit is deferred.
- [x] #9 A versioned training-run configuration references established experiment, target/projection, baseline and numerical artifacts and requires an explicit provisional designation. Learner rates/optimizer settings, equal update counts, replay capacity/warmup/batch size/cell sampling, exploration sigma, network widths/activation, attempted-solve limit and independent initialization/exploration/replay seeds are explicit and recorded with relevant schema/software/build identities. Missing/unresolved or incompatible inputs fail before work; no calibrated defaults, hidden numeric choices or automatic tuning are introduced.
- [x] #10 The initial provisional settings preserve explicit Adam betas [0.9, 0.999], epsilon 1e-8, zero weight decay, no gradient clipping, identity reward scaling and zero critic-only warmup. Other temporary numeric values are supplied in a clearly labeled integration-check configuration, not silently inserted or represented as calibrated. Established action bounds, solver settings, physical target and saved initialization contracts are reused.
- [x] #11 Checkpoint/ranking settings are handled explicitly as unsupported by this loop, not silently ignored or presented as operational. TASK-37 owns reconverged evaluation/ranking and TASK-38 owns atomic checkpoints/exact resume. No flow-dependent policy, forcing ensemble, parallel collection or recovery/tuning behavior is added.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused tests objectively cover CLI validation/dry-run/new-directory rules, sequence and one noise draw, paired batch reuse/freshness, equal-count validation, replay warmup without catch-up, versions/counters, and learned/scripted collection compatibility.
- [x] #2 Failure and interruption tests cover all collection/update boundaries, rejected evaluations with older replay present, partial critic-success/actor-failure progress, persistence failures, append-only/duplicate protections and attempted-solve accounting.
- [x] #3 A short real-solver integration test exercises learned snapshot collection, persisted complete-group admission and learner updates through the production loop; relevant existing scripted/evidence/failure/model/snapshot/replay/learner regression tests pass. Commands, environment and results are recorded; test success is not physical-model validation.
- [x] #4 Training-loop/configuration/audit documentation explains the schedule, counter/age/diagnostic conventions, budget rules, failure/publication boundaries, provisional values and unsupported checkpoint/resume behavior. A small explicit integration-check configuration is supplied with existing valid input artifacts and no hidden synthetic fallback; no TASK-35 calibration or comparison-study claims are made.
- [x] #5 Approved lifecycle/scheduling choices are reflected in the relevant D7/D15 decision records during implementation. The task plan matches delivered behavior, limitations and verification evidence are recorded, and acceptance/Definition of Done items are checked only after verification.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Re-read guide Sections 6.4, 6.7-6.9 and 8, D7/D15, and the current experiment, scripted collection, evidence, snapshot/exploration, replay and learner interfaces/tests. Confirm TASK-34 handoff and preserve established schemas and numerical/physical inputs. Keep TASK-35 calibration and TASK-37/38 features out of scope.
2. Define a versioned training-run input contract referencing existing experiment/projection/baseline/numerical artifacts, a new output directory, explicit provisional designation and attempted-solve limit. Reuse existing explicit model/learner/replay/exploration settings and independent seeds. Specify how unsupported checkpoint fields are surfaced without implying implementation; dry-run must perform validation only.
3. Add failing tests for strict configuration, dry-run, new-directory protection, equal actor/critic counts, ordered collection/commit/update/snapshot events, replay warmup and budget exhaustion. Use explicit test-only numbers, not production defaults.
4. Extract a shared evaluation routine from the scripted lifecycle with policy-specific actions/artifact/provenance inputs. Preserve scripted behavior and persist learned base/behavior artifacts, paired outputs, actual versions and counters. Keep rewards outside solves and reset each solve to the established saved baseline.
5. Implement the sequential coordinator and python -m channel_rans.train CLI. Initialize independent live models, optimizers, exploration and replay streams; enforce one frozen perturbation per evaluation, complete publication before admission, readiness-only learning, fresh batches per critic-first shared-batch pair, and next-snapshot creation only after all updates complete.
6. Add append-only run/update audit events linked to existing evaluation manifests. Record resolved settings and identities, starts/outcomes, replay admission/eviction, sampled IDs/ages, learner diagnostics/counters, attempted-solve accounting and stop reasons. Stop on storage errors; never publish partial work as completed or claim an exact-resume boundary.
7. Add test-first failure/interruption coverage at snapshot, solve, publication, admission and learner boundaries, including rejected evaluation with older replay and successful critic followed by failed actor. Preserve prior progress/evidence without retry, rollback, noise backoff or catch-up. Mark unknown solver/optimizer work explicitly.
8. Supply an explicit provisional integration-check configuration: rates, network sizes/activation, sigma, replay budgets, batch size, equal update counts, seeds and small attempted-solve budget. Retain the approved explicit Adam/no-regularization/zero-critic-warmup settings. These values enable software checks and later pilots; do not choose calibrated defaults or change existing action/solver/target/baseline contracts.
9. Run a short real-solver loop integration check and relevant existing regression tests using a matched binding/build environment. Document CLI/configuration/audit format and known limitations, update D7/D15 with approved mechanics, and record commands/results against each completion item before finalization.

Implementation refinement: reuse ScriptedRun input validation through an in-memory from-inputs entry point (no temporary configuration files), and extend the existing evaluate routine with optional frozen learned policy, counters and an audit-only solve-work tracker. Training rejects operational checkpoint fields while reporting the inherited experiment ranking declaration as unsupported. Existing scripted calls remain unchanged. Audit separate critic and actor calls so critic success is persisted before actor starts.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved moving loop implementation before calibration. TASK-36 now follows TASK-34 and precedes TASK-35; task IDs remain unchanged.

Planning-only update approved by the user: shared learned/scripted collection lifecycle; equal actor/critic counts initially; fresh batch per critic-first pair with within-pair reuse; replay warmup skips without catch-up; explicit attempted-solve budget (failed/interrupted invocations count); separate run-level wall-time cap deferred; versioned explicitly provisional run settings; append-only linked audit history with stop-on-persistence-failure; interruption coverage across all phases; new run directory only; checkpoint/ranking/resume explicitly unsupported here. TASK-34 is complete and no remaining implementation dependency was identified.
Temporary numeric inputs comprise actor/critic learning rates, equal updates per eligible evaluation, replay batch/capacity/warmup, exploration sigma, network widths/activation, attempted-solve limit and independent seeds. Exact new values have not been approved or calibrated; supply explicit small integration-test settings during implementation and record them, never infer defaults. Approved provisional Adam betas/epsilon and zero decay/clipping/reward-transform/critic-only-warmup choices are preserved. TASK-35 will calibrate/freeze training values using this loop.
User requested task updates only. No source/configuration/decision-document edits or implementation tests performed; task remains To Do and all completion items remain unchecked.

Baseline: matched Release binding at build/task34-check/package, Python /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python; 288 existing scripted/evidence/failure/model/snapshot/replay/learner tests passed (one existing CUDA-driver warning, CPU tests). Dependencies confirmed complete; implementing the approved plan without calibration.

Implemented strict channel-rans-training-run-v1 and train CLI, shared learned/scripted collection, frozen actor artifact/hash and paired actions, equal critic-first update pairs, readiness-only warmup, explicit attempted-solve budget, append-only fsynced audit with per-step diagnostics and fail-stop reporting. Focused checks: 66 passed; complete Python binding suite: 563 passed using matched Release binary (one pre-existing CPU-autograd CUDA-driver warning). Test-first storage-boundary checks exposed overly broad uncertain-update reporting; now start-log failures do not imply optimizer work and successful-but-unlogged step diagnostics/counters are separately reported. No retry, rollback, calibration, ranking or resume introduced.

Final verification and evidence mapping:
- AC1/9/10/11: strict-input and dry-run tests, subprocess CLI/new-directory/resume tests, real dry-run and inspected final run.json verify all explicit provisional settings, established input identities, approved Adam/no-regularization mechanics, numerical limits and unsupported checkpoint/ranking/resume declarations. Config examples: configs/train_integration{,_experiment}.json.
- AC2/3/4/7: test_real_sequence_versions_budget_and_pair_batches verifies ordered snapshot/solve/publication/admission/update boundaries, actual frozen artifact/hash and paired actions, fixed baseline reset, counters/versions, warmup skip without catch-up, pair batch reuse/freshness, admissions/evictions and recorded diagnostics. Zero/multiple-pair and learned-zero-sigma/scripted exact evidence compatibility tests pass; existing scripted regressions pass.
- AC5/6/8: 43 focused failure/interruption/storage checks plus existing failure/evidence tests verify no retry or later snapshot/update on errors, rejection with older replay, critic-success/actor-failure progress, post-mutation interruption, unavailable work/counters, append-only/exclusive protection, fsync stream poisoning, successful-but-unlogged versus uncertain optimizer calls, and failed/interrupted solve charging versus pre-solve exclusions.
- DoD1/2: 66 focused training checks pass; DoD3: final full Python suite 563 passed and existing standalone CTest 29/29 passed with matched Release package/runner. One existing CUDA-driver warning from CPU autograd; no GPU computation.
- Real CLI checks at runs/task-36/integration-check and integration-check-final both completed 3 solves/admissions/boundaries, 1 replay eviction, 1 warmup skip and 2 critic/actor pairs; returned work 35 accepted/0 rejected steps and 346 nonlinear iterations, no unavailable work. Final run manifest/audit and provisional settings assertions passed; identical compact result retained at docs/task-36/integration-result.json. No physical-model validation or TASK-35 calibration claim.
- DoD4/5: manually reviewed docs/task-36-training.md, README CLI guidance and D7/D15 decision updates against the verified schedule, audit/counter conventions, configuration and unsupported capabilities; plan refinement matches shared delivered interfaces. git diff --check passed. Known inherited limitation: binding time limits are simulated time/step controls; it has no per-solve wall-clock timeout. The old experiment wall_time_budget_s declaration is explicitly reported non-operational, as in TASK-29; run-level wall-time cap remains deferred. Atomic checkpoints/exact resume, ranking, flow-dependent/ensemble/parallel/recovery behavior remain unsupported. Earlier planning-only notes are historical and superseded by implementation above.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the provisional sequential training CLI/configuration and shared learned/scripted collection lifecycle. Complete evidence is published/admitted before equal critic-first shared-batch pairs; warmup skips without catch-up. Added explicit attempted-solve budgeting, frozen behavior provenance and append-only linked per-step audit/diagnostics with fail-stop interruption/storage handling and honest partial/uncertain progress. Supplied explicit integration-check settings and updated README, run/audit documentation and D7/D15. Verification: 66 focused checks, 563 full Python tests, 29/29 CTest checks, two real CLI runs (3 solves, 3 admissions/boundaries, 2 critic/actor pairs each), manifest/settings assertions and git diff --check all passed. Existing CPU-autograd CUDA-driver warning only. No calibrated defaults, physical-validation claim, ranking, checkpoint/resume or recovery added; inherited binding wall-clock timeout remains unsupported and explicitly reported.
<!-- SECTION:FINAL_SUMMARY:END -->
