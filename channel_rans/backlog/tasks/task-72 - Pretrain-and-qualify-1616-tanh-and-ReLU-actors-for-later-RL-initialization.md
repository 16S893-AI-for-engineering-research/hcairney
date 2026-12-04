---
id: TASK-72
title: 'Pretrain and qualify [16,16] tanh and ReLU actors for later RL initialization'
status: Done
assignee:
  - '@pi'
created_date: '2026-10-16 00:12'
updated_date: '2026-10-16 01:19'
labels: []
dependencies: []
references:
  - TASK-71
  - python/channel_rans/actor_fit.py
  - python/channel_rans/models.py
documentation:
  - docs/task-71-stage1-results.md
  - docs/task-72-readiness.md
  - docs/task-72-results.md
modified_files:
  - python/channel_rans/actor_pretrain.py
  - scripts/run_task72_pretrain.py
  - scripts/report_task72_pretrain.py
  - configs/task72-pretrain-v1.json
  - tests/python/test_actor_pretrain.py
  - docs/task-72-readiness.md
  - docs/task-72-results.md
ordinal: 71000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Prepare two accurate pretrained actors for later RL initialization: one [16,16] tanh and one [16,16] ReLU. TASK-71 supplied direct-fit tooling and showed that accurate fits at 64 cell centres can still have poor endpoint behaviour. This task replaces fixed-duration final-weight selection with richer spatial coverage, validation-selected checkpoints, and independent final assessment. Unlike TASK-71, the selected fitted weights are intended for later transfer.

Agreed protocol
- Fit C_target(y_plus)=0.4*(1-exp(-y_plus/26)) on 0<=y_plus<=Re_tau, with Re_tau=546.73907 and production coefficient bounds [0,1]. Both actors have two hidden layers [16,16] and input x=2*log1p(y_plus)/log1p(Re_tau)-1. Scaling uses fixed physical endpoints, never fitted sample extrema.
- Run three declared fresh network seeds per activation, using the same seed list for both: six fits total, two selected exports. Initialization is recorded but is not an experimental comparison; no broad initialization/coordinate sweep or unrestricted seed retries.
- Training: 257 uniform whole-channel points and 257 uniform near-wall points (0<=y_plus<=50), including endpoints. Full-batch raw-output loss = 0.5*MSE_whole + 0.5*MSE_near. Overlap between the two regions is intentional; preserve their separate means rather than deduplicating and changing the weighting.
- Validation: interval midpoints of each corresponding training grid; use the identical locations in every fit. Check both raw and applied whole/near RMSE and maximum errors. Score S is the maximum of the four RMSE values (two regions times raw/applied).
- Final assessment: 4,001 uniform whole-channel points, 1,001 uniform near-wall points, and the existing 64 solver cell centres, with whole/near centre errors reported separately. Endpoints may overlap training. These grids are not used for checkpoint selection, seed selection, stopping, or tuning.
- Adam: learning rate 1e-4, betas (0.9,0.999), epsilon 1e-8, zero weight decay, no dropout; fixed learning rate and full-batch updates. Validate at initialization, every 100 updates, and termination.
- Meaningful improvement: S decreases by at least 1e-6 absolute coefficient units from the stored patience reference. Smaller improvements accumulate against that reference; reset the reference and patience only on meaningful improvement. Stop after 5,000 updates without meaningful improvement or at 50,000 updates. Save every new best checkpoint even when improvement is too small to reset patience. Passing the gates alone does not stop training.
- Track best overall and best qualifying checkpoints separately. A checkpoint qualifies on validation only when raw AND applied whole/near RMSE<=0.005 and maximum absolute error<=0.02. Select the lowest-score qualifying checkpoint per fit, then the lowest-score qualifying candidate per activation, using validation only. Freeze a deterministic tie rule before launch (earlier update within a fit, declared seed order across fits is recommended).
- Freeze both activation winners before inspecting final assessment results. Assess/report all six per-fit selected checkpoints; for a fit with no qualifying checkpoint retain its best overall checkpoint as failed diagnostic evidence, not an eligible export. Apply the same error gates on the final whole/near grids and corresponding solver-centre subsets. Report clipping locations/fractions and raw/applied ranges; tiny wall clipping is not independently disqualifying if both error gates pass.
- Not all seeds must pass to deliver a qualified actor, but report seed sensitivity and every failure. If either chosen winner fails final assessment or an activation has no qualifying candidate, pause for review: do not substitute seeds using final-assessment outcomes or silently change settings.

