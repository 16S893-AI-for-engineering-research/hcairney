---
id: TASK-049
title: Enable local live rewards and prepare eight level2 critic/reward cases
status: Done
assignee:
  - '@pi'
created_date: '2026-11-04 01:50'
updated_date: '2026-11-04 03:18'
labels: []
dependencies: []
references:
  - configs/live_Re550_level2_dsm_actor_11bins_txe1/
  - runs/t45-smoke-001/
  - configs/dsm-pretraining-level2-critic-pi5-eta-convert.toml
  - scripts/convert_pretrained_actor.py
  - scripts/slurm-live-minimal-txe1.sh
  - docs/task049-results.md
  - artifacts/task049-smoke-6156251-check.json
  - artifacts/task049-smoke-6156251-audit.json
documentation:
  - docs/actor-critic-conversion.md
  - docs/live-run.md
  - docs/returns.md
  - docs/training-reporting.md
  - docs/restart.md
type: feature
ordinal: 52000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user wants a controlled eight-case comparison using the existing level2 DSM-pretrained pi5 actor: critic observations eta, pi5, pi5_eta and pi10, each paired with global_volume or local_bin absolute-error training rewards. The existing configs/live_Re550_level2_dsm_actor_11bins_txe1/ pair is the pi5_eta/global_volume baseline. Keep actor weights and other production settings consistent so critic observations and training reward are the intended differences. Live training currently fixes global_volume/absolute despite lower-level local_bin support. Global-volume absolute error remains the common comparison and best-behavior selection measure, independent of the training reward. This is configuration and live-objective support, not the broader scientific pilot/analysis work in TASK-029/TASK-030. Production execution is excluded. One bounded pi10+local_bin smoke is sufficient, but requires an explicit user review and launch approval after its concrete settings and budget are presented; this task is not launch authorization.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Live configuration can select global_volume or local_bin with absolute error; omitted selection preserves existing global_volume/absolute behavior, and invalid selections reject clearly.
- [x] #2 The selected training objective is carried consistently through preparation, generated collection settings, native collection, episode labels, admission/replay, learning and checkpoint/resume compatibility. Incompatible objective changes reject rather than silently relabel or mix replay.
- [x] #3 Reporting and best-observed behavior selection continue to use global-volume absolute error for both training rewards. Run metadata and reporting clearly distinguish the training objective from the common comparison measure.
- [x] #4 Tests independently verify local-bin absolute-error row labels by bin, unchanged global-volume labels and reporting, invalid/mismatched settings, and persistence/resume consistency. Existing live configurations remain compatible.
- [x] #5 Two reproducible critic-contract conversions produce pi5 and pi10 artifacts from artifacts/dsm-pretraining-level2-actor.json, preserving exact actor weights/predictions and provenance without refitting. Reuse the existing eta source artifact and pi5_eta converted artifact. No reward-specific actor artifacts are created.
- [x] #6 Seven new live.toml/charles_ig.in pairs plus the retained baseline cover exactly {eta,pi5,pi5_eta,pi10} x {global_volume,local_bin}, all absolute error. Each pair has unique run/environment identities, a fresh output directory, matching generated-include path and correct actor artifact; no existing run outputs are overwritten.
- [x] #7 Production pairs preserve baseline physics, shared precursor restart, mesh/reference/11-bin mapping, seeds, critic hidden layers/activation, pi5 actor and optimized execution, 100 episodes, episode/sampling schedule, 100 critic and 10 actor updates, replay, budgets and checkpoint/export settings except where a validated compatibility requirement is documented for review. pi10 critic runs prepare required filtered gradients.
- [x] #8 A fresh finite pi10-critic/local_bin smoke configuration is based on the inspected runs/t45-smoke-001/ baseline without modifying its evidence. Its checks cover filtered-feature collection, independent local row labels, real critic/actor updates and subsequent policy use, global-volume reporting, finite completion and resource limits; no additional global-volume smoke is required.
- [x] #9 MANDATORY USER REVIEW GATE: before launching the pi10+local_bin smoke, present the exact resolved configuration, source flow/build/artifact identities, build and launch/check commands, CPU/GPU allocation and idle/exclusivity checks, finite episode/step/time/memory/output/attempt budgets, expected artifacts and pass/fail checks. Stop and obtain explicit user approval before any smoke solver launch; document that approval and do not infer it from task creation or implementation approval. Any expensive rebuild also requires a declared budget and separate approval.
- [x] #10 After approval, execute only the approved bounded smoke using a compatible rebuilt solver, retain commands/results and independent checks, and report failures or blocked checks honestly. Without approval, leave execution explicitly blocked; do not claim the smoke passed from CPU tests.
- [x] #11 Production preparation/training remains gated on successful precursor completion and verification of runs/precursor_Re550_level2_dsm_actor_11bins_txe1/solver/final.03000000.sles at STEP 3000000. No production case is launched under this task; provide reviewed submission/resume/check guidance and prerequisites for later explicit approval.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect baseline, live collection/admission/reporting and restart contracts; run CPU baseline tests.
2. Add validated live [returns] selection (global_volume/local_bin, absolute only), propagate it through frozen collection and admission, preserve common reporting and checkpoint compatibility; add independent CPU/native-header tests.
3. Convert the level2 actor critic contracts to pi5/pi10 without fitting; add seven production pairs and one fresh finite pi10/local_bin smoke based on t45-smoke-001. Verify exact actor preservation and settings parity without production preparation.
4. Add bounded smoke evidence checks and a review packet with resolved settings, input/build identities, exact proposed commands, resource budgets and pass/fail criteria. Run CPU regression checks only.
5. Stop at mandatory user review: no solver launch, expensive rebuild, production preparation or training. Leave execution explicitly blocked pending separate approvals.

