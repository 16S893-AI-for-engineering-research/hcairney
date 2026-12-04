---
id: TASK-62
title: 'Test 8:1 and 16:1 critic-first schedules for sustained physical fitting'
status: Done
assignee:
  - '@pi'
created_date: '2026-10-12 14:04'
updated_date: '2026-10-12 15:16'
labels: []
milestone: m-5
dependencies:
  - TASK-61
references:
  - docs/task-61/combined-v1/report.md
  - docs/task-61/combined-v1/summary.json
  - docs/task-61/combined-v1/verification.json
  - docs/task-61/combined-v1/artifact-ledger.json
  - docs/task-61/combined-v1/manifest.json
  - docs/task-61/combined-v1/continuation-manifest.json
  - docs/task-61-critic-schedule.md
  - scripts/task61_critic.py
  - scripts/task61_continue.py
  - python/channel_rans/train.py
  - python/channel_rans/calibration.py
  - tests/python/test_critic_schedule.py
  - tests/python/test_task61_campaign.py
  - tests/python/test_task61_continuation.py
  - docs/task-62/critic-v1/report.md
  - docs/task-62/critic-v1/summary.json
  - docs/task-62/critic-v1/manifest.json
  - docs/task-62/critic-v1/artifact-ledger.json
  - docs/task-62/critic-v1/verification.json
  - docs/task-62-critic-schedules.md
ordinal: 62000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Purpose and evidence
Follow up TASK-61 by asking whether 8 or 16 critic updates before each single actor update prevent late deterioration and produce repeatable final physical improvement. This is extra critic fitting with the actor held fixed, NOT 8 or 16 critic-actor pairs.

Read docs/task-61/combined-v1/report.md, summary.json, verification.json, artifact-ledger.json and both linked manifests. TASK-61 completed 1:1 and 4:1 on two existing screening seed triples. Final E_volume (lower is better): 1:1 = 0.19294580531833827 / 16.10266694241824; 4:1 = 0.16641327615065632 / 1.3667029214770485; baseline = 0.15037852534989893. The reductions are encouraging but neither 4:1 final actor beats baseline. Seed 1 initially worsens then recovers; seed 2 reaches about 0.006176 at boundary 144 then deteriorates. All solves converged and unperturbed mesh saturation was zero. Lower critic loss, convergence and best intermediate error are not success or proof of reliable actor-update directions.

## Review and scope
User requested this task and an implementation plan for review, not immediate implementation or experiment launch. Leave To Do and await explicit approval of this recorded protocol/plan before implementation. After approval, declare all four runs together and run C8-s1, C8-s2, C16-s1, C16-s2, subject to the existing failure/review pauses. There is no additional discretionary tuning or automatic extension. Return evidence to TASK-35, which remains In Progress; do not change or freeze its defaults.

Production already supports any positive K critic updates followed by one actor update. Reuse it through a thin new campaign/report wrapper; no new learner or solver algorithm is intended. Fresh replay batches are separate sampling calls, may overlap, and do not provide independent newly collected physical fields. Ratios change replay stream advancement and subsequent policies/data; this is not a frozen-dataset experiment.

## Fixed design
Four fresh runs: K={8,16}, each on initialization/exploration/replay seeds 35011/35012/35013 and 35021/35022/35023. Restart original saved initialization; actor-only artifacts are not resumable checkpoints. Preserve L1 actor rate 1e-4, critic rate 1e-3, actor/critic [16,16] tanh, log1p(y_plus) without extra scaling, fixed sigma 0.01, batch 128, warmup 8 complete evaluations, capacity 32 complete evaluations, local terminal returns and volume-probability replay without additional loss weighting. Preserve Adam betas [0.9,0.999], epsilon 1e-8, zero weight decay, no clipping, identity reward scaling and no critic-only startup warmup. Preserve Re550 (Re_tau=546.73907), N64 one-sided tanh mesh a=2, established target/projection, C=clip(C_raw,0,1), original model initialization and fixed saved C=0.4 velocity for solves, and all established numerical controls. Inherit exact resolved inputs/settings from TASK-61 rather than rebuilding approximately equivalent inputs.

