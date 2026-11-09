---
id: TASK-066
title: Qualify single-node CMA with separately approved short solver runs
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-06 08:47'
updated_date: '2026-11-09 04:30'
labels:
  - cma
dependencies:
  - TASK-065
references:
  - docs/task066-qualification.md
  - build/task066/review/specification.json
documentation:
  - docs/implement_cma_training.md
  - docs/episodes.md
  - docs/returns.md
  - docs/task027-pressure-history-gap.md
type: task
ordinal: 69000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Verify the assembled CMA path on actual CharLES workers, where CPU fixtures cannot establish solver ordering, flow continuity, or concurrent execution behavior. Use one short single-node CMA campaign interrupted and resumed, plus short RL and precursor regressions against the same integrated canonical executable. Four independent one-rank CMA workers share two GPUs (two workers per GPU), covering both distinct-GPU execution and GPU sharing without a separate one-worker campaign.

The discussion approves the qualification design and settings for preparation only. MANDATORY APPROVAL GATE: after preparation, present the exact executable/build identity, input paths/hashes, configurations and commands, score-comparison tolerance, interruption trigger, placement and bounded resource/wall-time/output limits. Record explicit user approval of that final run specification BEFORE ANY REAL SOLVER EXECUTION, including RL and precursor checks. This task update does not authorize solver runs.

