---
id: TASK-036
title: >-
  Add fixed-actor settling runs with measurement windows and ordinary restart
  output
status: In Progress
assignee:
  - '@openai'
created_date: '2026-11-01 17:13'
updated_date: '2026-11-01 23:23'
labels: []
dependencies:
  - TASK-025
  - TASK-035
references:
  - docs/live-run.md
  - docs/actor-pretraining.md
  - docs/collection-diagnostic.md
  - docs/task027-pressure-history-gap.md
documentation:
  - docs/returns.md
  - docs/device-returns.md
type: feature
ordinal: 39000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to run a chosen pretrained actor long enough to develop the flow, inspect profile errors after a fixed settling period, and save a useful initial condition for fresh training. They also need to take that saved flow, choose the same or another supported actor, and settle again without editing a bespoke script.

Agreed workflow: ordinary mesh/flow restart -> fixed actor -> positive settling period -> consecutive measurement windows -> ordinary final flow restart. Settling and window lengths are configured in solver steps; each window has a fixed length chosen before execution. Reuse the existing collection/scoring implementation and optional COLLECTION_DIAGNOSTIC feature. This is a learner-free run, not training with updates disabled.

The output is an initial condition, NOT an exact-continuation checkpoint. Use ordinary solver startup and final restart writing, retaining the registered state those paths normally support and rebuilding derived calculations normally. The user accepts restart transients and no uninterrupted-trajectory equivalence. Fresh training uses the existing raw-restart route, an explicitly selected actor, fresh learner state and ordinary warmup. A specified settling/warmup duration does not prove physical convergence.

Out of scope: training-start packages or manifests, prepared-field companions, special saved-tail restoration, source-run compatibility matrices, cross-run Python/build/version equality gates, new training import/resume modes, automatic precursor recovery, new actor types/physics, pressure-history fixes, plots, automatic settling/window selection, and production or long-run scientific qualification. Keep existing actor/input/device validation and existing training/checkpoint behavior; recording provenance is not a new cross-run compatibility restriction.