Scope and authorization
Deliver actor-only exports with weights, architecture, exact coordinate/scaling metadata, action bounds, target/domain identity, selected update, seed and training provenance. Verify prediction parity through normal actor input/action handling, not only the task-71 diagnostic wrapper. Future RL starts with fresh critic, optimizer state, replay and counters; pretraining optimizer state may be retained only for provenance/resume of pretraining. No RL runner integration or RL experiments, critic fitting, replay collection, or experimental flow solves are included. Preserve TASK-71 artifacts and production defaults.
Current authorization is TASK CREATION ONLY. No source edits, implementation, training, or experiments are authorized by this task being recorded. Obtain implementation approval and explicit pretraining launch approval before those phases. Numerical fit qualification is not physical validation or evidence that RL will improve or remain stable.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Six reproducible fits use three fresh shared seeds, [16,16] tanh/ReLU architectures, the agreed Van Driest target and identical fixed [-1,1]-scaled log1p(y_plus) input; initialization is recorded without an expanded sweep.
- [x] #2 Training and midpoint-validation grids, separate half-weighted whole/near raw losses, and untouched final assessment grids follow the agreed protocol for every fit.
- [x] #3 Adam settings, validation cadence, 1e-6 accumulated improvement threshold, 5,000-update patience and 50,000-update ceiling are enforced; best qualifying checkpoints are selected rather than automatically taking terminal weights.
- [x] #4 Checkpoint and seed selection use only the declared validation score/error gates and deterministic ties; both activation winners are frozen before final assessment, with no final-result-driven replacement.
- [x] #5 One tanh and one ReLU actor pass raw AND applied RMSE<=0.005 and max absolute error<=0.02 on whole/near final grids and corresponding solver-centre assessments, including physical endpoints in dense assessments; failures block successful delivery rather than silently relaxing gates.
- [x] #6 All six fits are reported, including failed candidates, selected updates, stopping reasons, train/validation curves, raw/applied errors and ranges, and clipping locations/fractions; seed sensitivity and spatial/domain limitations are explicit.
- [x] #7 Two actor-only exports preserve weights, architecture, scaling, action bounds and provenance, and reproduce raw/applied predictions after reload through normal actor coordinate/action handling; no pretraining optimizer, critic, replay or RL counters transfer.
- [x] #8 Automated tests cover scoring/stopping/selection edge cases, final-assessment isolation and export parity; focused and relevant regressions pass without changing production defaults or historical TASK-71 evidence.
- [x] #9 Implementation and launch approvals are recorded before their respective phases; experimental pretraining is separately auditable, with zero experimental flow solves and no RL training or RL runner integration.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Persist exact configuration, seed/initialization identities, commands, software/source identities, selected checkpoints and export metadata in a new task-specific output location.
- [x] #2 Retain all-seed machine-readable results, learning curves, profile/error plots, stop/failure accounting and independent export reload verification; do not present only favourable outcomes.
- [x] #3 Record test commands/results separately from experimental training; state any missing evidence, unsuccessful fits or unresolved limitations.
- [x] #4 Provide a concise results and actor-only handoff document stating that subsequent RL is out of scope and numerical fitting does not validate the physical model.
- [x] #5 Review source changes for narrow scope, preserve previous artifacts/defaults, and verify acceptance criteria against retained evidence before completion.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. After implementation approval, re-read TASK-71, actor_fit/model/action/coordinate/export code and relevant tests; confirm reusable pieces without altering historical artifacts or defaults. Revalidate this agreed plan against the current code.
2. Use test-first development for the analytic target, fixed scaled-log input, whole/near grids and weighting, raw-output loss, and three-seed/six-fit configuration. Keep experimental training separate from automated fixtures.
3. Add validation scoring, overall/qualifying checkpoint retention, accumulated meaningful improvement, patience and hard-budget stopping. Test initial/terminal assessment, tiny improvements, exact patience boundaries, no qualifying checkpoint, and deterministic ties.
4. Add validation-only cross-seed selection, frozen winner records and separate final-assessment/reporting paths. Test that final results cannot influence selection or silently trigger replacements.
5. Provide actor-only export/reload through normal coordinate/action handling. Test raw and applied prediction parity, scaling/architecture/bounds preservation, rejection of incompatible metadata, and exclusion of pretraining optimizer/critic/replay/counters from the future RL initialization payload. Do not add an RL experiment runner.
6. Before launch, audit and reserve three fresh shared seeds; record exact initialization, tie rule, configuration, commands, software identities, output locations and bounded storage estimate/cap. Run focused and relevant regression tests, retain results, and request explicit pretraining launch approval.
7. After approval, execute the six fits outside tests, preferably sequentially, preserving curves, selected/best/terminal states as appropriate, stop reasons and attempt/failure records. Pause on unexpected errors; no hidden retries or seed replacement. Maximum planned training work is 300,000 Adam updates; experimental flow solves remain zero.
8. Freeze the two validation-selected winners, then run separate final assessment for all per-fit selected candidates. Report all seeds, raw/applied profiles and errors, clipping, training/validation curves and limitations. Pause if a winner fails final gates; do not reselect on final evidence.
9. Verify the two actor exports and retained provenance, provide a concise handoff for future actor-only RL initialization, and use the task-finalization workflow before checking criteria or closing the task.

