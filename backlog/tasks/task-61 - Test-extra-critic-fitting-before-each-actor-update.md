---
id: TASK-61
title: Test extra critic fitting before each actor update
status: Done
assignee:
  - '@pi'
created_date: '2026-10-12 02:37'
updated_date: '2026-10-12 05:18'
labels: []
milestone: m-5
dependencies:
  - TASK-24
  - TASK-36
references:
  - docs/task-35/duration-v1/report.md
  - docs/task-35/duration-v1/summary.json
  - python/channel_rans/train.py
  - python/channel_rans/experiment.py
  - python/channel_rans/learner.py
  - python/channel_rans/calibration.py
  - scripts/task35_duration.py
  - tests/python/test_training.py
  - tests/python/test_training_failures.py
  - docs/task-36-training.md
  - DECISIONS.md
  - implementation_guide.md
  - docs/task-61-critic-schedule.md
  - docs/task-61/critic-v1/report.md
  - scripts/task61_critic.py
  - scripts/report_task61_interruption.py
  - scripts/task61_continue.py
  - tests/python/test_task61_continuation.py
  - docs/task-61/combined-v1/report.md
  - docs/task-61/combined-v1/verification.json
ordinal: 61000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-35 calibration found seed-dependent drift and late coefficient collapse despite converged solves. L1/seed2 passes through E_volume about 0.006275 at boundary144 before worsening to16.10 at256. Four critic-actor pairs (L3/L4) worsened outcomes; a higher critic learning rate (F1) did not resolve the seed split. Neither tested additional critic fitting while holding the actor fixed between collection events. The user requests this bounded experiment before returning to TASK-35, which remains In Progress.

Question: does making four critic batch updates before one actor update improve sustained unperturbed physical fitting compared with one critic update before one actor update? This is a training-schedule comparison, not a frozen-dataset experiment or proof of correct critic derivatives: subsequent policies/data differ and the additional replay samples advance the sampling stream.

Current code constraints verified during task creation: Experiment already accepts separate nonnegative actor_updates_per_evaluation and critic_updates_per_evaluation. TerminalLearner exposes independent critic_step/actor_step and separate optimizers/counters; no new learning algorithm is needed. TrainingRun.load rejects unequal counts, and execute samples once per pair then alternates critic/actor. Its audit identifies work by pair. Calibration analysis mostly already groups updates by role; declarations/report text assume equal pairs. Existing duration orchestration requires exact parent Python-source identity, so it cannot simply be reused after changing train.py. Actor-only exports/offline diagnostics already carry separate counters and are not resumable checkpoints.