User clarification: preserve configs/live_Re550_level2_dsm_actor_11bins_txe1/ settings, including SYNC_INTERVAL 500 and CONDITIONAL_PROBE, across all eight production cases. Document production resume as unsupported; defer changing these settings or extending native restore. Keep checkpoint/export settings unchanged; smoke retains inspected sync-1/no-probe settings.

User approved the documented CPU-only build on this turn. Verify review pins and fresh paths, submit exactly one 4-CPU/16-GiB/30-minute build attempt, inspect source copies/binaries/CUDA units/dependencies without launching the solver, record concrete final identities and return for separate smoke approval. No production preparation or execution.

User approved one fresh compilation retry on debug-gpu. Preserve failed attempt 6155604; use fresh v2 native/solver directories with unchanged CUDA/compiler/architecture settings and 4 CPUs/16 GiB/30-minute budget, no GPU computation. Check the pinned compiler before source copying/build, inspect any resulting solver without executing it, and return for separate smoke approval.

User approved the single reviewed pi10/local_bin smoke and checks, with conditional closeout only if everything passes. Verify final source/binary/config pins and freshness; submit one debug-gpu job (4 CPUs/16 GiB/one V100, 4 episodes/16 steps, 300-second launcher and 10-minute job caps, 8-GiB output/512-MiB log limits); run independent CPU checker; inspect resource/learning/checkpoint evidence. No automatic retry or production execution. Close only on verified acceptance criteria; otherwise retain evidence and report blocked checks.

Explicit smoke approval was received after build/identity review. The single approved job 6156251 completed; independent source/label/learning/checkpoint/resource checks and supplemental saved-replay audit passed. Document consumed identities and verification limits, then close TASK-049 under the user conditional closeout instruction. No further solver execution or production preparation is authorized.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Partial implementation, stopped for user clarification before proceeding: live [returns] validation and propagation to frozen collection/admission, native collector objective validation, explicit reporting metadata, and CPU restore coverage for both rewards and eta/pi10 critics are implemented. Focused CPU checks: 45 passed (excluding launcher-child tests), native objective validator 8 passed with documented CPLUS_INCLUDE_PATH. No solver launch, expensive rebuild, production preparation, or historical evidence changes. Baseline regression before changes: 187 passed / 1 timing-sensitive launcher cleanup_error failure (boundary_timeout rather than cleanup_failure).
Blocking compatibility decision: retained production charles_ig.in uses SYNC_INTERVAL 500 and CONDITIONAL_PROBE. Inspected selected solver cti_solver_ig_gpu.cu:6285-6290 rejects LOCAL_RESTORE unless sync_interval==1 and ndp==nsdp==0 (no probes), with no stats/training dumps. TASK-049 permits documented validated compatibility exceptions, but changing baseline synchronization and removing probe output is material; asking user whether to apply these consistently to all eight production pairs or preserve baseline and explicitly mark resume unsupported. Seven pairs, conversions, smoke configuration and review packet are not yet created. Execution remains unapproved and blocked.