Per run: 256 attempted training evaluations; unperturbed offline diagnostics at 0 and every 16 through 256 (17 attempts for a complete run), final completed boundary for incomplete evidence under existing rules without duplicate solves; four separately streamed coefficient-only exploration draws per noninitial diagnostic boundary (64 for a complete run), no training RNG consumption. Complete runs have 249 actor steps: C8 has 1992 critic steps/samples, C16 has 3984. Four-run maximum: 1024 training attempts + 68 diagnostics = 1092 solver attempts, 256 late coefficient-only draws, 996 actor + 11952 critic = 12948 successful optimizer steps if complete; zero new exploration-screen or late-state exploration solves. All development/integration-check solves must be separately identified and budgeted before execution; they are not campaign evidence.

Reuse existing 1:1/4:1 controls and initial sigma screen only after content/build/environment/input and raw-evidence identity verification. Do not rerun controls by default. If reuse is incompatible or evidence is missing, stop and request a separately budgeted decision; do not silently expand to eight fresh runs. Preserve all original campaigns, audits and reports. New campaign and report directories must be exclusive and versioned.

## Fresh-session starting points
Read TASK-61 and TASK-35, docs/task-61-critic-schedule.md, docs/task-35-calibration.md, docs/task-36-training.md, DECISIONS.md D8/D15 and the relevant implementation guide sections. Inspect python/channel_rans/{train,experiment,learner,calibration}.py; scripts/task61_critic.py and task61_continue.py; tests/python/test_critic_schedule.py, test_task61_campaign.py and test_task61_continuation.py. Prior raw evidence lives under runs/task-61/critic-v1 and runs/task-61/continuation-v1; combined published evidence is docs/task-61/combined-v1. Verify availability instead of assuming paths remain valid.

Known matched environment: /home/hcairney/miniforge3/envs/channel-rans-dev/bin/python; PYTHONPATH=$PWD/build/task34-check/package; TASK25_RUN_SOLVER=$PWD/build/task34-check/run_solver; OMP_NUM_THREADS=1, MKL_NUM_THREADS=1, OPENBLAS_NUM_THREADS=1; CPU float64. Inspect source/build identities and local changes before refreshing build-local Python files. TASK-61 final verification was 652 Python tests and 29/29 CTest checks. The previous coordinator hit an external 1800-second command timeout during evidence checking; use a recorded detached worker with logs/PID/exit evidence, not a long foreground harness call. Detachment is not permission for retry, resume or recovery.

## Interpretation and exclusions
Compare every matched diagnostic boundary against both existing schedules and between 8:1/16:1; emphasize seed-1 recovery and seed-2 post-144 deterioration. Preserve TASK-35 final feasibility, mean final E_volume comparison, <5% practical-tie and zero-error conventions, conflicting-seed review and successive >10% volume-weighted whole-mesh saturation review. State the exact inherited formulas before outcomes. Distinguish relative mitigation from final baseline feasibility; no least-bad or best-intermediate setting selection. Two reused screening seeds are preliminary, not fresh confirmation, optimality or physical validation. A promising result only supports a proposed separately approved fresh-seed confirmation.