Scope is the narrow scheduler/configuration/audit extension, its verification, a new immutable bounded campaign, and an evidence report returning the decision to TASK-35. Preserve old equal-count pair ordering, including multiple pairs and zero updates. For the new mode support positive critic count with exactly one actor update per eligible evaluation; reject other unsupported unequal combinations rather than inventing general scheduling semantics. No critic-only startup warmup, changed losses, rates, noise schedule, replay policy, architecture, solver, checkpoint/resume, directional-solve experiment, or automatic tuning. TASK-47 remains separate. Completion means trustworthy evidence, including an inconclusive or negative result, not a requirement that 4:1 wins.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Production configuration and dry-run explicitly support the new critic-first schedule through the existing count fields: K fresh replay batches and K critic updates while actor parameters/version/optimizer state remain unchanged, followed by exactly one actor update using the final critic batch and updated critic. No collection or exploration draw occurs between those updates. Existing equal-count pair ordering and zero-update behavior remain unchanged; unsupported unequal combinations fail before work.
- [x] #2 Audit and failure evidence unambiguously identify each sample, critic substep and actor step, their batch association, evaluation and successful counters. Actor version advances only once per successful actor update. Replay readiness still gates the whole schedule without catch-up. Failure/interruption/storage error after any critic substep stops before further work, retains earlier successful critic work and reports incomplete boundaries honestly; no retry, rollback, partial final export or false resume claim.
- [x] #3 Test-first checks cover K=1 parity, K=4 exact order/fresh batches/final-batch reuse/actor immutability, warmup, equal multiple pairs, zero updates, invalid counts, mid-sequence sampling/critic/actor/audit failures, and unequal-counter final-export/offline-boundary associations. Relevant existing learner/training/failure/replay/snapshot/calibration tests and a short matched CPU-float64 real-solver integration check are reported with commands and honest failures.
- [x] #4 Before outcomes, a new versioned immutable campaign declares four fresh runs: L1 rates actor1e-4/critic1e-3 with schedules1:1 and4:1, each on seed triples35011/35012/35013 and35021/35022/35023, restarting original initialization. Preserve actor/critic[16,16] tanh, fixed log1p(y_plus), sigma.01, batch128/warmup8/capacity32, local returns/volume replay, Adam and all established Re550/N64 target/initialization/action-map/numerical settings. No fresh confirmation seeds. All generated configurations pass production dry-run.
- [x] #5 Budget is four runs times256 attempted training evaluations (1024 training attempts), offline diagnostics0 and every16 through256 (68 attempts total), four separately streamed late coefficient-only draws per noninitial boundary (256 draws total), zero new exploration-screen or late-state solves. Complete runs have249 actor updates; controls249 critic updates/samples and treatments996 critic updates/samples. Manifest declares run order, unchanged failure/saturation review rules, work accounting and missing/unlaunched reporting before execution. No automatic extension or replacement seeds.
- [x] #6 New campaign records current executing source/build/environment/input identities and immutable links to prior evidence without claiming unchanged software. Reuse of initial sigma screening is justified by checked unchanged exploration/model/action-map/physical-input content; incompatible reuse pauses for review rather than silently adding solves. New1:1 controls check coefficient/metric prefixes and completed diagnostic trajectories against original L1 duration evidence; unexplained numerical differences pause interpretation. Original campaigns and their identity checks remain unmodified.
- [x] #7 Report compares matched seeds at every diagnostic boundary and final256, retaining secondary physical metrics, baseline improvement, coefficient ranges/regions, whole-mesh and exploratory saturation, critic loss/action sensitivity, actor/critic gradient norms, replay age/diversity and actual optimizer/solver cost. Distinguish extra samples from independent collected fields, and do not claim fresh replay batches yield directly comparable before/after losses. Apply unchanged TASK-35 feasibility/tie/review rules; best intermediate fit or lower critic loss alone is not success. Expected failures/pauses remain evidence; unexpected software/storage problems require review.
- [x] #8 Document the supported scheduling exception and semantics consistently in D15/implementation guide/training and learner documentation without freezing calibrated defaults. Publish manifest, machine-readable summary, report and artifact identities; return a recommendation to TASK-35 whether4:1 helps, fails or remains inconclusive. Stop before architecture, further tuning or settings freeze; TASK-35 remains In Progress pending review.
- [x] #9 Test-first campaign/report checks cover exact four-run configuration and budget generation, exclusive new output ownership, current-software declaration versus selective prior-screen reuse, changed-input rejection, control reproduction checks, and incomplete/failed/unlaunched accounting. Comparison tests cover unchanged feasibility and 5% practical-tie rules, conflicting seed rankings, saturation review, and lower treatment error without baseline improvement; a relative improvement alone must not be reported as a feasible settings choice.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Verify matched CPU-float64 environment and relevant baseline; inspect existing scheduler, failure, export and calibration contracts.
2. Test first and extend count validation, dry-run scheduling description and audited critic-first K:1 execution while preserving equal-count ordering and stop semantics. Test separate counters and offline boundary associations.
3. Test and implement a thin exclusive TASK-61 campaign declaration/runner/reporter around existing production APIs; declare four fixed runs, budgets, prior-evidence reuse checks, exact control reproduction checks and reporting rules before outcomes.
4. Run focused/full regressions and a short real-solver integration check; update D15/guide/training/learner documentation without calibrated defaults.
5. Declare immutable campaign using final executing source identities; dry-run all configurations, execute bounded runs with unchanged pauses, retain evidence and publish report/summary/ledger.
6. Verify every criterion against recorded evidence, return recommendation to TASK-35 and finalize TASK-61 only if supported. Leave TASK-35 In Progress; no architecture, tuning or freeze.

7. External harness interrupted the coordinator after1800 seconds during second-control reproduction checking. Stop all new experiment work; preserve completed controls/diagnostics, publish read-only postmortem and request user approval for a bounded continuation strategy. Do not rerun the exclusive coordinator, retry completed work, launch treatments automatically or mark Done.

8. User explicitly approved completing the remaining read-only control check and launching both predeclared C4 runs. Add a tested, exclusive linked continuation declaration/worker/report, preserving original manifest/audit/partial report. Pin completed control evidence and unchanged executing software. Perform no control solves or learner restore; finish reproduction check, then launch only C4-s1/C4-s2 from original initialization through existing production APIs. Detach worker from command timeout and monitor it. Preserve all original budgets and pause rules; publish final combined evidence in a new directory and finalize only after verification.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented/tested configurable K:1 schedule through existing fields; equal counts, pair indices, zero work and stop semantics preserved. Dry-run reports mode/counts/final-batch reuse; sample/substep audit and failure schedule context added. Test-first K4 integration initially failed at old equal-count validation. New campaign test initially failed for missing TASK-61 script; one seed-schema fixture mismatch corrected. Focused scheduler/training/failure checks89 passed; scheduler/campaign/calibration checks75 passed including short matched real-solver controls and treatment (9 evaluations each, two updates after warmup8), exact control array/sample/diagnostic reproduction and unequal counters. Full Python suite644 passed under OMP/MKL/OpenBLAS=1, PYTHONPATH=$PWD/build/task34-check/package, TASK25_RUN_SOLVER=$PWD/build/task34-check/run_solver, /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python -m pytest tests/python -q. Existing CPU CUDA-driver warning only; prior duration Ctrl-C timeouts did not recur. Baseline104 relevant checks passed before changes. No C++/learner losses/rates changed. D15/guide/training/learner/calibration docs describe supported exception without frozen defaults. Campaign declaration/execution/evidence publication still pending; no acceptance items checked.

