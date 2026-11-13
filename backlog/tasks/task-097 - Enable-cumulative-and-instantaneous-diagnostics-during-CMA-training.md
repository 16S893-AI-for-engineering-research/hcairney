---
id: TASK-097
title: Enable cumulative and instantaneous diagnostics during CMA training
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-13 06:52'
updated_date: '2026-11-13 08:43'
labels: []
dependencies: []
references:
  - src/channel_sgs/cma_solver_input.py
  - native/include/channel_sgs/solver_cma.inc
  - native/include/channel_sgs/solver_collection.inc
  - native/include/channel_sgs/cma_worker.hpp
  - native/include/channel_sgs/cma_device.hpp
  - native/src/cma_device.cpp
  - native/include/channel_sgs/collector.hpp
  - native/include/channel_sgs/collection_diagnostic.hpp
  - native/include/channel_sgs/instantaneous_diagnostic.hpp
documentation:
  - docs/collection-diagnostic.md
  - docs/instantaneous-diagnostic.md
  - docs/cma-preparation.md
  - docs/cma-native-worker.md
  - docs/cma-storage.md
type: feature
ordinal: 94000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA training currently rejects COLLECTION_DIAGNOSTIC and INSTANTANEOUS_DIAGNOSTIC even though it already owns the prepared scoring inputs and all-cell GPU collector. Users need the existing cumulative and current-field bin profiles while evaluating candidates, without changing candidate fitness, flow evolution, collection timing or optimizer behavior.

Agreed scope: support both directives independently in CMA training, reuse the shared numerical and CSV behavior, and give output explicit CMA identities rather than fabricated RL episodes. Instantaneous output deliberately differs from the existing managed-training rule: every completed candidate endpoint forces a sample, rather than only the final worker endpoint. Regular cadence remains continuous across candidates. Keep existing per-bin and volume-weighted global score meanings; equal-bin-weighted error can be reconstructed from bin rows, so add no objective-matched score columns.

Current integration context: preparation rejects both directives in src/channel_sgs/cma_solver_input.py; native/include/channel_sgs/solver_cma.inc rejects them at CMA startup; native/include/channel_sgs/solver_collection.inc assumes the RL/precursor collection owner. CMA has a separate lifecycle in cma_worker.hpp and cma_device.hpp. The shared Collector already offers non-finalizing cumulative and instantaneous source readouts, while the shared CSV owner currently only accepts training and precursor run types. Support must not introduce dummy RL episodes, learners or LOCAL_COLLECTION setup into CMA.