Scientific improvement claims, duration/convergence studies, independent best-policy validation, GPU-sharing benchmarks, production training, and multi-node qualification remain separate follow-up work. Pressure-history investigation/correction is out of scope; retain the existing documented limitation without changing solver behavior.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Before any real solver execution (CMA, RL or precursor), present and record explicit user approval of the final exact executable/build identity, input paths/hashes, commands/configurations, numerical comparison tolerance, interruption trigger, placement and bounded CPU/GPU/RAM/wall-time/output/cleanup limits. Discussion-level agreement and example settings are not execution authorization.
- [ ] #2 One CMA campaign uses population 8, sigma0 0.001, seed 17, two total generations, fixed DT 0.00005, initial warmup 2 steps, ordinary warmup 1 step and collection 3 steps. Four independent one-rank workers, two per GPU on one node, span repeated candidate installations: initial warmup replaces ordinary warmup on each fresh/resumed worker; later evaluations use ordinary warmup; the candidate remains fixed through each evaluation. No separate one-worker campaign is required.
- [ ] #3 Retained boundary evidence demonstrates continuous flow across policy changes, collection-statistics reset without flow reset or forced RHS/field refresh, and no extra flow steps while waiting or stopping. Candidate/assignment identities, step/sample counts and unchanged field bytes across installation are checked exactly; existing CMA timing checks remain unchanged.
- [ ] #4 At least one collection window has independent float64 retained-field score calculations agreeing with the validated bin summary and reported positive volume-weighted absolute profile error within a justified tolerance fixed before solver execution. Evidence covers warmup/imported-state exclusion and time averaging before spatial reduction; recomputing only from the same bin summary is insufficient. Comparison failures stop for review rather than triggering retries or tolerance relaxation.
- [ ] #5 The approved four-worker campaign demonstrates independent concurrent workers on distinct GPUs and two independent environments sharing each GPU, isolated outputs, valid assignment/snapshot identities, no multi-rank conflation, and complete CMA generation updates. Retain per-worker evidence of repeated evaluations and waiting/stopping behavior.
- [ ] #6 Complete generation 1, interrupt during generation 2 after some but not all scores have been accepted using a reliable controlled trigger, and resume to the same two-generation total target. Restore a valid committed CMA checkpoint, launch new workers from the approved ordinary precursor flow restart with initial warmup, preserve old segments/evidence, and reevaluate all of generation 2 without mixing partial pre-interruption scores. Resume restores optimizer state, not prior worker flow histories.
- [ ] #7 Against the same integrated canonical solver executable, a 7-step precursor check (1 settling step plus two 3-step collection windows) verifies fixed actor, settling/imported-state exclusion, exact window counts/identities, collection reset with flow continuity, finite summaries/scores, readable final ordinary restart with expected step/time, and clean owned-process completion. A 16-step RL check (four episodes of 1 warmup plus 3 collection steps) uses compatible established smoke learner settings to verify accepted training rows/episode-policy identities, warmup exclusion, at least one finite real learner update and subsequent boundary-safe policy installation, continuous flow, retained completion/learner outputs, no CMA activation, and clean solver/MPI/learner shutdown. Relevant automated regressions also pass. The CMA interruption case verifies interrupted cleanup without terminating unrelated processes; separate interrupted RL/precursor runs are not required unless failures warrant review.
- [ ] #8 A retained qualification report links final run approval, settings, build identity, exact commands, logs, boundary traces, candidate/assignment records, independent score calculations, generation checkpoints, resume and regression evidence. Separate implementation correctness from scientific validity; retain the existing pressure-history limitation without investigating/correcting it or claiming historical trajectory equivalence, physical convergence, learning quality or untested cases passed.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Each required qualification case has retained evidence and a recorded result; unavailable or failed required cases keep the task incomplete rather than being waived by CPU tests.
- [ ] #2 Approval details, exact run/reproduction commands, numerical comparison tolerances, and output locations are recorded for handoff.
- [ ] #3 Any discovered out-of-scope defects or studies are reported for separate tracking; no multi-node support, throughput promise, or production/scientific validation is implied.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
## Agreed preparation scope — no solver execution authorized
1. Inspect current worktree build/configuration and existing writers/checkers. Use cma-development in channel_sgs-cma and its isolated native/in-source solver outputs. Read docs/build-charles.md before builds, pass explicit development CHANNEL_SGS_ROOT/CHANNEL_SGS_BUILD, verify development imports, and keep the shared environment read-only. Do not modify the original checkout or active precursor inputs/outputs/builds.
2. Prepare inputs from the completed original-checkout run ../channel_sgs/runs/precursor_Re550_level1_dsm_actor_11bins_direct_width0p1_txe1_3m, read-only: retained inputs/actor.json (original dsm-pretraining-level2-actor.json), inputs/mapping.json, inputs/reference.json, original mesh ../channel_sgs/mesh/level1/restart.mles, and solver/final.05000000.sles. Verify existence/readability/content identities. Its recorded final restart is STEP 5000000, TIME 298.98140852404634; fixed DT is 0.00005. Use the canonical executable from this development worktree, not the original run executable. Put all new outputs in fresh development-worktree locations.
3. Prepare one CMA campaign with population 8, sigma0 0.001, seed 17, two total generations, initial warmup 2, later warmup 1, collection 3. Place four independent one-rank workers on two GPUs, two per GPU, in one shared single-node allocation. Configure a reliable controlled interruption after the generation-1 checkpoint and some accepted generation-2 scores; no manual timing race. Resume to target 2, not two additional generations, reloading the same approved ordinary precursor flow restart and initial warmup on new workers. Partial generation-2 work is discarded and reevaluated; this is optimizer resume, not continuous flow recovery across process restart.
4. Reuse existing field writers where suitable. Add only narrowly enabled observation code needed for boundary step/time/candidate identities, collector counters and exact before/after-install flow/prepared-field comparisons. Retain post-step velocities for one scored collection window with enough warmup/boundary context to verify sample exclusion. Observation must not change advancement, reset flow or force RHS/field refresh. Add an independent Python score checker and relevant automated tests. Fix a justified float64 score-comparison tolerance from retained precision/reduction order BEFORE execution; do not select it from observed solver differences. Keep exact identity/count/unchanged-byte checks and existing CMA timing checks.
5. Prepare short sequential regressions using the same integrated executable, fresh outputs and one of the allocated GPUs: precursor 1 settling + [3,3] windows (7 steps); RL four episodes of 1 warmup + 3 collection (16 steps). Check RL actor/critic compatibility and reuse established smoke learner thresholds that exercise a real update and subsequent installation. Stop for user review if incompatible inputs require a material design change. No separate interruption scenarios for these regressions are planned.

