---
id: TASK-010
title: Integrate direct C_S² SGS coefficient application
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-26 05:54'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-009
references:
  - implementation_plan.md
documentation:
  - docs/local-actor.md
  - docs/local-actor-validation.md
modified_files:
  - README.md
  - docs/charles-boundary.md
  - docs/dsm-field-output.md
  - docs/local-actor-validation.md
  - docs/local-actor.md
  - docs/native-gpu.md
  - docs/verification.md
  - implementation_plan.md
  - native/CMakeLists.txt
  - native/adapter/adapter.cpp
  - native/include/channel_sgs/adapter.h
  - native/include/channel_sgs/evaluator.hpp
  - native/src/evaluator.cu
  - native/tests/adapter_fixture.cpp
  - native/tests/standalone.cpp
  - scripts/check_native_isolation.sh
  - scripts/check_task010_samples.py
  - scripts/prepare_task010_checks.py
  - scripts/solver_patches/task-010-identities.json
  - scripts/solver_patches/task-010.patch
  - src/channel_sgs/field_dump.py
  - src/channel_sgs/local_actor_check.py
  - tests/test_local_actor.py
  - tests/test_native_local.py
type: task
ordinal: 10000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.5. Source: implementation_plan.md §§3–4, 7, and §8 Stage 2. This task owns initial real CharLES integration of the TASK-009 native component, direct C_S² SGS application, and bounded independent verification using consistent exported solver fields.

Connect the same project-local native component to actual CharLES device arrays and compute_stream, with a separate explicit local adapter/build option and only necessary selected-solver hooks. Preserve legacy RL_SMAG/smarties behavior; do not enable or reuse smarties or depend on RANS. Keep existing solver C++11 compilation settings where possible; compile local native/adapter objects separately as C++14 behind a compatible small interface and qualify the final link.

Extend the reusable native component with a one-thread-per-cell optimized path, initially for the production 5→8→8→1 ReLU actor. Reuse the snapshot reader, weights, feature definitions, clipping and numerical/failure contracts; do not put an independent inference implementation in the solver adapter. Retain the TASK-009 evaluator for other supported architectures. Consume clipped C_S² directly, preserving the solver's strain, filter-width, density, viscosity-cap and RK/retained-field conventions. Schedule existing velocity filtering followed by gradient construction whenever actor OR critic requires pi10; critic execution remains learner-side.

Extend the existing DSM_FIELD_OUTPUT infrastructure with explicit local-actor support and consistent completed-step source-field/viscosity capture. Independently reconstruct features, evaluate the exact deployed actor, clip its prediction, calculate expected capped viscosity and compare against dumped mu_sgs. No network-output export is required. This replaces the former matched old C_S=c/new a=c² solver-run requirement. Confirm completed-step preparation/capture consistency by inspection and bounded evidence, following the existing DSM pattern; stage-by-stage exports are not the default design.

Use runs/dsm_pretraining_collection only as an unchanged template and artifacts/production-actor.json as the pretrained source, exported through the existing deployment-snapshot exporter. Every new solver check gets a new run/output directory. One environment, one MPI rank and one GPU are the initial execution boundary. Exclude episode collection, live orchestration, policy replacement and expensive scientific validation.