This task records the agreed feature and verification scope, not authorization for GPU builds, solver launches or production campaigns. Execution planning and any required resource approvals remain separate. Preserve existing strict resume compatibility; changing diagnostic settings or solver binaries on an existing campaign gets no new exception.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The human-managed charles_ig.in accepts COLLECTION_DIAGNOSTIC N and INSTANTANEOUS_DIAGNOSTIC N independently or together during supported CMA runs. Each uses the existing single positive decimal integer range and duplicate/malformed-input rejection. Preparation records resolved cadence and worker-local location without rewriting human input or adding TOML cadence/path overrides; unsupported use fails before flow advancement.
- [ ] #2 Cumulative output excludes initial and ordinary warmup, accumulates all scored owned cells using the existing time-average-before-error arithmetic, emits every N accepted collection steps and each candidate final collection endpoint exactly once, and resets its count and averaging per candidate evaluation. Readouts neither reset nor prematurely finalize the collector.
- [ ] #3 Instantaneous output reads the completed current velocity, includes initial and ordinary warmup and collection, emits every N accepted solver steps continuously within a worker invocation, and additionally samples every completed candidate endpoint. Candidate boundaries do not reset or shift regular cadence. There is no initial-state sample or separate forced shutdown sample.
- [ ] #4 Instantaneous sample_reason is regular, candidate_endpoint or regular+candidate_endpoint. A coincident endpoint produces only one bin group. A candidate endpoint is its final accepted collection step, not proof of controller acceptance or campaign success; interruption or failure does not manufacture an endpoint sample. Samples retain the completed candidate context and are written before result handoff or the next installation.
- [ ] #5 Instantaneous phase counters distinguish warmup and collection and reset at the corresponding boundaries. Installation-age counters reset for every candidate installation, including repeated snapshot hashes; invocation cadence does not reset across candidates and waits do not advance diagnostic clocks.
- [ ] #6 A documented shared CSV format update supports explicit CMA campaign, segment, worker, generation, candidate and worker evaluation identities plus the actual deployed snapshot hash, real solver/source step and time, phase and existing bin provenance. Inapplicable RL fields remain empty rather than fabricated. Existing managed-training and precursor consumers remain compatible or have explicit tested format handling.
- [ ] #7 Existing per-bin scores and volume-weighted global absolute/squared return columns retain their meanings and arithmetic. No CMA objective-matched score columns are added and diagnostic squared returns do not change fitness. Documentation explains reconstruction of equal-bin error from bin rows and warns that repeated volume-weighted globals are not equal-bin fitness.
- [ ] #8 Each requested CSV is exclusively created at segments/<segment>/workers/<worker>/collection-diagnostic.csv or instantaneous-diagnostic.csv in the current attempt. Disabled diagnostics create no CSV. There are no per-candidate CSVs, earlier-segment appends or overwrites; reserved filenames cannot collide with ordinary solver outputs. Complete endpoint groups are progressively flushed and requested creation/write/flush failures fail the worker rather than silently disabling diagnostics.
- [ ] #9 Both diagnostics share existing scoring and output building blocks without adding RL collection ownership or changing fields, RHS preparation, inference scheduling, warmup/collection lengths, coefficient sampling, controller summaries, candidate fitness, optimizer inputs or checkpoint contents. Existing strict resume checks remain unchanged, including human-input and solver-executable compatibility.
- [x] #10 CPU/native tests cover both diagnostics disabled, each enabled alone, both together, invalid directives, cadence one, non-dividing cadence, cadence longer than an evaluation, multiple candidates, initial versus ordinary warmup, repeated policy hashes, coincident regular/candidate endpoints, worker isolation, output collisions/failures and fresh-segment behavior. Existing RL/precursor diagnostic behavior has regression coverage.
- [x] #11 A separately approved bounded diagnostic-off/on CMA solver comparison checks unchanged numerical fields, candidate summaries/fitness and optimizer inputs, and independently checks cumulative and instantaneous CSV values, cadence and candidate provenance. Until performed, documentation states the exact unqualified execution scope rather than treating fixture tests as solver qualification.
- [x] #12 Update CMA preparation/native-worker/storage and diagnostic documentation with enablement, output layout, CSV identities and format handling, candidate-endpoint sampling examples, weighting meanings, performance costs and unchanged resume restrictions.
- [x] #13 Development and verification are split into two stages. Stage 1 is implementation plus CPU/host-native tests during development, run inside CPU-only Slurm allocations on the debug-gpu partition (not on login nodes), with no GPU request or GPU execution, following docs/cma-native-worker.md section Reproduce the host checks and its host compiler/include, thread-limit and device-visibility settings. Stage 2 is a later CUDA solver build and bounded diagnostic-off/on solver verification, requiring separate explicit approval and resource limits before execution. Stage 1 alone is reported as implemented and CPU-tested, not solver-qualified; this task remains open until its solver-verification criterion is satisfied.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Stage 1 only (no CUDA build or solver execution):
1. Add independent literal diagnostic parsing and reserved filenames to CMA preparation; record cadence and worker-local output locations in existing preparation/worker manifests without changing worker protocol, TOML or resume checks.
2. Extend the shared CSV owner with CMA-only version 2 identity columns while preserving training/precursor version 1. Extend the shared instantaneous clock with candidate-endpoint reasons and per-installation ownership.
3. Wire read-only cumulative/current-field sources and existing Collector scoring through the CMA Worker/Device boundary before result handoff. Keep cumulative finalization and controller summaries unchanged.
4. Develop host tests first, then run focused and wider regressions in CPU-only debug-gpu Slurm jobs with the documented compiler/include/thread/device settings. Test cadence, identities, arithmetic, independent enablement and failures.
5. Update preparation, worker, storage and diagnostic docs with exact Stage 1 evidence and unqualified solver scope. Leave task In Progress for separately approved Stage 2.