## MANDATORY STOP FOR FINAL RUN APPROVAL
6. Present the exact executable/build identity, input paths/hashes, final configurations and reproduction/launch commands, predetermined score tolerance and other comparison rules, controlled interruption trigger, worker/GPU placement, proposed CPU/GPU/RAM resources, wall-time/step/cleanup limits and aggregate output limits. Record explicit user approval in this task BEFORE any CMA, RL or precursor solver execution. Do not infer authorization from this planning update. Return for review if preparation reveals a solver-behavior change, incompatible RL inputs, a material evidence-design change or larger budget requirement. No further user design choice is currently outstanding; this final run approval remains required.

## Only after explicit approval
7. Execute the approved CMA start/interruption/resume sequence and the 7-step precursor and 16-step RL regressions, retaining logs and evidence. Use the CMA interruption to check owned cleanup and protection of unrelated processes. Stop on comparison/failure/budget mismatch for review; do not automatically retry or relax tolerances.
8. Produce a criterion-by-criterion qualification report with retained paths/commands/results and limitations. Unavailable/failed required cases keep the task incomplete. No pressure-history correction/investigation, historical trajectory equivalence, convergence, scientific quality, throughput or multi-node claims.

## Solver-test partition constraint
Use the debug-gpu partition for all real solver qualification tests: CMA start/interruption/resume and the short RL and precursor regressions. The user is already using the normal GPU allocation for other jobs; do not request normal GPU-partition resources or interfere with those jobs. Check debug-gpu availability and partition limits during preparation, and include the exact debug-gpu allocation request in the final approval specification. If the required two-GPU single-node placement or bounded tests cannot be supported there, stop and ask rather than silently switching partitions or changing the design. This partition choice does not bypass the mandatory approval gate before solver execution.

User-approved clarification: preserve CHANNEL_FORCE_DIRECT for CMA and precursor; use established CHANNEL_FORCE_PI smoke forcing for the 16-step RL check, retaining the selected actor, mesh, ordinary flow restart and common integrated executable. No direct-forcing RL checkpoint extension is in scope. Preparation and CPU tests only until final exact run approval.

Preparation handoff: docs/task066-qualification.md and build/task066/review/specification.json now hold the final proposed run specification. Specification SHA256 31098bcb49e97e3b010cbbabfaf2355ad6ff87772a8de97a8b2f4359b771c6d4; all 747 pins rechecked. Proposed single-node request: debug-gpu, d-7-2-1, 8 CPUs, 64 GiB RAM, two Volta GPUs, 45 minutes. CMA uses its normal thin launcher/cleanup, with no new resource supervisor, GPU-memory polling or watchdog; fixed step/writer counts and a hard inherited 64 MiB per-file limit bound planned output, with a 4 GiB aggregate check after each stage. Existing RL/precursor safeguards remain unchanged. Stop here for explicit user approval bound to this specification before any GPU allocation or real solver execution. No acceptance criteria or Definition of Done items are checked by this preparation-only handoff.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User discussion agreed the minimal qualification design and preparation settings recorded in the plan: one four-worker/two-GPU CMA campaign with interruption/resume, plus short precursor and RL regressions. Repeated evaluations on the four workers replace the former separate one-worker campaign requirement. The user requested this task update, explicitly including the final approval gate before actual runs. No implementation, build, allocation or solver execution is authorized by this documentation update; task remains To Do. No further design decisions are presently needed; exact execution specification and resource/output limits still require explicit final user approval. Pressure-history work is excluded; carry its existing limitation into the report only.

User additionally selected debug-gpu for solver qualification because their normal GPU allocation is occupied by other jobs. Preserve unrelated running jobs. No allocation requested or solver execution started by this update.