No learning-rate/architecture/replay/exploration changes, held-out tuning, new directional-solve diagnostics (TASK-47), checkpoint ranking (TASK-37), resume (TASK-38), replacement seeds, threshold changes, automatic budget extension, additional tuning or settings freeze.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Before implementation or launch, explicit user approval of this review-ready protocol/plan is recorded. Before outcomes, an immutable linked manifest declares exactly C8-s1/C8-s2/C16-s1/C16-s2, their order, fixed settings/seeds, full numeric budgets, measurement/selection/review rules, exclusive outputs and current executing source/build/environment/input identities. All four configurations pass production dry-run.
- [x] #2 Existing TASK-61 1:1/4:1 raw evidence and original sigma screen pass independently recorded content/size/hash, boundary/counter and compatible executing-content/input checks before reuse. Metadata-only revision differences may be explicitly documented only after unchanged relevant content is verified. Any other unexplained incompatibility pauses for review; no new controls or screen solves are automatically launched and no prior evidence or stricter checks are modified.
- [x] #3 Approved fresh K=8/16 runs execute through the production loop from original initialization, with K separately sampled critic updates while actor parameters/version/optimizer state remain fixed, then one actor update using the final critic batch and updated critic. No collection/exploration occurs between updates; replay readiness gates the entire schedule without catch-up. Audit proves batch/substep/counter associations and exact complete-run counts (249 actor; 1992 or 3984 critic/samples).
- [x] #4 Campaign work stays within 1024 training + 68 diagnostic attempts, 256 late coefficient-only draws and zero new initial-screen/late-state solves. Complete runs have 17 unperturbed diagnostics and 64 late draws each. Diagnostics use the fixed original velocity, correct saved unperturbed actor/boundary/counters, consume no training RNG, and perform no replay admission or optimizer work. Missing/failed/incomplete/unlaunched evidence and actual work are reported rather than claiming intended maxima were completed.
- [x] #5 Existing failure contracts and review pauses are preserved: no retry, redraw, rollback, replacement seed, learner restore or partial final-actor success claim; successful earlier critic work remains recorded. Expected failed runs remain visible under inherited rules; diagnostic failure, unexpected software/storage error, unexplained reproduction differences or successive >10% whole-mesh saturation halt applicable work and require review before further launches. External interruption is honestly recorded; continuation needs separate explicit approval and declaration. Detached launch retains commands, PID/logs and reliable terminal/exit evidence.
- [x] #6 Report and machine-readable summary compare all four schedules per seed at every available matched boundary and final 256, retain final E_volume/baseline improvement and secondary physical metrics, coefficient regions/ranges, separately identified whole-mesh/exploratory/sampled saturation, critic loss/action sensitivity, actor/critic gradients, replay ages/diversity, solver work, optimizer/sample counts and elapsed subprocess/diagnostic time. Different batches/later policies are not presented as comparable before/after critic losses or independent collected fields; total time is not mislabelled optimizer-only cost.
- [x] #7 Assessment applies unchanged final-feasibility and <5% practical-tie/zero-error/conflicting-seed rules, distinguishes benefit versus 4:1 and 1:1 from baseline qualification, and discusses late deterioration and diminishing returns from 8:1 to 16:1. Best intermediate fit, lower critic loss or converged solves alone cannot select settings. No qualifying/incomplete/conflicting evidence produces an explicit inconclusive/review outcome; fresh confirmation is only proposed, not run.
- [x] #8 Test-first campaign/report checks cover exact configs/budgets/counts, K=8/16 ordering/final-batch reuse/actor immutability, inherited failure behaviour, reuse rejection, exclusive outputs, missing evidence, all-schedule comparison and relative improvement without feasibility. Focused/regression checks and a separately prebudgeted short real-solver integration check are documented. Publish report, summary, manifest and SHA-256/size artifact ledger with independent verification; return recommendation to TASK-35 and stop before further tuning/architecture/confirmation/freeze.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 All acceptance criteria are verified against retained objective evidence, or an explicit approved terminal negative/inconclusive outcome; partial campaign work stays nonterminal pending review unless the user accepts the bounded incomplete outcome.
- [x] #2 Relevant Python regressions, standalone CTest checks and git diff --check are run in the verified matched environment; exact commands/results and unresolved failures are recorded without weakening settings/tolerances or claiming physical validation.
- [x] #3 New raw configurations, actual policies, solver/update/replay/audit evidence, commands/exits, diagnostics and linked control provenance are retained and independently checked; prior evidence is verified unchanged.
- [x] #4 The task plan and implementation notes record approval, actual execution, deviations and verification. Handoff report explains limitations and the next user decision; TASK-35 remains In Progress, all defaults and later-stage review gates remain unchanged.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Approved by user instruction "Go ahead and complete backlog task 62"; original fixed protocol, budgets and review gates remain unchanged.