User explicitly chose to preserve the named production baseline and document resume as unsupported, deferring a fix. This approval changes neither the smoke-launch gate nor the expensive-build approval requirement.

Recorded the user-approved production resume limitation in docs/actor-critic-conversion.md and docs/restart.md, plus comments in the named baseline inputs. Parsed TOML and comment-stripped CFD directives compare exactly with HEAD: no baseline settings changed. Added seven matching production pairs, pi5/pi10 conversion TOMLs and generated artifacts (CPU-only; no fitting), plus the fresh t49-smoke-001 case. Matrix/exact-weight/prediction checks pass. Focused regression: 353 passed in 154.90 seconds; CPU preparation of the real smoke artifacts with a non-launching /bin/true process placeholder also passes (no production preparation). The earlier baseline timing-sensitive launcher test passed on this regression. Still no expensive rebuild or solver launch.

Implementation is now at the user review gate. docs/task049-review.md and docs/task049-review-inputs.json contain the production resume decision, exact proposed smoke settings/source hashes, retained build identity, separate proposed build/launch/check commands and finite budgets. Current native/solver build cannot launch local_bin; smoke points to a fresh, intentionally absent target. No build or smoke has been approved or run. Build proposal: one CPU-only attempt, 4 CPUs/16 GiB/30 min/8 GiB outputs. After build approval and successful inspection, final rebuilt executable/native/source identities must be presented for separate launch approval. Proposed smoke: one V100, 4 CPUs/16 GiB, 4 episodes/16 steps, 300-second launcher/10-minute job caps, 8 GiB output/512 MiB logs, no automatic solver retry.
Final expanded CPU regression: 392 passed in 283.98 seconds across live, local labels, native validator, restore, reporting, admission, replay, learning, conversions, matrix, connected resume/preflight/segments and update diagnostics. bash -n and git diff --check pass; 62 current review input/script pins reverified. Native CUDA/solver integration and actual smoke/resource checks remain unverified. AC2/8/9/10 remain unchecked pending the approved native smoke and/or final post-build launch review. Task remains In Progress, not Done. Production result.json and expected final STEP3000000 flow are currently absent; production remains blocked. No existing run evidence or production settings were changed.

Explicit build-only approval received: user said "actually, go ahead and run the build, check the solver and return to me before launching the smoke". Approved limits are those in docs/task049-review.md: one build attempt, debug-cpu, 4 CPUs, 16 GiB RAM, 30 minutes (1700-second command timeout), no GPU, 8 GiB new output/512 MiB logs. Smoke launch remains NOT approved.

Approved build-only attempt submitted as Slurm job 6155604 using the exact reviewed command: debug-cpu, 4 CPUs, 16G RAM, 30-minute job limit, 1700-second command timeout, no GPU, no retry. Actual node d-5-1-1. FAILED exit 1:0 after 23 seconds during CMake CUDA compiler identification: /usr/local/pkg/cuda/cuda-12.9/bin/nvcc was not an existing compiler tool on that CPU node. Batch MaxRSS=75860K. No native library or solver executable was produced, so fresh solver CUDA/symbol/dependency checks are blocked, not passed.
Evidence retained in artifacts/task049-build-6155604/ (build.log, copied-sources.json, allocation.txt, accounting.txt, node.txt, inspection.json), artifacts/task049-build-approval-6155604.json and docs/task049-build-6155604.md. All 62 review input hashes and retained executable hashes remain unchanged. All 562 copied source files still match originals. New build payload approximately 25 MB, within budget. Smoke output runs/t49-smoke-001 remains absent; no smoke preparation/launch, GPU test or production execution occurred.
The single approved build attempt is consumed. Failed build directories are retained and must not be cleared or reused. Stopped for user review rather than resubmitting on another node or substituting a compiler. A new attempt requires explicit approval, confirmed compiler availability on the allocation, and fresh output paths. docs/task049-review.md now reflects this failure. Smoke-launch approval remains absent and task remains In Progress.