Stage 2 build-only approval (2026-11-13):
1. Inspect active Slurm jobs, local/environment settings, and worktree build isolation.
2. In one CPU-only debug-gpu allocation (1 node, 1 task, 4 CPUs, 16 GB, 30 minutes; no GPU request; CUDA_VISIBLE_DEVICES empty), configure/check the TXE1 profile and clean-build native libraries in build/native-cma.
3. Clean-build and relink canonical CharLES with explicit worktree root/native paths; retain logs, hashes and non-executing dependency/CUDA-image inspections. Stop and report before any GPU allocation, fixture execution or solver verification run.

Build-blocker repair approved: add a host-compiler syntax regression that instantiates Worker<Device> against real CUDA headers; reproduce the private-access failure in a CPU-only allocation, grant Diagnostics the same narrow friendship as Worker, rerun focused host checks and retry the clean native/canonical build under the previously approved 4 CPU/16G/30m limits. No GPU or solver execution.

Approved solver verification: sequential diagnostics-off then diagnostics-on campaigns on debug-gpu in one bounded allocation (1 GPU, 4 CPUs, 16 GiB, 10 minutes), each one generation/population two with two workers sharing device 0. Use original-checkout Re550 level0 precursor inputs read-only, rebuilt CMA-worktree executable, fixed dt 0.000125, two initial warmup plus five collection steps, diagnostic cadence two. Both write SLES every step with SYNC_INTERVAL 1. No DSM_FIELD_OUTPUT changes or rebuild.
1. Add a bounded case preparer and independent SLES/CSV checker with synthetic CPU tests and explicit arithmetic tolerances; retain script/config/check reports.
2. Run CPU checks/preflight in CPU-only debug-gpu allocation.
3. Run the approved pair sequentially on debug-gpu; compare numerical restart records (not embedded input metadata), controller summaries/fitness/candidate vectors/optimizer exports, CSV values/cadence/identities. Stop on failure; no automatic resource expansion or production-file edits.
4. Record exact evidence and remaining scope; keep task open unless all agreed criteria are supported.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Stage 1 implementation is in place: human-input parsing and reserved output names, preparation/manifest cadence and worker-local paths, CMA-only shared CSV version 2 identities (training/precursor version 1 unchanged), shared candidate-endpoint instantaneous clock, and non-finalizing cumulative/current-field readouts through the existing Collector scoring kernel before result handoff. Both native startup rejection lists were updated; CMA bypasses RL collection setup without adding RL ownership. No controller summary, fitness, optimizer, checkpoint or resume-compatibility implementation was changed.
CPU-only debug-gpu jobs so far: 6234841 intentional preparation red (8 failed, 95 passed); 6234854 intentional missing native API red; 6234863 125 passed; 6234895 found a test-only NumPy equality assertion (1 failed, 95 passed), corrected with assert_array_equal; 6234896 preparation 16 passed; 6234903 diagnostics/worker 52 passed; 6234923 intentional startup-gate source red (1 failed, 4 passed), then removed the remaining early CharLES rejection; 6234931 focused checks 144 passed. Broader regression 6234904 and final expanded focused checks 6234941 are pending. All jobs request CPU=4, memory=16G, one node, 15 minutes on debug-gpu, no GPU TRES, with CUDA devices hidden and documented host compiler/includes/thread limits. Logs: slurm_logs/task097-<job>.out; JUnit: artifacts/task097/checks-<job>.xml. No CUDA compilation, solver launch, GPU execution or production campaign was performed for this task.