This task completely replaces the earlier package design. The full pre-rewrite task, including its old criteria, plans, approvals and notes, is preserved byte-for-byte in docs/task036-superseded-task.md (SHA256 306b6b90dce014e7a556afc7cbce525c58342ba3aaf5b78edac24fe8bbab647b). docs/task036-opening-audit.md and docs/task036-implementation-plan.md are superseded historical documents, not implementation prerequisites. The plan below is self-contained. This update authorizes task/document revision only; runtime implementation remains for a subsequent implementation session and actual solver execution needs a newly approved bounded campaign.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Provide precursor-prepare CONFIG and precursor-run PREPARED_ROOT through the existing channel_sgs CLI. One configuration selects the pretrained actor, mesh/flow starting state, scoring mapping/reference, fresh run/output identity, positive settling_steps, a nonempty list of positive window_steps, and execution/resource settings. Reject zero/negative/noninteger counts, overflow and unusable inputs clearly. Preparation starts no solver or GPU work and records resolved settings; no per-actor script editing is required.
- [ ] #2 Use ordinary supported single-rank CUDA, fixed-DT solver startup from an explicit mesh/flow restart, including the original TASK-023/025 case. A previous successful precursor's ordinary final restart is accepted through the same input route, with an explicitly selected same or different supported actor. Apply normal actor/mesh/restart/executor validation, not a producing-actor or producing-software equality requirement. Preserve available registered state through ordinary startup; do not add a new history-restoration format or silently change initialization algorithms.
- [ ] #3 Install the selected actor for ordinary startup before settling and keep its deployed weights fixed through all configured steps: zero parameter noise, no actor/critic updates, no learner process, dummy learner, replay, optimizer or tracked training-row requirement. Supported actors/executors retain their existing validation and limits; this task does not add arbitrary network types.
- [ ] #4 Advance exactly settling_steps + sum(window_steps) steps from the actual source STEP/TIME. Exclude all settling steps and the initial state from measurement. Windows follow consecutively without extra settling, flow resets or history resets; reset only measurement counters/accumulators between windows. Give each window a stable identity/index and retain the completed window/actor context at its endpoint. No accepted measurement interval is omitted or counted twice.
- [ ] #5 Share existing collector, scoring, terminal-summary and collection-diagnostic code rather than implementing another scorer. Extend its execution context for learner-free windows without changing live-training behavior. Use all scored owned cells and the existing bin/reference/floor contract, time averaging before spatial averaging/error, and existing arithmetic. Add no training objective; squared diagnostic returns remain diagnostics.
- [ ] #6 COLLECTION_DIAGNOSTIC N remains optional and is set only in human-managed charles_ig.in, with the existing positive-integer syntax. No TOML cadence override or human input rewrite. When enabled, write collection-diagnostic.csv in the fresh precursor output directory at every N accepted measurement steps within each window and at that window's final endpoint exactly once. Reset cumulative averaging/cadence only for the next window. Support cadence 1, non-dividing cadence and cadence longer than a window. Use the shared CSV schema/empty conventions, actual actor/window identity and empty training-only fields. No instantaneous-diagnostic feature is required.
- [ ] #7 Always write and flush one final profile/error summary per completed window, including window identity, actual step/time endpoints, accepted duration/count, actor identity and bin/global results. Final diagnostic readouts agree with these summaries under the existing arithmetic contract. With diagnostics disabled, no collection-diagnostic.csv is created, but all final summaries and successful final restart output remain required. Document positive errors versus negative returns; do not silently combine windows into a purported converged baseline.
- [ ] #8 After the final window, finish normal solver processing and save an ordinary final flow restart through the normal solver writer. Report success and the actual restart path/STEP/TIME only after successful solver exit and basic output validation at the expected endpoint. No prepared.bin/prepared.json, package commit marker, special capture boundary or exact saved-tail replay is required. Leave original inputs and previous outputs unchanged. Interrupted runs, write failures or missing/invalid final restart output are failures, not successful initial conditions; retain available diagnostics and mark output incomplete.
- [ ] #9 Demonstrate that the final flow restart can be used directly as RESTART input by existing fresh live training, with an explicitly supplied pretrained actor and ordinary warmup. No package extraction/import command or change to live-resume semantics. Fresh learner/replay/optimizer/counters are initialized by the existing fresh-training path. Document normal restart transients and do not claim equality with an uninterrupted trajectory.
- [ ] #10 Preparation and execution use fresh output ownership, protect against launching a prepared run twice, and preserve source files. Validate a finite step schedule, output/storage reservation and workflow memory needs; execution also has finite total-process wall-time, host/GPU memory and output limits with bounded cleanup of owned processes. Keep applicable device availability/capability guards. Record current actor/input/build identities for traceability and prepared-run checks, not as a requirement to match the run that produced an ordinary restart. No automatic retry or precursor resume.
- [ ] #11 Automated CPU/native tests cover configuration failures, fixed weights/no learner, minimum-one settling, unequal consecutive window lengths and exact boundaries, optional diagnostics, cadence edges, independent known-history scores, unconditional summaries, normal restart success/failure handling, reused ordinary restart with a selected actor, resource/ownership failures, and unchanged live-training diagnostics. Separately approved short actual solver checks cover (1) fixed-actor precursor producing summaries/final restart and (2) ordinary fresh training starting from it. Verify actual step accounting, fixed actor, diagnostic/window results and startup; do not require exact capture/restore comparisons or another continuation experiment.
- [ ] #12 Preserve existing pressure-history initialization/filter behavior and document its known limitation using docs/task027-pressure-history-gap.md. Ordinary restart may rebuild derived fields and introduce a transient; neither a short successful run nor configured settling establishes defined/reproducible pressure initialization or physical validity. Do not silently fix the numerical behavior or hide failures. Preserve existing training and restart regressions on touched paths.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Document the new public commands/configuration, output layout, ordinary-restart reuse in another precursor and fresh training, optional diagnostics, failure handling and restart-transient/pressure-history limitations. Keep the current task self-contained; old task-36 documents remain historical only.
- [ ] #2 Retain focused and regression test commands/results, actual two-scenario solver evidence, independent scoring checks and resource usage. Separate implementation/CPU/native/device checks from actual solver verification; no exact-continuation, convergence, useful-learning or long-run claim.
- [ ] #3 Preserve pre-existing project/external-source work and historical evidence; record required external solver changes and the actual built executable. Follow the explicit development ceilings and obtain revised finite CFD launch approval before execution; no unapproved retries or production runs.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Current plan: ordinary-restart precursor, replacing the package design in full. No superseded task-36 document is needed to implement this plan.