Current authorization: the user explicitly authorized implementation and bounded execution, superseding the earlier text-only hold and its historical To Do/no-execution clauses. The user also selected pi10 verification by inspected filter/gradient ordering, independent direct-source samples and CPU feature reconstruction, without an independent CPU filter implementation. Keep project-owned code under channel_sgs and only necessary hooks/build integration in the selected external CharLES source; reference projects remain inspection-only. Preserve the recorded budgets and source artifacts. Implementation and evidence are documented in docs/local-actor.md and docs/local-actor-validation.md.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A separate explicit local adapter/build option connects the TASK-009 native component to actual CharLES fields and compute_stream without RANS/smarties dependencies or altered legacy behavior. Keep solver C++11 settings where possible, build local objects separately as C++14 behind a compatible interface, and qualify the final link. Verify actual field types/layouts/source precision, owned-cell ranges and stream/buffer lifetime; no per-cell Python callbacks or normal per-step host field transfers.
- [x] #2 The reusable native component provides a one-thread-per-cell optimized path initially for the production 5→8→8→1 ReLU actor, sharing existing snapshot/feature/clipping/numerical contracts. Other supported architectures retain the existing evaluator; execution-path selection is explicit and recorded. Standalone GPU fixtures compare features, raw predictions, clipped actions and failures against existing references. Adapter code does not contain a separate inference implementation.
- [x] #3 Existing CharLES velocity filtering followed by gradient construction is scheduled whenever either independently configured model needs pi10. Local pi10 consumes grad(filtered velocity), never filter(gradient). A short actual-solver check covers the production pi5 actor with pi10 critic-input requirements, validates filtered inputs independently, and establishes real stream ordering; no critic is executed in CharLES.
- [x] #4 The new path consumes clipped C_S² directly, with no second square, and preserves inspected strain, filter-width, density, MU_SGS_CAP and RK/retained-field conventions. Standalone deterministic fixtures cover zero/positive actions, below/near/above-cap cases, zero strain, density/volume variation and partial blocks/cell offsets. These test the new calculation independently; matched legacy constant-coefficient solver runs are no longer required.
- [x] #5 The existing field-output infrastructure gains explicit local-actor support without weakening DSM safeguards. Exports contain the source gradient, mu_lam, density/specific volume, cell volume, filtered gradient when required, and applied mu_sgs, with source precision, owned-cell mapping, step/time, deployment identity and action/viscosity-cap settings recorded. Source fields and mu_sgs belong to the same evaluation, established by inspecting completed-step preparation/capture order and bounded real-solver evidence. No raw prediction or coefficient export is required; stage exports are added only if consistent completed-step capture proves insufficient and the change is reviewed.
- [x] #6 An independent CPU checker reconstructs features from exported source fields, evaluates the exact deployed float32 actor with the Python reference, clips to serialized bounds and computes expected viscosity using inspected solver arithmetic including the viscosity cap. Compare expected versus exported mu_sgs across owned cells using separate predeclared feature/inference/viscosity tolerances; report errors and cap activity. Coefficient inversion is optional and restricted to uncapped cells with a safely nonzero denominator; never label capped effective viscosity as the actor output. Do not relax tolerances automatically after failures.
- [x] #7 Bounded actual-solver checks use the collection case only as a template, the exported production actor, one GPU and one MPI rank, with separate new run/output directories. Verify the restart step and set four NEW steps, not NSTEPS 4 blindly. Include production-actor and independent pi10-input checks, plus matched output-disabled/output-enabled checks demonstrating diagnostics do not alter selected whole-domain solver states. Preserve the original collection run and actor artifact; disable unrelated collection dumps/images/probes.
- [x] #8 Invalid deployments fail before use. Nonfinite source/intermediate/output values, evaluation failures and CUDA errors prevent invalid action consumption and flow advancement without zero/lower-bound/previous-action fallback. All-cell failure gating is verified, including the case where some threads or earlier batches have already written outputs; those writes cannot authorize advancement. Fixtures cover failure paths, with bounded real-solver evidence of error propagation where feasible and any unavailable checks explicitly blocked.
- [x] #9 Normal execution uses solver-owned fields/stream and explicitly owned reusable weights/work/output storage, without per-step allocations or device-wide synchronization. For the retained batched evaluator, consume or copy each result before buffer reuse and define persistent coefficient storage only where retention/diagnostics require it. Same-stream ordering or explicit cross-stream dependencies ensure inputs are ready before inference and viscosity is ready before solver use.
- [x] #10 Exact hooks, build settings, execution selection, test commands/results, tolerances, hashes and artifacts are documented. Distinguish standalone fixtures, real solver integration, and deferred performance/physical validation. Preserve applicable legacy regressions or state concrete blocks. Missing GPU/CharLES evidence is blocked, never inferred from mocks. Execute only within the agreed future budgets after authorization to proceed; stop and report rather than silently increasing limits.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded commands/results, deployment/source/executable identities and serialized run-affecting settings so a fresh-context successor can reproduce the checks. Keep all checklist items unchecked until objective implementation evidence exists.
- [x] #2 Document the optimized kernel's supported architecture and comparison results, fallback evaluator selection, buffer ownership/lifetime, all-cell failure gating, actual field precision/layout, stream/filter ordering and exact RK/completed-step invocation/retention contract. Qualify the C++11-solver/C++14-local interface and final link without unnecessary legacy build changes.
- [x] #3 Document local-actor field-output schema/guards, completed-step source/output consistency evidence, independent viscosity checker and predeclared tolerances. Retain full-cell comparison reports, independent source-sample checks and output-disabled/enabled state comparisons. Distinguish action clipping from solver viscosity capping and document inversion exclusions.
- [x] #4 Preserve runs/dsm_pretraining_collection and artifacts/production-actor.json unchanged. Record exported snapshot/hash, trusted contract, restart/mesh dependencies and each new run directory/configuration, including how four new steps and reduced diagnostic output were selected. Record production pi5 and independent pi10-input preparation results separately.
- [x] #5 Record implemented, standalone-small-test verified, actual-solver verified, long-run verified and blocked checks separately. Do not claim TASK-009 standalone evidence proves solver integration, or short runs prove physical accuracy, long-run reliability, throughput or later lifecycle/scientific milestone gates.
- [x] #6 Before future execution, confirm authorization to proceed and prerequisites, publish exact commands and enforce agreed budgets: build at most 2 concurrent compilation jobs, 30 minutes elapsed, 16 GiB host memory and 5 GiB new build/log files; solver one GPU/one MPI rank, four new steps per run, 5-minute timeout per run, 20-minute total solver-execution time and 1 GiB total test outputs. Inspect required rebuilds, avoid blanket external-tree clean, and rebuild all affected objects. Standalone CPU/GPU fixture budgets must also be explicitly stated before execution. Stop and report if limits or prerequisites are inadequate; current request authorizes task-text edits only.
- [x] #7 Update implementation_plan.md and affected documentation during implementation to reflect the optimized path and field-based verification replacing legacy-equivalence runs. For deferred longer validation, provide configuration and launch/resume/analysis handoff, prerequisites/resources/budget, expected artifacts and success/failure checks; expensive execution requires separate explicit approval.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Recheck native, solver SGS/RK/filter/output contracts and build prerequisites; retain external before-identities.
2. Test-first add explicit optimized 5-8-8-1 ReLU evaluation, shared direct-C_S² viscosity application and all-cell failure gates, retaining generic evaluator.
3. Add project-owned C++11-compatible adapter interface/C++14 implementation and separate opt-in external build/hooks, preserving legacy routes.
4. Extend guarded field output for consistent local source fields and deployment metadata; implement independent CPU checker and tests.
5. Export production deployment; qualify standalone fixtures, final solver link, four-new-step production/pi10 and matched diagnostics checks within recorded limits. Stop on inadequate budgets or unresolved semantics.
6. Record exact commands, limits, identities, numerical comparisons, blocked checks, documentation and longer-validation handoff; review criteria against evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved conversation decisions, superseding the prior clarification and former legacy-equivalence requirement:
- Keep TASK-010 To Do and retain its TASK-009 dependency. This request authorizes Backlog edits only: no source edits, builds, tests or solver/GPU execution now.
- TASK-009 is complete as a standalone library. Reuse and extend that component for the optimized one-thread-per-cell path, initially production 5→8→8→1 ReLU; retain its evaluator for other supported architectures. Existing RL_SMAG uses one thread per cell over the requested range, whereas the current native evaluator uses reusable batches of at most 4096 cells. GPU thread blocks and evaluator batches are different concepts. Optimization belongs in native code, not a duplicate solver-side model.
- Allocate weights and working buffers once and reuse them; these store features, intermediate activations, predictions and status, not episode/training history. Consume batched outputs before overwrite. Preserve solver ownership of arrays/stream; document whether retention actually requires a persistent whole-domain coefficient array. No per-step allocations or device-wide synchronization in normal inference.
- Leave existing solver compilation settings alone where possible: local C++14 objects behind an interface usable from C++11, only necessary opt-in build/link/hooks, final compiler/runtime compatibility verified. Do not enable CS_PHASE2 or reuse smarties files/archives. Preserve legacy behavior and reference-project inspection-only boundaries.
- New verification replaces matched constant-output legacy/new solver runs. Extend the already qualified field-output infrastructure explicitly for the local actor, retaining DSM safeguards and independent source samples. Export consistent source fields and mu_sgs, not network outputs. CPU reconstruction evaluates the deployed actor, clips C_S², computes viscosity including MU_SGS_CAP, and compares it against the exported viscosity. Optional coefficient inversion only applies to uncapped nondegenerate cells. Deterministic fixtures cover cap/zero/failure cases that the production actor may not naturally visit.
- The DSM pretraining exporter already relies on completed-step preparation of consistent gradients/states/viscosity. Reuse that pattern for the actor path; inspect and verify the actual preparation/capture order. Do not assume consistency solely because DSM was qualified, and do not add stage-by-stage output by default. Preserve RK/retained-field behavior; if consistent completed-step capture is insufficient, stop for review rather than quietly changing scope.
- Solver template is runs/dsm_pretraining_collection; actor source is artifacts/production-actor.json and must pass through the existing deployment-snapshot exporter. Preserve both. Create new run directories, e.g. runs/task010_pretrained_actor/, runs/task010_pretrained_actor_pi10_inputs/, and separate matched output-off/output-on directories. Earlier proposed task010_equivalence_old_cs/direct_cs2 directories and legacy constant networks are no longer required.
- One GPU, one MPI rank, four new steps per short solver run. Verify restart step and absolute NSTEPS semantics; do not run the collection input unchanged (it targets step 2500000 and has large outputs). Use the same restart for matched diagnostic-effect runs. Disable unrelated dump/image/probe output.
- Production actor is pi5; a separate actor-pi5/critic-pi10 configuration must establish actual velocity-filter then gradient scheduling and field correctness. Critic remains learner-side; episode lifecycle/collection/live policy installation remain later tasks.
- Agreed future limits: build <=2 concurrent jobs, <=30 minutes elapsed, <=16 GiB host memory, <=5 GiB new build/log files, no GPU needed for compilation. Solver <=1 GPU/1 rank, four new steps/run, <=5 minutes/run, <=20 minutes total solver execution, <=1 GiB test outputs. These are limits, not measured runtime estimates. Inspect rebuild scope rather than blanket cleaning; avoid stale affected objects. Stop/report when inadequate; no silent expansion. Standalone fixture CPU/GPU budgets and numerical comparison tolerances must be declared before execution. The present approval is to record this plan, not execute it.
- Initial future inspection anchors: native/include/channel_sgs/evaluator.hpp, native/src/evaluator.cu, docs/native-gpu{,-validation}.md, docs/charles-boundary.md, docs/dsm-field-output{,-validation}.md; selected solver computeRLSmagMuDevice/compute_stream, prepareRLSmagFilteredFeaturesDevice, SGS/RK preparation and charles_ig.cu startup/cleanup/export hooks. Prior source audits establish float32 gradient/mu_lam/sp_vol and double cell volume; recheck actual source at implementation. Source precision differs from float32 feature working precision. Follow existing native numerical and fail-closed contracts.
- Source implementation_plan.md/docs changes are deliberately deferred to future implementation. No evidence has been generated or acceptance/Done items satisfied by this conversation.