## Implementation approval and current-code review
Current user completion request approves implementation/tests only; retain separate launch gate. Existing ActorCoordinates already supports the exact fixed-endpoint scaled-log schema; reuse it and normal Actor/PhysicalActionMap without modifying defaults. Keep TASK-71 tooling/artifacts unchanged.
1. Add separate actor_pretrain module test-first: declared grids/loss, raw+applied scoring, accumulated patience and deterministic overall/qualifying selection.
2. Add bounded fit fixtures and sequential orchestration with exclusive evidence directories, validation-only frozen winners, separate final assessment, strict actor-only export/reload and no replacement on final failure.
3. Add task-specific frozen configuration, approval-bound launch CLI, provenance/storage/failure records and separate read-only plotting/report command. No flow solver or RL runner integration.
4. Audit/reserve seeds 7200111/7200121/7200131 (zero prior retained matches), measure storage using bounded software fixtures, run focused/relevant regressions and document exact launch commands/config hashes.
5. Request explicit pretraining launch approval before any of the six experimental fits. Task remains In Progress until approved experiments and independent qualification/handoff are complete.

## Implementation readiness freeze — experiments not launched
Configuration configs/task72-pretrain-v1.json SHA256=8f3e9f2e569030f21f18ec52a5f71e2c185dbdbd0fcd0a7151ef0e3d564d27ce; three shared fresh seeds7200111/7200121/7200131; sequential tanh then ReLU; at most300000Adam updates, zero experimental flow solves, no RL integration. Deterministic exact ties: earlier update, then declared seed order. Storage cap536870912bytes(512MiB) across runs/task-72, including retained development fixtures. Measured snapshot18523bytes; conservative combined projection289667568bytes before subsequent small final fixtures/inventory, versus512MiBcap.
Exact pending launch/report commands, artifacts, gates, source identities and approval record format:docs/task-72-readiness.md and runs/task-72/development/inspection-final.json. Prepared launch-pretrain.sh is NOT executed. It requires an explicit user approval record bound to configuration SHA256, absolute output and source hashes before starting. No approval file or runs/task-72/pretrain-v1 output exists. Request user launch approval; task remains In Progress. After approval, execute exact six fits outside tests, assess all selected checkpoints only after freezing winners, audit/reload exports, report all outcomes, and then follow finalization guide.

## Explicit pretraining launch approval — current user request
User: "yes I approve, go ahead and launch". This approves the exact readiness proposal: six sequential tanh/ReLU fits; seeds7200111/7200121/7200131; at most300000Adam updates; 512MiB storage cap; no experimental flow solves or RL training. Historical pending-launch statements are superseded only for this approved launch.
1. Verify current inspection matches frozen config/source/output identities; retain a launch approval record bound to those identities.
2. Execute existing development/launch-pretrain.sh outside tests, preserving process/console/exit evidence; pause on unexpected errors without retry or seed replacement.
3. Generate separate all-seed report after summary; independently audit validation-only selection, stopping, frozen winners, final metrics and actor-only reload parity.
4. If either frozen winner fails, pause for review with all evidence and no substitution. Otherwise write results/handoff and use finalization guide before completing TASK-72.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Current user request "Go ahead and complete backlog task 72" authorizes implementation and tests. Separate explicit pretraining launch approval will be requested after implementation/readiness review; no experiment is authorized by recording this note.