Explicit retry approval: user said "yes I believe compilation should happen in a debug-gpu node. can you retry compilation and return to me before launching the smoke run?". One additional build-only attempt on debug-gpu; retain original 6155604 evidence. Same 4-CPU/16-GiB/30-minute/1700-second command, 8-GiB output/512-MiB log limits. No GPU allocation requested and CUDA_VISIBLE_DEVICES will be empty; compilation only. Smoke remains unapproved.

Approved debug-gpu build-only retry submitted as Slurm job 6156147 on d-7-5-2: COMPLETED exit 0:0 in 166 seconds, 4 CPUs/16 GiB, no GPU requested/allocated, CUDA_VISIBLE_DEVICES empty. CUDA 12.9.41/GNU 13.3.0. Batch MaxRSS 1789852K (~1.7 GiB), final build/evidence ~541 MB, log 309439 bytes, all within the approved 30-minute/1700-second/8-GiB/512-MiB limits. Attempt 6155604 and original sources/binaries remain preserved. No further build attempt submitted.
New solver: build/charles-task049-sm70-cuda129-v2/src/BFM_RL_HC_TEST/charles_ig_gpu.exe, SHA256 9b140a9f70004f084875c6760c38291ecef5ba32e7f914e503edfaf2d895289b. Native archive SHA256 8ee7e7df338dc39ccfc11437b68ba83dda0d5a5bb594f14e9b541011249ca709; adapter archive bf94d5167e3d936fbf2c9a0ad435265247d50155400278f445802b2e8356d2ee. Source digest unchanged: 823700a8b85e913596ad10408755b8947993735ac628b2134bde7c1cf649035a.
Non-executing inspection passed: solver has 33 matching sm_70 ELF/PTX units, native archive 2; required collection/filtered/episode/checkpoint symbols defined; objective validator header compiled and local-bin validation message linked; all ldd dependencies resolve to CUDA/OpenMPI/system libcrypto under reviewed environment. The archive listing parser initially rejected its member headings; only the five verified known headers were removed for parsing, raw listings retained, no source/build change. All 562 copied sources still match originals. All 62 original review pins matched before updating only the smoke TOML executable path to the successful v2 build (plus comments); all other resolved smoke settings unchanged.
Evidence: artifacts/task049-build-6156147/, artifacts/task049-build-approval-6156147.json, docs/task049-build-6156147.md; final concrete config/build/input pins in docs/task049-launch-review.json. Focused post-build CPU checks: 13 passed in 28.37 seconds; bash -n and git diff --check pass. Transient du/CMake scratch-file race may stop the shell size observer; supplemental race-tolerant supervisor sampled the final build portion, all observed/final sizes in budget. Documented polling limitation rather than claiming uninterrupted telemetry.
STOPPED before smoke as requested. No solver execution, GPU fixture/test, smoke preparation or launch, or production preparation/execution occurred. runs/t49-smoke-001 remains absent. Actual allocated GPU compatibility/idle checks and native integration are still unverified until separately approved smoke. Task remains In Progress at launch-review gate; AC2/8/9/10 remain unchecked.

Explicit smoke approval received: user said "yes go ahead and proceed with the smoke run and checks. if everything works, go ahead and close out the task". Approval applies to the exact final configuration and built solver in docs/task049-launch-review.json, one smoke attempt and the previously reviewed limits. Conditional task closeout is authorized only if all required checks pass; production remains excluded.