User authorized implementation within recorded limits and clarified pi10 verification: option 1, inspect actual velocity-filter then gradient stream ordering, independent direct-source samples of exported filtered gradients, and independent CPU pi10 reconstruction; no independent CPU filter/stencil reconstruction.

Standalone fixture limits declared before execution: 300 seconds/command, one build job and one CPU numerical thread, <=2 GiB host RSS, <=256 MiB explicit GPU buffers, <=100 MiB new fixture/log files, one idle GPU (currently physical GPU 4). CUDA tests measure RSS rather than restricting virtual addressing. Existing TASK-009 feature/raw/clipped tolerances remain 3e-6+3e-5*abs(ref), 2e-6+2e-5*abs(ref), 1e-6+1e-5*abs(ref). Actual viscosity comparison predeclared 1e-9+1e-4*abs(ref), based on float32 feature/network and short closure arithmetic; direct-source samples and matched states require exact equality. No automatic tolerance relaxation.

Native 125 real-device tests passed. C++11 CharLES/C++14 local final link passed (76.97 s, max measured child RSS 429652 KiB). Real plain/on/off/pi10 runs each completed steps 2000001..2000004 on GPU4/one rank in 28.53/30.65/33.45/33.91 s. First launch incorrectly supplied a positional input argument; solver rejected it before initialization (6.68 s); corrected launch uses default charles_ig.in in a fresh plain_v2 directory. Full-domain native snapshots u/rho/rhoE/mu_lam/mu_sgs are byte-identical at all four steps across all four successful cases. Direct-source samples pass exactly; initial all-133120-cell CPU viscosity reconstruction passes, max abs 4.424e-9, max nonzero relative 4.120e-6; 543 capped cells. Remaining full-field checks will run sequentially, each <=300 s, one CPU numerical thread, 2 GiB host limit, report-only outputs.