Baseline: 126 passed in18.27s (actor_fit/models/actions/task71_stage2), runs/task-72/development/baseline.log. Expected old CUDA-driver warning only. Prior-use seed audit zero matches (rg exit1), runs/task-72/development/seed-audit.txt. This audits retained checkout only. No experimental training/flow solves.

Implemented separate actor_pretrain module, source/config/output-bound approval CLI and read-only all-seed reporting. Test-first red/green logs retained for grids, scoring/selection, export/fit and orchestration. Focused v2:14passed in11.15s, persistent bounded fixtures (fixture seeds only). Tests cover normal-coordinate/action reload for both activations, independent analytic interpolation fixture, validation-only selection/ties, accumulated patience and boundary reset, missing freeze/hash corruption, failure-blocked delivery, storage pause/no retry and launch refusal. No pretraining experiment, RL training or experimental flow solve has run. Full relevant regressions and operational freeze pending.

Implementation/test readiness handoff complete, NOT task completion. Added separate module, approval-gated launch and all-seed report tooling plus frozen config/tests/docs; only six new source/config/doc files, no production defaults or TASK-71 artifacts modified. Every new best overall/qualifying checkpoint is retained, including tiny gains; separate pointers preserve best qualifying vs overall; patience reevaluated after validation at exact boundary. Final assessment checks identities/hashes and cannot replace frozen winners. Actor-only strict exports preserve exact normal input/action handling; tests verify both raw/applied parity and reject incompatible metadata/weights/payloads.
Evidence:346relevant regression passes in87.73s (regressions-v1.log/.exit and persistent fixtures); final14focused passes in11.00s (final-tests-v2.log/.exit, final-fixtures-v2). Baseline126passes. Existing old CUDA-driver warning only. Test-first red/green logs retained. Raw-output recovery under clipping, full cadence/termination, repeatability, stopping/ties, all-six failure reports/plots, frozen-selection/hash tampering, no final-driven substitution, metadata/export parity, storage pauses/no retry and approval refusal covered. Visual inspection of fixture learning curves passed; fixed analytical interpolation fixture is not experimental training. Relevant regressions include bounded solver SOFTWARE fixtures/fault injection; exact total development binding calls not claimed. Experimental fits=0, experimental flow solves=0, RL training=0.
Retained implementation source copies and software/command identity:development/implementation-v1 and readiness-identity.json. Source/config/output-bound inspection:development/inspection-final.json. Storage measurement uses101-update software fixture, not declared experimental seeds. Initial256MiB provisional cap raised before launch freeze to512MiB to include~106MiB persistent regression fixtures plus~171MiB conservative experiment estimate; no scientific protocol changes and no evidence deletion. Integrity inventory artifact-sha256-readiness.txt verified fully; accounting in runs/task-72/final-accounting.json. git diff --check and new-file whitespace checks passed; source additions are narrow.
Missing evidence is explicit: six actual fits, frozen experimental winners, all-six independent final results, two qualified actor exports and final scientific handoff. No experimental acceptance criteria checked, no terminal status/final summary. Await separate explicit pretraining launch approval, as required by the task.

Pre-launch check: fresh inspection exactly matches frozen source/config/output identity; no source changes since tested readiness. Explicit user launch approval now retained in runs/task-72/launch-approval.json; configSHA256=8f3e9f2e569030f21f18ec52a5f71e2c185dbdbd0fcd0a7151ef0e3d564d27ce. Existing346regressions and final14focused tests remain applicable. Exact launch wrapper unchanged. No experimental fits run before this approval record.

Approved pretraining launched with unchanged wrapper; PID/process/console evidence retained under runs/task-72. First two tanh fits completed50000updates each and have validation-qualifying checkpoints; third tanh in progress. This is validation progress only: final assessment remains untouched until all six fit results and frozen winners are recorded. Expected CPU CUDA-driver warning only so far; no retries, unexpected errors, flow solves or RL work.

