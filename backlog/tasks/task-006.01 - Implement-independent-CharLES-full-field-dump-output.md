---
id: TASK-006.01
title: Implement independent CharLES full-field dump output
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-25 07:21'
updated_date: '2026-10-25 07:50'
labels:
  - stage-2
  - solver-io
milestone: m-1
dependencies: []
references:
  - docs/dsm-source-audit.md
  - ../full_field_dumps/
  - implementation_plan.md
parent_task_id: TASK-006
ordinal: 32000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-006 acquisition needs synchronized raw DSM quantities, including unfiltered and filtered velocity gradients, without enabling legacy RL communication or importing smarties code. The user requested a reusable CharLES input-file diagnostic modeled on the actual one-file-per-field binary output under ../full_field_dumps/, but independently implemented. This task owns that general-purpose output facility and its bounded verification; TASK-006 retains feature extraction, DSM label conversion, cap/bounds exclusions, sampling and train/validation separation.

Agreed direction: structurally similar field/snapshot/step/rank filenames, not byte-for-byte compatibility with RLSGSFLD v1; use a distinct versioned format identifier. Retain original field precision rather than forcing every quantity to float32. Save raw owned-cell fields only; do not embed channel-training decisions. A manifest and snapshot metadata must make field definitions, mesh/cell mapping and completeness explicit. Static-mesh cell IDs/coordinates/volumes may be stored once. Exact command spelling, header layout and metadata representation are engineering choices to research and document when implementation starts, not settled by the illustrative WRITE_FIELD_DUMP command from discussion.

Boundary: inspect current selected solver under ../charles_sources/CharLES_Save_newNudging_BL_TensorSGS/src/BFM_RL_HC_TEST/ and relevant common I/O/GPU utilities before planning. This subtask owns the necessary narrowly scoped solver output hooks/field exposure; unlike the parent extractor, it necessarily targets the external solver. Keep project-specific readers, fixtures, tests and handoff documentation under channel_sgs/. Preserve existing solver outputs and legacy smarties behavior; reference projects and existing dump implementations are inspection-only, never imports, compilation inputs, links, runtime dependencies or copied implementations. Do not modify unrelated solver copies. Reusable output belongs outside legacy RL control paths. Broader changes to shared I/O, runtime support or existing formats require user review.

Initial implementation and qualification support only the selected GPU solver in DSM mode, on a single rank with a static mesh. CPU execution and other SGS modes are not qualification commitments; unsupported modes must fail clearly when this facility is requested. Reject runs with more than one rank rather than offering unverified multi-rank output. Rank-labelled files and explicit global cell IDs do not imply multi-rank support. Broader mode or multi-rank support requires explicit user review. No restart-file support, mesh motion, surface/particle fields, new filtering algorithms, actor fitting, or CFD acquisition is included.

Evidence to preserve: representative ../full_field_dumps/rl_cma_dms1_baseline_coarse10_hidden8_noMFS files have a 68-byte RLSGSFLD v1 header followed by float32 cell-major data; inspected dudx/dudx_filt have 9 components and 1934385 rows at step 160000. This is format evidence only and is not the TASK-006 mesh. Existing legacy full-field dumps are gated by non-standalone RL communication; smarties full_field_dumps rejects DSM baseline. Existing snapshot expressions can expose unfiltered dudx rows without writer changes, but dudx_filt_d is not registered/exposed to snapshot expressions. Source audit and parent notes are preliminary evidence, not a verified collection recipe.

Verification scope: implement the full-field output facility, a small independent source-array sampling diagnostic, local reader/validator and comparison tools, CPU fixtures, and a reproducible bounded solver-check handoff. The sampling diagnostic is disabled by default, samples a few explicitly selected owned/global cell IDs at the exact export boundary, and records step/time, field/component names and enough digits to compare source precision. It reads source arrays directly without reusing the export writer's field packing, tensor reshaping or serialization; established GPU-copy utilities may be shared. Cover all required dynamic fields and static mesh mapping, especially both gradients and the double-precision DSM states. It must not modify scientific state or depend on RL/smarties. This is output verification support, not a second general-purpose output system or validation of the DSM model.