Stage 1 handoff (implemented and CPU-tested, NOT solver-qualified): final focused CPU-only debug-gpu job 6234946 passed all 204 checks in 69.93 s on d-7-1-1. It covers independent/joint/disabled diagnostics, literal validation, initial and ordinary warmup, cadence one/non-dividing/long cadence, multiple candidates/workers, repeated hashes, coincident endpoints, fresh segment/worker paths, exclusive creation and write/flush failures, stop/failure behavior, unchanged version-1 RL/precursor output, and host-boundary exact off/on summaries/fitness/optimizer means/subsequent candidate snapshots. Independent hand-computable histories check velocity averaging before error and current-field means. Final expanded pre-handoff job 6234941 also passed 204.
Broad regression 6234904: 1320 passed, 41 skipped, 2 failed in 467.81 s. Both failures reproduced unchanged from clean HEAD 8a6691efb04e9dc68b6e0c2838da18641c0251a9 in CPU-only baseline job 6234957 on d-7-1-2: test_cma_submission.py::test_level0_campaign_settings_and_budget expects 400000 collection steps but the retained config has 250000; test_minimal_script_dispatches_one_controller[False-local] expects 20 CPUs but inherits this allocation CPU count 4. These unrelated files/settings were left untouched. Skips are unconfigured GPU/CUDA/nvcc and opt-in MPI checks. Baseline script/report: artifacts/task097/check-baseline.sh and baseline-6234957.xml.
Documentation updated in docs/cma-preparation.md, cma-native-worker.md, cma-storage.md, collection-diagnostic.md and instantaneous-diagnostic.md, including exact Stage 1 evidence, CMA version-2 format, endpoint semantics, weighting, costs, locations, strict resume restrictions and remaining unqualified execution scope. Reproduction script: scripts/test-task097-cpu.sh. git diff --check passes.
Task intentionally remains In Progress. No CUDA build, GPU execution or CFD solver run was performed for TASK-097; AC11 and concrete solver behavior remain unqualified. Stage 2 requires later explicit approval and bounded resource limits; no Stage 2 work was started.

User explicitly approved steps 1–3 only: safety inspection and CPU-only CUDA/native/CharLES build, with return before agreeing on step 4 solver verification. Active job 6230192 belongs to original channel_sgs checkout; its TOML points to that checkout’s canonical executable, not channel_sgs-cma. Worktree native/dependency/solver paths resolve locally; no symlinks found. No Makefile.local exists, so use explicit CHANNEL_SGS_MACHINE=txe1 for configure and all solver make commands.

Stage 2 build-only attempt 6235014 (debug-gpu d-node allocation, 4 CPUs/16G/30m cap, no GPU TRES, CUDA hidden) failed after 31 seconds. TXE1 configure/profile check and clean channel_sgs_native build passed. channel_sgs_adapter compilation failed in cma.cpp when Diagnostics::complete<Device> accesses private Device methods: installed_hash, intervals, diagnostic_sources, score, duration, instantaneous_sources (cma_diagnostics.hpp lines 48–60; cma_device.hpp lines 40–48). Host fixtures did not expose this concrete Device access-control failure. CharLES clean/rebuild was not reached, so canonical executable remains untouched. Logs slurm_logs/task097-build-6235014.{out,err}; reproduction build/task097/build-stage2.sh. No code fix, GPU execution or solver launch performed; report blocker to user before expanding approved build-only scope.

Build-blocker regression: CPU-only job 6235033 reproduced the exact private Device access errors using g++ -fsyntax-only with explicit Worker<Device> instantiation and real CUDA headers (no linking/execution). Added Diagnostics as a friend of Device beside the existing Worker friendship, keeping methods private and numerical code unchanged. CPU-only focused job 6235036 passed 39 tests (solver wiring, host worker, CMA diagnostics), including the concrete backend syntax check, in 57.12 seconds. git diff --check passes. Proceeding to clean native/CharLES rebuild under the approved limits; no solver/GPU execution.

Build-only steps 1–3 now complete: job 6235044 COMPLETED 0:0 on d-7-1-1 in 00:02:27, 4 CPUs/16G, 30-minute cap, no GPU TRES and CUDA devices hidden. Clean native and adapter libraries plus clean canonical CharLES compile/link passed under explicit TXE1 machine/worktree paths. ldd reports no missing libraries; cuobjdump lists sm_70 ELF/PTX images. Executable SHA256 c62d57c9d6240d044df439c5090112ad8bcd26a6cf6e416ca4f8f2b30f7116a4. Logs slurm_logs/task097-build-6235044.{out,err}; hashes and dependency report build/task097/build-6235044-{sha256,ldd}.txt. Updated docs/cma-native-worker.md execution scope and evidence. Only production-code change is Diagnostics friendship in Device; added real-backend compile regression. Original checkout/active campaign untouched. No GPU execution, solver launch, diagnostic-off/on comparison or verification allocation performed. Stopping before step 4 as requested; task remains In Progress pending separate verification agreement.