1. Reinspect current code and existing work before editing. Use src/channel_sgs/live_run.py and run_storage.py for ordinary input handling, fresh output ownership and process supervision; pretraining/snapshot code for fixed actor loading/deployment; native collector and collection_diagnostic code for measurement/output. Existing Episode has uniform lengths and positive warmup per episode, so do not model each window as another training episode: add a small learner-free settling/window lifecycle. Run focused baseline tests within the development ceilings below. Use test-first slices throughout.

2. Add a precursor configuration/owner and CLI entrypoints:
   .venv/bin/python -m channel_sgs precursor-prepare /ABS/precursor.toml --json
   .venv/bin/python -m channel_sgs precursor-run /ABS/FRESH-RUN --json
   Reuse existing path, actor, memory-size and command-array conventions. Require actor, mesh, mapping and reference explicitly. Human charles_ig.in supplies one literal RESTART mesh flow and TIMESTEP DT; validate the configured mesh/DT. measurement.settling_steps >= 1 and measurement.window_steps is a nonempty positive-integer list, e.g. 1000 and [500,500,1000]. Derive final NSTEPS from the source step plus the total schedule; a supplied literal NSTEPS must agree. Add the endpoint and fixed-actor/collection INCLUDE only to a managed copy; reject conflicting actor/collection directives and keep human input unchanged. There is no start.mode/package option. Validate finite execution wall-time, total host/GPU memory and output ceilings separately from workflow buffer reservations, and enforce them in the managed launcher; a step limit alone is not a wall-time limit.

3. Prepare a fresh directory containing resolved.json, copied small inputs and a single fixed deployed actor snapshot, a bounded precursor schedule/collection input, and managed solver/charles_ig.in. Execution writes solver.log, progress/result records, window-summaries.jsonl and optional collection-diagnostic.csv. Let the normal solver write its final restart under the managed solver directory; record its actual path in result.json rather than inventing a package layout or copying companion files. Preparation does no GPU work. Run once under a run lock, recheck prepared inputs, supervise only owned processes and retain failures without retry or directory reuse.

4. Connect ordinary fixed-actor startup to a settling-once/window lifecycle. Reset collection only at each window start and score the final endpoint before advancing the window context. Factor shared summary/diagnostic helpers where needed; do not duplicate equations or introduce training rows/transport. Extend Python/native diagnostic validation to accept an explicit precursor context. CSV run_type is precursor, real window IDs/indices identify results, training-only fields are empty, source_checkpoint is empty for this ordinary-restart route, and source_step/time are the actual initial flow values. The resolved report identifies the source flow path. Human COLLECTION_DIAGNOSTIC owns cadence; its absence disables only the CSV. Keep current live-training schema, location, scoring and behavior unchanged.

5. Finish the final measurement window, then follow normal end-of-run processing and ordinary flow writing. Confirm successful exit and a readable final restart at the expected STEP/TIME before marking success. Retain available normal registered histories; do not implement special prepared-state saving/loading or pending-tail logic. Document reuse by setting the next precursor or existing fresh-training human RESTART to the same mesh and this flow file, selecting the next actor explicitly. Fresh training retains its existing input/include/NSTEPS rules and warmup; no new training configuration mode is introduced. No source-run hashes, versions or actor identity must match merely to reuse the flow. Existing format/actor/device validation remains intact.

