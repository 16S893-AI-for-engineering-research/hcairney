---
id: TASK-006.01
title: Implement independent CharLES full-field dump output
status: To Do
assignee: []
created_date: '2026-10-25 07:21'
updated_date: '2026-10-25 07:22'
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

Initial qualification follows the project single-rank/static-mesh scope. Rank-labelled files and explicit global cell IDs must not imply multi-rank qualification. Any multi-rank implementation/qualification commitment requires an explicit scope decision. No restart-file support, mesh motion, surface/particle fields, new filtering algorithms, actor fitting, or CFD acquisition is included.

Evidence to preserve: representative ../full_field_dumps/rl_cma_dms1_baseline_coarse10_hidden8_noMFS files have a 68-byte RLSGSFLD v1 header followed by float32 cell-major data; inspected dudx/dudx_filt have 9 components and 1934385 rows at step 160000. This is format evidence only and is not the TASK-006 mesh. Existing legacy full-field dumps are gated by non-standalone RL communication; smarties full_field_dumps rejects DSM baseline. Existing snapshot expressions can expose unfiltered dudx rows without writer changes, but dudx_filt_d is not registered/exposed to snapshot expressions. Source audit and parent notes are preliminary evidence, not a verified collection recipe.

Session/resource boundary: task creation only now, no source edits or solver execution. Future execution must record CPU/build/GPU/CFD budgets before running. Small deterministic CPU fixtures/tests are appropriate; GPU/CharLES checks must be explicitly authorized and bounded. The user owns long DSM acquisition; provide a handoff rather than launching it implicitly.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A documented CharLES input-file option selects fields and an output interval/path, works without RL_SGS, smarties, an actor or a Python service, and has validated settings and clear errors for unavailable/unsupported fields.
- [ ] #2 Scalar, 3-vector and 3x3 tensor owned-cell fields are supported. Required DSM acquisition fields include u, dudx, dudx_filt, rho, mu_lam, mu_sgs, lijmij and mijmij, with coordinates, volumes and cell IDs available as static mesh data. Filtered gradients are the existing grad(filtered velocity), not filtered gradients or host-recomputed substitutes.
- [ ] #3 Requested fields are captured at one documented consistent solver state with explicit step/time and host/device freshness. The existing GPU filtered gradient is exposed safely. Missing or stale fields fail clearly rather than being silently skipped; no collection request changes the DSM closure or advances its relaxation states merely to obtain output.
- [ ] #4 Independent binary field files and metadata have a distinct versioned format, declared byte order/type/shape/component order, and preserve source precision, including double-precision DSM relaxation states. Tensor convention G[i,j]=du_i/dx_j is explicit. No byte compatibility with legacy dump files is claimed.
- [ ] #5 A mesh identity, owned/global cell counts and explicit global cell IDs establish a shared mapping across field files and snapshots; halos are excluded. Static mesh data can be reused without duplication. Source/build/config provenance, field definitions and applicable filter/kernel conventions are recorded or explicitly marked unavailable. Initial single-rank qualification is distinguished from any unverified multi-rank behavior.
- [ ] #6 Output completion is unambiguous: interrupted, truncated or partially written snapshots cannot be admitted as complete. Existing files are protected against accidental overwrite. Unsupported versions, malformed headers, mismatched field counts/mapping and nonfinite scientific inputs are rejected by the local validation path with clear diagnostics.
- [ ] #7 An independently implemented local reader/validator and small deterministic fixtures verify scalar/vector/tensor round trips, mixed precision, component ordering, metadata and failure cases without requiring the solver/GPU or reference code. Existing dump files are inspection-only examples, not dependencies. Solver integration is reported separately from fixture verification.
- [ ] #8 Documentation provides exact selectable field names and input example, synchronization/cadence requirements, output layout, validation commands and a bounded real-output preflight handoff. Source/build/runtime checks actually performed and unavailable checks are recorded separately. No launch-ready acquisition or solver correctness claim is made without corresponding evidence; expensive or CFD execution requires explicit approval.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed solver/local paths, resolved format/settings, exact bounded test/build commands and results, and source/build identities so a fresh-context successor can reproduce the work.
- [ ] #2 Distinguish implemented, CPU-fixture verified, actual solver/GPU verified and blocked checks; provide prerequisites, commands, resources, expected artifacts and failure checks for deferred validation without implying authorization for expensive execution.
<!-- DOD:END -->