Precision: preserve the authoritative computational source precision and record it separately from the stored type. Existing GPU float fields widened into host doubles must not be represented as having double-precision computational origins. Preserve double-precision lijmij/mijmij without narrowing. Audit the active DSM filtering path: expose its existing gradient of filtered velocity rather than choosing another filtering helper or recomputing a substitute.

Execution ownership: this update specifies future implementation only. The implementing assistant owns source changes, small bounded CPU tests and the verification tooling/documentation; the user will actually build and run CharLES, including bounded GPU checks and long DSM acquisition. Do not build or launch the solver implicitly. Record CPU budgets before local tests, and provide proposed build/GPU/run resources and limits for the user's handoff. Small synthetic fixtures do not establish solver integration. The real-output check requires a successful build, complete real exports at at least two distinct output steps, independent source-sample comparisons, and an otherwise identical exports-disabled/enabled short-run comparison with stated scientific-state tolerances. The task must distinguish implementation/CPU completion from pending user-run verification; keep solver-verification criteria unchecked and the task open until corresponding user-provided evidence is reviewed. No long acquisition, physical-model correctness or broader configuration qualification follows from a bounded check.

Documentation reconciliation: docs/dsm-source-audit.md opens with an older proposed review gate that parent task notes subsequently superseded. Reconcile that historical finding with the approved independent-output route during implementation; do not mistake it for the current scope or treat the older snapshot-expression alternative as a launch-ready recipe.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A documented CharLES input-file option selects fields and an output interval/path, works without RL_SGS, smarties, an actor or a Python service, and has validated settings and clear errors for unavailable/unsupported fields. Initial support is GPU DSM only; unsupported execution/SGS modes and runs with more than one rank are rejected clearly.
- [ ] #2 Scalar, 3-vector and 3x3 tensor owned-cell fields are supported. Required DSM acquisition fields include u, dudx, dudx_filt, rho, mu_lam, mu_sgs, lijmij and mijmij, with coordinates, volumes and cell IDs available as static mesh data. Filtered gradients are the existing grad(filtered velocity), not filtered gradients or host-recomputed substitutes.
- [ ] #3 Requested fields are captured at one documented consistent solver state with explicit step/time and host/device freshness. The existing GPU filtered gradient is exposed safely. Missing or stale fields fail clearly rather than being silently skipped; no collection request changes the DSM closure or advances its relaxation states merely to obtain output.
- [ ] #4 Independent binary field files and metadata have a distinct versioned format, declared byte order/type/shape/component order, and preserve source precision, including double-precision DSM relaxation states. Tensor convention G[i,j]=du_i/dx_j is explicit. No byte compatibility with legacy dump files is claimed. Metadata distinguishes authoritative computational source precision from stored type; widening GPU floats into host doubles is not described as double-precision source computation.
- [ ] #5 A mesh identity, owned/global cell counts and explicit global cell IDs establish a shared mapping across field files and snapshots; halos are excluded. Static mesh data can be reused without duplication. Source/build/config provenance, field definitions and applicable filter/kernel conventions are recorded or explicitly marked unavailable. Only single-rank/static-mesh behavior is supported initially; multi-rank runs are rejected.
- [ ] #6 Output completion is unambiguous: interrupted, truncated or partially written snapshots cannot be admitted as complete. Existing files are protected against accidental overwrite. Unsupported versions, malformed headers, mismatched field counts/mapping and nonfinite scientific inputs are rejected by the local validation path with clear diagnostics.
- [ ] #7 An independently implemented local reader/validator and small deterministic fixtures verify scalar/vector/tensor round trips, mixed precision, component ordering, metadata and failure cases without requiring the solver/GPU or reference code. Existing dump files are inspection-only examples, not dependencies. Solver integration is reported separately from fixture verification.
- [ ] #8 Documentation provides exact selectable field names and input examples for exports and the sample diagnostic, synchronization/cadence requirements, output layout, validation/comparison commands, and a bounded user-run build/GPU preflight handoff. Include prerequisites, source/build/config identities, proposed mesh/steps/GPU/time/storage budgets, expected artifacts, tolerances and pass/fail checks. The user owns actual solver builds and runs; the assistant must not launch them. Checks performed, user-provided evidence and pending checks are reported separately; no acquisition-ready or solver-correctness claim is made without corresponding evidence.
- [ ] #9 A disabled-by-default independent source-array diagnostic samples a few explicitly selected owned/global cell IDs at the same export boundary. It records step/time, field/component names and sufficient numeric precision, covering required dynamic fields, static mesh mapping, both gradient tensors and double-precision DSM states. It does not reuse export field packing, tensor reshaping or serialization, does not alter scientific state and has no RL/smarties dependency. Shared established GPU-copy utilities are allowed. Local comparison tooling checks binary exports against these samples, with deterministic CPU tests including deliberate component/value mismatches.
- [ ] #10 User-run bounded integration evidence records a successful build of the modified selected solver and a GPU DSM run with exports enabled without RL_SGS, smarties, an actor or Python service. The local validator accepts complete real output containing every requested field with correct declared types/shapes and expected owned-cell count, shared cell IDs/mesh identity and no halos. At least two distinct output steps establish correct solver-boundary step/time and field freshness rather than stale buffers. Independent source-sample comparisons pass for the required fields, including tensor component ordering and DSM-state precision. This criterion remains unchecked until actual evidence is available; fixture tests alone do not satisfy it.
- [ ] #11 Tools and instructions support otherwise identical bounded exports-disabled/enabled user runs and comparison of their scientific states under an explicit justified tolerance. Actual user-run evidence shows that exports and the verification diagnostic do not change the DSM closure or advance relaxation states. The bounded verification also covers interrupted/incomplete-output rejection and overwrite protection; destructive/failure cases may use CPU fixtures rather than repeated GPU runs. Record the tested GPU/DSM/single-rank/static-mesh configuration and limitations; this does not validate DSM physics or long-run reliability. Runtime claims remain pending until evidence is reviewed.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed solver/local paths, resolved format/settings, exact bounded test/build commands and results, and source/build identities so a fresh-context successor can reproduce the work.
- [ ] #2 Distinguish implemented, CPU-fixture verified, actual solver/GPU verified and blocked checks; provide prerequisites, commands, resources, expected artifacts and failure checks for deferred validation without implying authorization for expensive execution.
- [ ] #3 User-run build/GPU evidence is reviewed against the integration, source-value, freshness and exports-on/off criteria before marking the task Done. Until then, report implementation/CPU-test completion separately, retain pending criteria and provide the complete user-run handoff; do not imply a solver build/run was performed by the assistant.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add an independent header-only CSFD v1 binary writer in the selected solver and narrow GPU DSM hooks at the completed-step boundary, with strict single-rank/static mapping and settings checks. Preserve device computational types and existing filtered gradient; no closure calls for output.
2. Add optional independent per-cell direct-source samples at that boundary, including a samples-only switch for matched exports-off/on runs.
3. Implement a standard-library Python reader/validator and sample/state comparison commands with small independent deterministic fixtures and failure tests.
4. Document format, exact settings, provenance capture and bounded user-owned build/GPU handoff; reconcile the historical audit.
5. Run CPU checks only: each command <=300 seconds, one CPU process, <=1 GiB memory and <=100 MiB fixture storage; no solver compilation, GPU allocation, CFD or acquisition. Keep runtime criteria pending until user evidence is reviewed.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification: implement full-field dumping and all discussed verification support, including a small independent source-array sampling diagnostic and local comparisons. Initial scope is GPU DSM, single rank, static mesh; reject multi-rank runs. Distinguish computational source precision from stored type. The user will build and run the solver; no assistant solver build/GPU/CFD execution is authorized by this update. Leave task To Do; this conversation updates scope only, not implementation or acceptance evidence.
<!-- SECTION:NOTES:END -->