User approved implementing worker-local DSM_FIELD_OUTPUT support for independent CSV verification, explicitly requiring matching velocity/time boundaries. Inspection found a native blocker before any edits: dsm_field_output.inc::setup requires local_actor != NULL for SGS_MODEL LOCAL_ACTOR, but CMA calls local_cma::setup instead and leaves local_actor NULL. Thus Python-only enablement would fail startup; existing executable does not support this pairing as-is. Also ordinary u export reads float64 u_d while CMA diagnostics read float32 u_f_d; a precise independent check needs an explicit matching source (or verified exact conversion relationship), not an assumed interchangeable velocity. capture() runs after advanceSolutionGpu and local_cma::after at the completed step. Pausing to flag required native changes/rebuild rather than silently proceeding under Python-only premise. No source edits, allocation, build or solver execution for this extension.

Sequential debug-gpu solver verification explicitly approved by user. Added scripts/prepare_task097_verification.py, scripts/slurm-task097-verification.sh, independent cma_diagnostic_check.py and tests. Existing WRITE_SLES plus SYNC_INTERVAL 1 provides completed u_d; checker converts saved U through float32 before temporal averaging to reproduce u_f_d input. No solver/preparation implementation changes or rebuild needed. CPU red job 6235270 reproduced missing checker module; preflight 6235281 passed nine checks then exposed disallowed port=0 in new script, corrected to a free positive port. CPU preflight 6235290 passed 14 tests and validated both cases against real original-checkout precursor/mesh inputs; final focused CPU job 6235300 passed 55 checks in 72.44s, including positive/negative synthetic SLES/CSV/pair checks and existing run/wiring/diagnostic checks. Independent values use Python fsum and input-derived binary64 forward-error bounds, not native scoring code. Actual run script pins executable SHA256, requests one Volta GPU/four CPUs/16GiB/10m on debug-gpu, runs off then on sequentially with 200s command caps, and fails on any numerical/CSV comparison mismatch. Production settings/files untouched.

Approved bounded solver verification PASSED: Slurm job 6235317 COMPLETED 0:0 on debug-gpu d-7-1-2 in 00:01:01, AllocTRES 4 CPUs/16G/one Volta GPU (10-minute cap). Off campaign ran 08:40:12–08:40:34 UTC, on 08:40:34–08:40:54 UTC, sequentially with no campaign overlap. Each campaign: one generation/population two, workers w0/w1 share allocated GPU, initial warmup 2 + collection 5, dt=0.000125, both diagnostic cadences 2. Existing original-checkout Re550 level0 precursor inputs read-only; rebuilt pinned executable unchanged. WRITE_SLES INTERVAL 1 and SYNC_INTERVAL 1 in both cases saved seven steps per worker. All 14 corresponding numerical SLES record pairs match exactly (not whole-file metadata), including final flow. Candidate binary vectors/snapshots/queues, accepted summaries including coefficient stats, fitness, completed optimizer inputs/statistics and mean/best-observed exports match exactly. Fitness w0=0.026728932703168718, w1=0.026732483111860904 in both. Disabled diagnostics produced no CSV. Independent SLES-based float32-before-averaging reconstruction passes all means/reference/z/absolute/squared bin/global columns, cadence, durations, phases, endpoint reasons and policy/candidate provenance. Per worker cumulative groups 3 (33 rows, counts2/4/5), instantaneous groups4 (44 rows, steps2/4/6/7). Max absolute numerical difference2.4513724383723456e-12, max input-derived bound4.294620049958751e-10; every comparison uses its own calculated bound. Evidence runs/t097-6235317/comparison.json, runs/t097-6235317/{off,on}, slurm_logs/task097-verify-6235317.{out,err}. Docs updated with exact scope: not long-run scientific/performance/resume/multinode qualification; multiple candidate installations/ordinary warmup and single-directive solver runs are still host-tested only. AC11 and staged-execution AC13 now satisfied; no further GPU execution planned. Final CPU expanded check/recheck job6235340 pending.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
created: 2026-11-13 07:05
---
Agreed development split: implement and run CPU/host-native tests first, using CPU-only debug-gpu Slurm allocations as documented in docs/cma-native-worker.md (Reproduce the host checks). Defer CUDA solver builds and solver verification until later explicit approval. Do not treat CPU fixtures as solver qualification or close the task after stage 1. This update records the workflow only; no development, allocation, build or test run has started.
---
<!-- COMMENTS:END -->