1. Verify TASK-61/TASK-35 context, exact inherited inputs, matching executing package/build/environment content and unchanged original raw/screen evidence. Record repository revision differences only after relevant content equality; preserve all original checks and artifacts.
2. Test first and add scripts/task62_critic.py as a thin declaration/production-CLI/diagnostic/report wrapper, plus a detached worker. Test exact configs/budgets, K8/K16 actor immutability/final-batch reuse, inherited failures, reuse rejection, missing evidence, exclusivity and four-schedule assessment. No learner/solver changes.
3. Run the separately prebudgeted two nine-evaluation K8/K16 real-solver checks (22 attempts including diagnostics), focused/full Python regressions, standalone CTest and git diff --check in the matched CPU-float64 environment. Identify development work separately from campaign evidence.
4. Declare immutable runs/task-62/critic-v1/manifest.json and all four production dry-runs before outcomes. Inherit exact TASK-61 settings and inputs, changing only critic count, experiment identity and exclusive output paths. Declare C8-s1/C8-s2/C16-s1/C16-s2 in that order,1024 training+68 diagnostic attempts,256 late coefficient draws, zero new screen/late solves and exact counts/rules/identities.
5. Launch once through scripts/task62_worker.py detached with command/environment/PID/log/phase-exit/terminal records. Perform offline diagnostics and evidence checks before each next launch; stop on inherited review gates with no retry/resume/replacement or extension.
6. Publish docs/task-62/critic-v1/{report.md,summary.json,manifest.json}. Compare all four schedules at all34 matched seed/boundary rows and final256; distinguish baseline feasibility from relative benefit, discuss late deterioration and 8-to16 returns, and retain all physical/coefficient/gradient/replay/work/time measures. Independently rebuild analyses, rescore raw profiles, verify saved actor/action and fixed-velocity associations and prior content, then seal the final SHA-256/size ledger after worker exit.
7. Return the evidence-linked recommendation to TASK-35 without changing its In Progress status, defaults or later gates. Finalize TASK-62 only after objective verification; propose but do not run fresh-seed confirmation, further tuning or freeze.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approval recorded: "Go ahead and complete backlog task 62" explicitly authorizes the recorded seven-step protocol and four-run bounded campaign. Required review pauses remain binding; no extra tuning, controls, continuation or confirmation authorized.

Development-only solver budget declared before checks: up to 200 attempts across focused/regression schedule checks (including existing K4/paired failure tests), plus 22 attempts for two explicit K8/K16 nine-evaluation integration runs with two diagnostics each. These temporary checks are software evidence, never campaign evidence. Campaign remains capped at 1092 attempts, 256 coefficient-only draws; zero new screen/late-state solves.

Additional development/regression ceiling declared before full-suite execution: up to 10000 real solver attempts per full tests/python pass (at most two passes), plus 29 standalone CTest executables. Exact pytest commands/results identify this development work separately; this conservative ceiling is not campaign evidence or permission to rerun campaign cases.

Baseline 48 focused TASK-61 checks passed. Test-first TASK-62 budget check failed for missing scripts/task62_critic.py. New thin tooling reuses unchanged production learner/solver and shared diagnostics; K8/K16 schedule checks cover actor parameters/Adam state/version immutability and final-batch reuse. First explicit short integration consumed 22 temporary solves (9 training+2 diagnostics per ratio); its later regression rerun is charged to the previously declared 200-attempt focused/regression ceiling, not additional campaign work. Final focused run:38 passed. Prior evidence verification passed:15571 TASK-61 raw files plus8192 original screen-campaign files size/SHA-256,68 diagnostic actor/boundary/counter links and249/996 control samples/critic counts. All declared executing package/build/environment/input content matches. Original HEAD-only check rejects later commits of already-executing uncommitted TASK-61 code; new wrapper records both revisions and all committed paths after exact content equality, without changing any original tool/check/evidence.

Full matched regression667 passed (199.46s),29/29 standalone CTest passed, git diff --check clean. No source/build refresh needed; all package files already identical. Immutable runs/task-62/critic-v1/manifest.json declared all four fresh runs and exact inherited settings/formulas/budgets/counts/review rules before outcomes; all four actual production CLI dry-runs exit0. Detached scripts/task62_worker.py launched once with exclusive command/environment/PID/stdout/stderr records, no automatic retries or continuation. Worker will run declared cases in order, retain terminal result and publish report only; campaign remains nonterminal until evidence reviewed.