Final verification and acceptance evidence (supersedes historical text-only hold clauses, including the old DoD #6 final sentence):
- Implemented native optimized cell_relu_5_8_8_1 path plus shared direct-C_S² viscosity, explicit batched_dense selection for other architectures, and independent opaque C/C++11 bridge built as C++14. Six necessary external hooks are archived in scripts/solver_patches/task-010.patch with before/after identities; reverse dry-run passes. Solver C++11/global settings remain unchanged; CS_PHASE2 not enabled.
- Final native/device suite: 132 passed in 71.84 s. Final CPU suite with optional C++11 external writer: 626 passed, 132 opt-in native skips in 18.48 s. Clean no-PyTorch wheel: 570 passed, 140 expected skips in 8.63 s. Native+adapter isolated build/read passed with /home and /mnt absent. 5001-cell late-batch failure memcheck: 0 errors; earlier writes do not authorize use and retry fails. pip check and git diff --check pass.
- Four actual solver cases completed four NEW steps each (2000001..2000004), production pi5 actor, eta vs independently required pi10 critic inputs, plain/off/on diagnostics. All four-step native whole-domain u/rho/rhoE/mu_lam/mu_sgs files are byte-identical across all four cases; logs verify every selected field.
- Eight full snapshots: 1064960 all-cell CPU viscosity comparisons pass fixed 1e-9 + 1e-4*abs(reference), max absolute 7.916241884231567e-9, max nonzero relative 4.3418426289166716e-5. Reconstructed 532480 pi10 rows; 636 independent source scalar components agree exactly. Native real-source feature/raw/clipped comparisons (180/24/24 values) pass separate original tolerances. Cap counts are 543/545/542/537 at successive steps in each full-output case; clipping is separately recorded.
- Actual solver wrong-deployment-hash case fails before actor use/flow advancement; no native states emitted. Total solver wall time including both startup rejections: 164.13 s; output ~300 MiB, fixture files ~7 MiB; build 76.97 s and max measured child RSS 429652 KiB. No limits/tolerances expanded.
- Deployment SHA-256 cb22fbe75f6a399257f378816a945039e37871f07ac8ae6243586acfcc22239b; executable SHA-256 fe3b715731e2ab227f2ca269ef3b59b4e7b7b2545ce4d70ec0b118f740b3bc5b. Source actor/template/restart/mesh/executable identities rechecked unchanged. Exact inputs, commands, source/library/artifact hashes, reports and failed-attempt logs retained under artifacts/task010-* and evidence/task010/.
- Explicit blocks: no injected asynchronous CUDA/device-source fault inside the full solver (real standalone adapter device/late-batch errors and real solver startup propagation are separate evidence). Real legacy RL_SMAG/DSM/smarties solver regressions not rerun: authorized solver checks use the production local actor; reference projects remain inspection-only. Existing legacy branches/build-off separation and DSM CPU/generic native regressions preserved; no missing solver evidence inferred.
- docs/local-actor.md and docs/local-actor-validation.md document exact hooks, field precision/layout, actual zero-initialized default compute_stream ordering, reusable buffers and all-batch status gate, RK retained fields and completed-step capture, schema/checker, identities, budgets, corrections and longer launch/resume/analysis handoff. Updated implementation_plan.md, README and related native/solver/output/verification docs. Long-run/performance/physical validity and later episode/live tasks remain unverified and were not started.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented and bounded-verified direct C_S² CharLES integration with an independent opt-in C++11/C++14 bridge, optimized shared 5→8→8→1 ReLU evaluation, explicit generic path, reusable same-stream buffers and all-batch failure gate. Extended guarded field output and added independent CPU/source-sample checkers. Verification: 132 real native/GPU tests, 626 CPU/regression tests, clean native+adapter and no-PyTorch wheel isolation, four four-new-step solver cases, 1064960 passing all-cell viscosity comparisons, exact independent samples and byte-identical whole-domain plain/off/on/pi10 states. Preserved production actor and collection template. Exact patches/hashes/commands/reports and longer-validation handoff are in docs/local-actor{,-validation}.md and evidence/task010/. Explicitly unrun: full-solver injected CUDA fault, real legacy solver regressions, long-run/performance/physical validation; no missing evidence inferred and no later task started.
<!-- SECTION:FINAL_SUMMARY:END -->