Approved smoke job 6156251 completed on d-7-5-2: Slurm COMPLETED exit 0:0 in 141 seconds; timed launcher step 137 seconds; learner and solver exit 0 with clean non-escalated cleanup. Exactly four episodes/16 steps ended at STEP2000016/TIME148.9822086105634. One allocated V100 UUID GPU-590cd023-ff31-c1a2-8267-e0afba042725, four CPUs/16 GiB; both idle checks found no processes, zero utilization/used memory. Driver580.178.04/CC7.0/free memory passed. No retry or additional global smoke. Explicit approval and exact command: artifacts/task049-smoke-approval-6156251.json.
Independent CPU checker PASSED exit0 in29.08 seconds, RSS213248KiB, under300-second/4-GiB limit: 1536 rows, filtered pi10 sources, independent per-bin local labels, full-population temporal sums within input-derived bounds, warmup exclusion/policy ordering, three critic and three actor updates with nonzero finite gradients, later deployed base versions0,0,1,2, common global-volume reporting/best selection and final checkpoint. artifacts/task049-smoke-6156251-check.json/log/time.txt retain results.
Supplemental read-only saved-state audit PASSED: all four384-row replay episodes retain exactly the independently reconstructed float32 local labels (11 distinct bins), matching objective identities/settings and actor/critic dimensions; actual actor weights changed; persisted updates/baseversion3 and episode1 common-measure winner agree. Final checkpoint000004 manifest a713b08a8cfaa3a9f45e6d3817d3a6f2f73da3a124eb1be07ef7485889fd5bec. Audit/evidence hashes in artifacts/task049-smoke-6156251-audit.json. All67 final input/build hashes and executed source/executable identities match review after the run.
Resources within limits: job cgroup peak2152591360 bytes, sampled GPU peak1334MiB, sampled total output peak365315130 bytes, log peak384222 bytes;68GPU/68storage samples; wrapper logs report no telemetry/storage failure and both wrapper exits0. Full evidence in artifacts/slurm-6156251 and runs/t49-smoke-001/segments/segment-000000.
CPU tests: prior expanded392-test regression passed. Post-smoke static input test exposed its obsolete always-absent smoke-path assumption; reproduced failure then changed only that test to verify distinct identity/path, retaining actual launcher freshness/reuse rejection. No numerical/solver/source code changed. Broad post-smoke regression hit330-second harness limit before completion with no reported assertion failure; NOT claimed as complete. No leftover pytest process. Focused follow-up including static cases and all remaining resume/update-diagnostic groups:42 passed in164.63 seconds; logs/time retained. git diff --check passes.
Closeout record docs/task049-results.md maps all11criteria to evidence; main review/live/conversion docs now link actual results. Consumed smoke README prevents reusing identity. No production case was prepared or launched; original baseline settings remain preserved, production resume unsupported/deferred, precursor STEP3000000 verification and later explicit production approval still required. No scientific-validity/useful-learning/long-run/production-resume claim and no new follow-up task. User conditional closeout requirements are satisfied.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-11-04 02:24
---
Ready for user review of the separate proposed build budget in docs/task049-review.md. Smoke launch is not authorized; concrete rebuilt identities require a second launch review after an approved build.
---

author: @pi
created: 2026-11-04 02:46
---
Build-only attempt 6155604 failed before compilation: pinned CUDA compiler unavailable on debug-cpu node d-5-1-1. No solver to inspect and no smoke launched. Returning to user; no automatic retry.
---

author: @pi
created: 2026-11-04 02:58
---
Build-only retry 6156147 succeeded and solver inspection passed. Ready for separate smoke-launch review using docs/task049-launch-review.json and docs/task049-build-6156147.md. No smoke launch is approved or performed.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Enabled live global_volume/local_bin absolute training rewards with consistent collection/admission/replay/persistence and unchanged global-volume reporting/selection. Added exact pi5/pi10 critic-contract conversions, seven production pairs plus the retained baseline, and one bounded pi10/local_bin smoke. Explicit build/retry/smoke approvals retained. Smoke job6156251 completed four episodes/16 steps with1536 independently checked rows, three critic/three actor updates, later updated-policy use and a verified final checkpoint. Independent checker and saved-replay/resource audit passed; prior392 CPU tests and final focused42 tests passed, with the incomplete330-second broad rerun documented honestly. Results: docs/task049-results.md. No production launch; baseline settings preserved and production resume remains unsupported/deferred.
<!-- SECTION:FINAL_SUMMARY:END -->