Both C8 runs completed256 training boundaries,17 diagnostics and64 late draws without a review pause. Final E_volume: C8-s1 .021927767198711007; C8-s2 .011936535783777135 (baseline .15037852534989893). These preliminary outcomes do not select/freeze settings; worker continues only the predeclared C16 cases. Added independent archive verifier with raw-profile rescoring, saved actor/action parity, fixed original initial velocity and diagnostic no-training-work checks. Its independent hash/size test passed; second and final prebudgeted full-suite pass668 passed (202.96s), existing CPU-autograd CUDA warning only. Initial667-pass log preserved. CTest remains29/29.

All four runs completed with worker terminal exit0 (PID2543158). Actual campaign work1092 converged solves=1024 training+68 diagnostics,256 late coefficient-only draws,12948 successful optimizer steps=996 actor+11952 critic; zero new screen/late-state solves and no review pause/retry/resume. C16 final E_volume .08463981444916582/.06561417416748924; C8 .021927767198711007/.011936535783777135. Both ratios improve over baseline in both seeds; unchanged mean/tie rules provisionally favor C8. Doubling8-to16 worsens both final errors, but both ratios retain late deterioration/oscillation. Fresh confirmation is proposed only, not run; no defaults/settings freeze. Report published and explanatory trajectory/cost assessment added; original campaigns/reports untouched. Independent raw/profile/actor/archive verification launched detached under runs/task-62/verification-v1 with command/PID/log/exit evidence; final AC/DoD checks remain pending verification.

Independent detached verification completed exit0 in377.11s (PID2572444; runs/task-62/verification-v1 retains command/environment/PID/stdout/stderr/exit). Rebuilt machine summary exactly, independently rescored all68 new raw profiles, verified every saved actor/action/boundary/counter and fixed-original-velocity association, diagnostic no-training-work and256 training snapshots per run, exact inherited configs and successful actor/critic/sample counts. Sealed15598 final artifacts by independent SHA-256/size after worker exit; rechecked15571 prior TASK-61 raw files and8192 original screen files unchanged. The original reporter ledger was a snapshot before its own terminal logs; final sealing records its SHA and replaces only the NEW task report ledger, leaving all prior ledgers/checks/evidence untouched. Immutable manifest hash c8ddc8a9808717193a51c8b45ef1b11e2577e613ec9b21eda83f40a9dfdbfc61 matches pre-outcome launch, worker-start and campaign-start audit identities. Final ledger hash2d6b1af55f167862b75f6eec17c0b358d29bdc49fb09c04dd7b306f3a4fe5084; verification.json records all checks. All original/new orchestration source hashes match declarations; repository package hashes match executing build content. 668 final Python checks,29/29 CTest, final independent-hash check and git diff --check passed; no unresolved failures or numerical-setting/tolerance changes. All four campaign runs complete, no retry/resume/replacement/extension or mandatory review pause. Evidence/recommendation returned to TASK-35, which remains In Progress; no defaults/freeze/fresh confirmation or later-stage work performed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed the approved four-run8:1/16:1 critic-first study through unchanged production learning/solving. All1092 solves converged; exact1024 training+68 diagnostics,256 late coefficient draws,996 actor+11952 critic steps. Existing controls/screen verified unchanged and reused without solves. Both ratios improve final E_volume over baseline in both reused screening seeds;8:1 gives.0219277672/.0119365358 versus16:1.0846398144/.0656141742 and baseline.1503785253. Unchanged final-feasibility/mean/tie rules recommend8:1 provisionally, but late deterioration/oscillation persists, so only separately approved fresh-seed confirmation is proposed. Report/summary/immutable manifest/final ledger/independent verification published at docs/task-62/critic-v1. Independent verification rebuilt analyses, rescored68 profiles and checked15598 final artifacts plus all prior raw/screen evidence. Final668 Python tests,29/29 CTest and git diff --check passed. TASK-35 remains In Progress; no defaults, further tuning, architecture, confirmation or settings freeze.
<!-- SECTION:FINAL_SUMMARY:END -->