BLOCKER — external command timeout, not numerical failure. Immutable runs/task-61/critic-v1/manifest.json declared before outcomes sha256:f6e9673cbc9d8fa12361a8b53568dcbacb5094cfe8a3b1b2f93b7d9bcc076b98; all four configurations additionally passed actual production dry-run CLI before execution. Coordinator command reached harness timeout1800s and died without a campaign stop event. Both C1 controls completed256 training boundaries +17 diagnostic solves +64 late coefficient-only draws each. C1-s1 persisted exact all256 collection-array/249 replay-sample and17 diagnostic metric/coefficient reproduction against original L1. C1-s2 diagnostics/analysis were complete, but full collection/sample reproduction was interrupted without a persisted check. Read-only postmortem verified exact17 diagnostic metric/coefficient boundaries for both controls; no full C1-s2 prefix claim. Neither C4 treatment launched. No rerun, retry, resume or further campaign solve was attempted. Actual work546 converged solves=512 training+34 diagnostics;9981 accepted/0 rejected steps,115259 nonlinear iterations,996 successful optimizer steps=498 actor+498 critic,128 late draws. Final controls E_volume .19294580531833827 /16.10266694241824, neither feasible. 4:1 remains untested, so recommendation is inconclusive for incomplete evidence, not a negative treatment result.

Published docs/task-61/critic-v1/{report.md,summary.json,manifest.json,artifact-ledger.json,verification.json}; raw evidence runs/task-61/critic-v1. New read-only scripts/report_task61_interruption.py explicitly identifies missing campaign terminal event/external harness observation without changing audits or claiming completion. Test first failed for missing reporter; postmortem/campaign tests18 passed. Final full Python suite645 passed in documented one-thread matched CPU-float64 environment;29/29 CTest and git diff --check passed. Independently checked all7792 new file identities plus8192 Stage1,1996 follow-up and15561 prior-duration identities against original ledgers; all matched. New reporter/tests do not change declared executing package or orchestration script identities. TASK-61 remains In Progress with decision-needed; acceptance items remain unchecked. Request review/approval of a bounded continuation strategy before any remaining launch or further experiment work. TASK-35 remains In Progress; no architecture, tuning, confirmation or freeze.

User authorization received: yes please proceed completing the evidence check and4:1 runs. This resolves the external-timeout review gate only; no repeated solve, budget extension, replacement seed, automatic failure recovery, settings freeze or architecture work is authorized. Original partial evidence remains immutable. Continuation will have its own exclusive declaration/audit and background launch, not resumed learner state.

Approved continuation executed without repeated solves or learner restore. Added tests first for exclusive linked declaration, preserved-control identities, no control relaunch, only unstarted treatment launches, control mismatch blocking, unexpected failure stopping and no continuation retry;7 tests passed. Initial prelaunch check stopped on source_revision only: Backlog CLI had committed TASK-35/TASK-61 records after original declaration. Verified git diff between original/current revisions contains only backlog task files and ALL executing Python/build/environment/input identities are identical. New continuation records this narrow metadata-only revision difference explicitly; original campaign/tools strict checks remain untouched. No run started during that prelaunch rejection. Full Python suite652 passed, existing CPU-autograd CUDA warning only; standalone CTest29/29 passed; git diff --check passed.

Immutable runs/task-61/continuation-v1/manifest.json sha256:76b5cb8fadb134445349f8670d7189e507b974e3406df4fbf7820ca91427533f declared the exact remaining512 training+34 diagnostics+128 late draws, same original configs/settings/seeds, unchanged pauses and explicit user authorization. Detached worker PID2043090 completed normally, exit0/continuation_stop. Both controls independently reproduced all256 collection arrays/249 samples/17 diagnostic metrics+coefficient boundaries. Both C4 runs completed256 evaluations,249 actor and996 critic updates/samples,17 diagnostics and64 late draws each; no failure or persistent saturation. C4 final E_volume seed1 .16641327615065632, seed2 1.3667029214770485, lower than respective controls .19294580531833827 /16.10266694241824 but both worse than baseline .15037852534989893. Relative mitigation is not feasible sustained fitting; no calibrated setting selected. Read-only combined reporter is running separately; final publication/independent verification and acceptance checking pending. Archived7792 partial-campaign files and25749 original Stage1/followup/duration files independently verified unchanged during execution. No architecture, new tuning, confirmation or freeze.