APPROVED PRETRAINING COMPLETE. User separately approved "yes I approve, go ahead and launch" before execution; unchanged config/source/output-bound approval retained. Launch/report/audits all exited0. All6declared fits and all6selected checkpoints qualify on both validation and independent final gates. Actual294100completedAdam updates,0failed updates,0unexpected failures,0retries/replacements,0experimental flow solves,0RLtraining. Elapsed1030.1673s. Validation winners frozen before final assessment: tanh seed7200111/update50000 and ReLU seed7200131/update50000. No outcome-driven replacement; ReLU seed7200111 has smaller worst final RMSE than selectedReLU but higher validationS and was NOT substituted.
All-seed stop/selection: tanh three50000ceilings; ReLU7200111completed44100patience(selected43500,lastmeaningfulreference39100); ReLU7200121completed50000(selected48500); ReLU7200131completed50000(selected50000). Raw and applied gates all pass. Selected tanh worst finalRMSE9.0913787e-5,maxerror1.9465375e-4; selectedReLU worst finalRMSE2.3510708e-4,maxerror1.2723850e-3. ReLU clips only physicalwall on densegrids(1/4001whole,1/1001near); no centres clip. Tanh has no final clipping. Full per-grid errors/ranges/locations retained.
Evidence:docs/task-72-results.md is results/actor-only handoff; readiness updated with current approval/completion banner while preserving historical freeze. runs/task-72/pretrain-v1 contains manifest/source/input copies, same train/midpoint grids,2947curve rows,2400new-best checkpoint versions,initial/overall/qualifying/selected/terminal states,frozen winners,all-six profiles/final results,12exploratory PNGs,summary/work ledger and twoactor-only exports. Visual inspection of selectedReLU profiles and selectedtanh learning curves passed. Normal physical-coordinate/action path used, no TASK71 diagnostic wrapper. Exact bounds/scaling/target/architecture/provenance preserved. Exports contain no optimizer/critic/replay/RLcounters; futureRL needs fresh state and remains out of scope.
Independent no-step/no-solve audits development/launch-v1/audit.py and audit-validation.py PASSED:2430checkpoint reloads,2947curve-derived score/qualifying/stopping reconstructions,24NumPy-final-grid checks,8independent exportreload-grid checks,12input/source-copy hashes; additional9600train/validationgrid assessments and2400independenthalf-weightedrawloss checks for all2400new-best checkpoints. Largest metric discrepancy2.78e-17,loss6.94e-18. Both exports reproduce raw/applied profiles bitwise. Existing346relevant regressions and14finalfocused tests apply to exact unchanged launch sources; source hashes verified. Test commands/results and bounded solver SOFTWARE fixtures remain separate from experiment work; exact total development binding calls not claimed.
Finalization guide read; objective evidence verifies AC1six-fits/initialization identities,AC2independentgrids/loss audit and finalisolation,AC3checkpoint/Adam/patience reconstruction,AC4validation-only frozen selection/no substitution,AC5allfinalgates,AC6allseedreport/curves/clipping/ranges/failures,AC7strictactor-only exports and normalpathreload,AC8focused/relevanttestlogs and unchangeddefaults,AC9separateapprovals/auditabletraining/zerosolves/noRL. DoD1exact config/seed/source/software/command/state metadata,DoD2allseedprofiles/curves/plots/reloads/accounting,DoD3separatetests and explicit scientificlimits/no missingfits,DoD4resultsandactor-onlyhandoff,DoD5narrowsourceadditions/preservedhistoricalartifacts and evidence-basedreview all verified.
Integrity/storage:10171inventory entries verified,10174retained files includinginventory/log/accounting,174835391bytes(166.74MiB) under536870912cap. No evidence deletion. InventorySHA256=065611b09ad0ef2d032d3f89f835ab9c27eca83931a6b0f74e1980ce5300ae70. Scope/accounting:development/launch-v1/final-accounting.json; inventory artifact-sha256-completed.txt. Whitespace checks passed; only task-specific new source/config/tests/docs and readiness-status update, production defaults/TASK71 evidence unchanged. This is numerical qualification, NOT physical validation or evidence that subsequent RL improves/remains stable; no further experiments authorized.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed all6approved actor fits:294100Adam updates in17.17min,0failures/retries/flow solves/RLtraining. All6validation-selected checkpoints pass independent raw+applied whole/near/dense/solver-centre gates. Frozen winners:tanh7200111/update50000,ReLU7200131/update50000; two actor-only exports reload bitwise through normal coordinate/action handling. Independent audits verified2430checkpoint reloads,9600train/validationgrid checks,2400rawloss checks,24finalgrid checks and8exportreload checks;346regressions/14focused tests pass. All-seed results/handoff:docs/task-72-results.md; artifacts:runs/task-72/pretrain-v1. Verified10171inventory entries;166.74MiB below512MiB cap. Production defaults/TASK71 unchanged; fresh critic/optimizers/replay/counters required for future RL. Numerical fitting is not physical validation; no RL integration or further experiments authorized.
<!-- SECTION:FINAL_SUMMARY:END -->