6. Test in focused slices: lifecycle counts including settling1/windows[3,2]; independent known velocity histories for each window; cumulative/final score agreement; N=1, non-dividing and longer-than-window diagnostics; disabled CSV with mandatory summaries/restart; fixed actor without a learner; ordinary restart reuse and failure/incomplete-output handling; launcher ownership and resource limits; relevant training/checkpoint regressions. Use existing arithmetic error-bound formulas without adjusting them to a result. For actual solver scores, freeze the independent checker/rules before launch and derive input-dependent bounds from retained source histories before comparing reported scores. Do not add exact-state, saved-tail or uninterrupted-reference comparators.

7. Before CFD, propose exactly two short scenarios: a fixed-actor precursor from the original TASK-023/025 mesh/flow case, then existing fresh training from its ordinary final restart. Include at least two windows and a non-dividing diagnostic cadence in the precursor; disabled diagnostics and repeated-precursor input selection are covered by automated tests, not extra mandatory launches. Present actual inputs/actor/build, commands, fresh paths, GPU allocation, steps, wall-time, memory/output limits and cleanup allowance for explicit approval. No step counts, GPU assignment or solver launch approval are inherited from the old three-launch/28-step plan. Use existing finite supervision/test helpers where practical, not a new package-qualification framework. Run only approved scenarios; stop on failure without automatic retries. Retain numerical scoring and operational evidence without claiming exact continuation or scientific settling.

8. Document prepare/run examples, optional diagnostics and window interpretation, expected outputs/failures, same/different actor reuse, and ordinary fresh-training startup. Record changed paths and exact test commands/results, distinguishing CPU/native/device tests from actual solver evidence. Do not mark criteria complete based solely on historical tests.

Source location and preservation: required solver integration/build changes go in the existing tracked training tree /mnt/cissnei_data1/hcairney/PyCharLES_SGS_HC_MOD/charles_sources/CharLES_Save_newNudging_BL_TensorSGS/, principally src/BFM_RL_HC_TEST/, and qualification uses that tree's actual charles_ig_gpu.exe. Do not substitute a new local solver mirror. Preserve affected source/executable before bytes and pre-existing changes, retain a narrow change record, and leave unrelated external/reference/legacy trees unchanged. Preserve existing pressure numerical behavior. No repository commits or reversion of existing work without request.

Development ceilings retained from the user's development approval (not new or reset budgets): CPU/preparation/analysis commands run sequentially with CUDA hidden and one numerical thread, <=300s each/3600s aggregate, <=2 GiB process-tree host memory. Builds use <=2 compiler jobs, <=1800s each, <=4 invocations/3600s aggregate, <=16 GiB host and <=5 GiB new build files including external objects/executable. Tiny guarded GPU checks: <=120s each/600s aggregate, <=2 GiB host, <=256 MiB explicit buffers and <=2 GiB process GPU including context. Use fresh native outputs, record consumption and preserve failures; exhausted limits require review. Runtime implementation is deferred to a subsequent implementation session. This task rewrite runs no tests/builds/GPU/CFD. Revised CFD execution and its run/evidence budget require separate explicit approval after the build exists.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
The user explicitly approved replacing the earlier exact-continuation/package scope with ordinary restart output, while retaining positive fixed settling followed by configurable consecutive windows and shared optional collection diagnostics. They requested preservation of the complete old task and a complete rewrite with a self-contained plan, not a plan derived by reference to the old task-36 documents.

Saved docs/task036-superseded-task.md as a byte-for-byte copy of the task before any task edit and verified matching SHA256 306b6b90dce014e7a556afc7cbce525c58342ba3aaf5b78edac24fe8bbab647b. Both prior task-36 documents are marked superseded with their historical contents retained. Prior criteria, implementation notes and campaign decisions are retained in that archive, not active requirements. Dependencies now reflect existing raw live startup (TASK-025) and shared diagnostics (TASK-035), not special restart restoration.

Planning/read-only code inspection and documentation/task changes only. No runtime implementation, tests, builds, GPU/CFD work or acceptance checks performed. The task remains In Progress for planning; implementation is for a subsequent session. The old solver campaign is superseded and does not authorize the smaller replacement campaign.
<!-- SECTION:NOTES:END -->