FINAL VERIFIED EVIDENCE — docs/task-61/combined-v1/{report.md,summary.json,manifest.json,continuation-manifest.json,artifact-ledger.json,verification.json} published. Combined report independently rebuilt all analyses, rechecked policy/boundary/substep/batch associations and both complete control reproductions, and compares both seeds at all17 boundaries through256 (34 matched entries). All4 runs completed; all1092 solves converged:1024 training+68 diagnostics,18858 accepted/0 rejected steps,218681 nonlinear iterations,zero unavailable solver work;256 separately streamed late coefficient-only draws;3486 successful optimizer steps=996 actor+2490 critic. Controls249 critic samples/steps each, treatments996 each;249 actor updates per run. All unperturbed mesh saturations zero, no persistent-saturation pause. No extra screening/late solves, fresh confirmation, retry, learner restore, tuning, architecture or settings freeze.

Final C4 errors .16641327615065632 /1.3667029214770485 versus C1 .19294580531833827 /16.10266694241824:13.75%/91.51% relative reductions. Both treatments remain worse than baseline .15037852534989893. Seed2 treatment reaches .006175547 at144 then deteriorates; this intermediate actor is not selected. Predeclared recommendation inconclusive: relative late-deterioration mitigation does not establish feasible sustained settings; selection null. All secondary metrics/coefficient regions/whole-mesh versus exploratory saturation/loss/action sensitivity/gradients/replay age/diversity/cost/commands/exits retained.

Independent size/SHA-256 checks passed for all15571 combined raw identities, all7792 archived partial-campaign identities and all25749 original Stage1/followup/duration identities. Original manifests/audits/reports and strict identity checks remain unchanged. Original interruption remains honestly documented with missing terminal campaign event; the explicitly approved continuation has its own completed stop/exit0. Final full Python suite652 passed; continuation-specific7 tests passed; CTest29/29 passed; git diff --check passed. Only existing CPU-autograd CUDA-driver warning. D15/guide/training/learner/calibration/scheduling docs agree on configurable K:1 support without defaults. All9 acceptance criteria checked against tests/campaign/report/verification evidence. TASK-61 complete; TASK-35 remains In Progress pending user review, with no automatic subsequent work.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
created: 2026-10-12 02:48
---
Specification review: ready for implementation; direct dependencies are completed. Checked current TrainingRun validation, training documentation, calibration analysis/selection, duration orchestration and prior duration evidence. No implementation, tests or campaign solves performed; status remains To Do.

Clarifications for execution:
- Fresh replay batches mean separate sampling calls advancing the owned replay stream, not disjoint records or guaranteed different contents. Final-batch reuse means the actor uses the last critic substep batch without an additional sampling call.
- Supported count combinations are actor=critic=N for any existing nonnegative N, plus actor=1/critic=K for positive K. K=1 uses the existing equal-count path; actor=0/critic>0, actor>0/critic=0 and other unequal combinations remain rejected.
- Planned maxima are 1024 training attempts, 68 diagnostics and 256 separate late draws. Successful complete runs have 249 actor steps; controls have 249 critic steps/samples, treatments 996. Paused campaigns report actual work and missing/unlaunched entries, not fulfilment of these maxima. Preserve existing final-completed-boundary diagnostic handling without additional unapproved attempts.
- “Helps” as a matched-seed relative comparison and “qualifies” under the unchanged baseline/feasibility rules are separate conclusions. TASK-35 plan step 10 and the linked manifest/calibration selection rules supply the 5% tie, zero-error, conflicting-seed and saturation conventions; copy their explicit rules into the new declaration before outcomes. Two reused seeds cannot establish fresh confirmation or settings freeze.
- Campaign construction/reporting checks are now explicit in AC9 so scheduler correctness alone cannot complete the task. No new experimental settings or budgets were introduced.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented configurable positive K critic updates before one actor update with fresh batches/final-batch reuse, explicit dry-run/audit semantics and unchanged equal-count/failure/export behavior. Completed all four predeclared256-evaluation runs after user-reviewed, separately declared continuation of an external timeout; no repeated solves or learner restore. Both controls exactly reproduce original L1 evidence. 4:1 final errors0.1664133/1.3667029 versus1:1 0.1929458/16.1026669 show relative mitigation, but neither beats baseline0.1503785; recommendation inconclusive for feasible settings, no selection/freeze. Evidence docs/task-61/combined-v1/report.md and verification.json. Verified652 Python tests,29/29 CTest,1092 converged budgeted solves,256 late draws,3486 optimizer steps and all15571 combined raw identities plus unchanged archived evidence. TASK-35 remains In Progress; stop before further tuning/architecture.
<!-- SECTION:FINAL_SUMMARY:END -->