Preparation started at the user's request; stopped for clarification before code changes, builds, allocation requests or solver execution. Confirmed cma-development with an initially clean worktree; shared-environment Python imports resolve to channel_sgs-cma/src. The selected actor has a supported pi5 5-8-8-1 actor and eta critic. Required retained inputs exist. debug-gpu is UP, has two Volta GPUs per node and a two-hour maximum; idle nodes were reported at inspection (not a reservation).
Blocking regression-design decision: the selected precursor human input uses CHANNEL_FORCE_DIRECT, but managed RL preparation unconditionally emits LOCAL_CHECKPOINTS (src/channel_sgs/live_run.py), and native/include/channel_sgs/solver_collection.inc rejects LOCAL_CHECKPOINTS without CHANNEL_FORCE_PI. Thus reusing the selected direct-forcing input for RL would fail before stepping. Do not silently change forcing, omit mandatory checkpoint handling, or expand solver/checkpoint support. Asked the user whether to keep direct forcing for CMA/precursor and use the established PI-forcing smoke input for the 16-step RL regression, with the same selected actor, mesh/restart and integrated executable. Final run approval gate remains unconsumed; no solver qualification evidence exists.

User explicitly approved the forcing split: direct forcing for CMA/precursor and PI forcing for RL. This resolves the input-design blocker but is not authorization to execute solvers.

Preparation completed up to the mandatory final approval gate; no real solver invocation or GPU resource request occurred. Added opt-in CMA assignment/counter/PID/device/monotonic traces, retained post-step velocity capture plus imported/warmup context, exact existing 15-array flow/prepared-field audits across install/result waits, and detailed precursor step tracing. Normal disabled paths do not emit these qualification files. Added a deterministic owner-side interruption after exactly one accepted generation-2 score, using the ordinary SIGINT/owned cleanup path, plus independent normalized/floor-aware float64 retained-field scoring and qualification check/approval helpers. No solver advancement, pressure-history, candidate refresh or numerical timing behavior was changed.
Copied and hashed the selected original-checkout actor/mesh/flow/mapping/reference/forcing inputs read-only. Actual restart STEP 5000000/TIME 298.98140852404634 confirmed; supported pi5 5-8-8-1 actor/eta critic confirmed. CMA/precursor retain direct forcing; user-approved RL variant uses established PI forcing with SYNC_INTERVAL 1, common selected actor/restart/executable, smoke learner thresholds and independent source-row checks. Final configs, generated batch request/commands, CPU-only preparation, fixed numerical comparison rule and cleanup/output limits are retained under build/task066/review/ and documented in docs/task066-qualification.md. Runtime allocation validation has not been bypassed.
Isolated clean canonical build succeeded in CPU-only debug-gpu job 6197188 (4:06, peak reported RSS 1839236 KiB; no requested GPU). Executable SHA256 3fc1dc121e35816a30978df0185a34ce2bac11d9c72e829b265cabc22ce16736. Explicit development CHANNEL_SGS_ROOT/CHANNEL_SGS_BUILD used; original checkout builds and shared Python installation unchanged. ldd/CUDA ELF/PTX inspections retained. Target suite: 138 passed with 10 initially optional compiler skips; separately enabled host+nvcc timing fixtures: 47 passed/no skips. Broader RL/precursor/cleanup/CMA suite: 433 passed (job 6197196). Final score/approval/containment checks: 7 passed. Controlled interruption/resume substitute-process cases, including population 8/four workers/two simulated tokens: 2 passed. Counts overlap; these are not actual solver/GPU qualification results. Earlier environmental/test/checker failures remain in intermediate logs; the initial independent-score normalization omission was corrected against the documented golden/floor fixture before any execution.
Final specification SHA256 31098bcb49e97e3b010cbbabfaf2355ad6ff87772a8de97a8b2f4359b771c6d4, 747 hashes verified at handoff. No approval.json or runs/t66-* execution directory exists. Task remains In Progress, all actual-run criteria pending. User approval of the forcing split does not authorize this final specification. Pressure-history limitation retained without investigation/correction; no physical convergence, learning quality, throughput, historical trajectory or multi-node claim.
<!-- SECTION:NOTES:END -->
