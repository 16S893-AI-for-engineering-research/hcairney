---
id: TASK-060
title: Add CMA configuration and actor-vector conversion
status: Done
assignee:
  - '@pi'
created_date: '2026-11-06 08:45'
updated_date: '2026-11-06 09:56'
labels:
  - cma
dependencies: []
references:
  - src/channel_sgs/pretraining.py
  - src/channel_sgs/snapshot_export.py
  - pyproject.toml
  - examples/live-run.toml
  - src/channel_sgs/snapshots.py
documentation:
  - docs/implement_cma_training.md
  - docs/dpg-snapshots.md
type: feature
ordinal: 63000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Provide the validated inputs and policy representation needed by a separate CMA training path, without constructing an RL learner or changing existing RL contracts. The approved design in docs/implement_cma_training.md is authoritative; TASK-059 documented it but did not implement it. This task owns configuration, actor loading, and explicit-weight candidate export, not the generation loop, CLI execution, or solver changes. Expected scope: 1–2 agent sessions. The initial delivery is single-node and explicitly supports multiple independent environments on the same assigned GPU; multi-node launching remains deferred. Production experiment settings must be supplied separately.

## Agreed clarifications

- Human-facing configuration is a separate versioned TOML file following existing RL conventions (see examples/live-run.toml): explicit cma_version, named sections, TOML-relative paths, rejection of unknown fields, and [[workers]] entries for placement. This task delivers the schema, loader, validation, resolved representation, commented example, and documentation. TASK-065 consumes it for train/resume execution; do not inherit critic, replay, tracking, RL exploration, or single-GPU safeguards into CMA.
- A worker-specific ordinary flow restart overrides the common restart; otherwise the worker inherits the common restart. Reject missing effective restart inputs. Resolve and retain each worker's effective mesh/flow pair and placement; check applicable mesh/restart compatibility rather than assuming arbitrary pairs work.
- Reuse existing snapshot source-field precision declarations and validation unchanged: gradient, cell_volume, rho, mu_lam, and filtered_gradient for pi10, each float32 or float64. These describe actual solver field types, not CMA tuning choices or search/deployment weight precision. Pass the declaration through to export without introducing CMA-specific precision defaults. Checking declarations against actual native solver types belongs to later solver integration.
- Keep the existing DPG v1 snapshot format and readers; do not create a CMA-specific binary format. Add a dedicated explicit-weight CMA export adapter. base_version is a caller-assigned policy revision, not a pretraining update or necessarily an RL learner step; document a deterministic CMA revision convention. source_artifact_sha256 remains the original pretrained artifact hash. behavior_identity is computed from actual candidate float64 weights and the deployment contract. Set noise.scale=0.0 and noise.seed=0, with no additional behavior-noise operation. CMA's search perturbations are candidate selection, not snapshot behavior noise. Keep campaign/segment/generation/candidate identities and original search vectors in campaign records linked to the snapshot hash, rather than adding fields to the closed snapshot metadata schema. Record these interpretations in the snapshot documentation while preserving existing RL behavior.
- CMA owns the effective solver NSTEPS rather than requiring the human solver input to predict it. This task defines and tests step-budget calculation/validation; later launcher work generates and retains both original and effective solver inputs. Account for restart STEP, initial warmup on the first actual evaluation, ordinary warmup thereafter, and every collection window. For K>0 evaluations, added steps are initial_warmup + K*collection_steps + (K-1)*ordinary_warmup; idle workers do not advance. A safe pre-assignment upper bound is acceptable. On resume use the new restart and remaining generation budget, applying initial warmup again. Check solver integer limits and finite time endpoints. Do not launch solvers in this task.
- No further scientific settings are selected here: actual paths, DT, warmup/collection lengths, population, sigma0, and placement remain explicit experiment choices. Keep docs/implement_cma_training.md consistent with these agreed conventions during implementation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A separate versioned CMA TOML schema, loader, and resolved representation follow existing RL TOML conventions, with explicit cma_version, named sections, TOML-relative paths, unknown-field rejection, and worker tables. Fields cover actor and solver inputs, common/per-worker ordinary flow restarts, mapping/reference, fixed DT, initial/ordinary warmups, collection length, population, sigma0, seed, generation budget, worker/node/device placement, bind/advertised addresses, port, three timeout classes, campaign output, and optional solver diagnostics. Effective per-worker inputs and settings can be retained.
- [x] #2 Invalid or inconsistent settings fail before launch, including invalid counts, nonfinite/nonpositive required scales and durations, duplicate worker identities, missing effective restart inputs, and schedules exceeding solver step/time limits. Define and CPU-test CMA-managed NSTEPS budgeting from restart position, first/subsequent warmups, collection windows, and evaluation-count bounds, including idle workers and resumed remaining budgets. Version 1 fixes the documented volume-weighted absolute profile objective.
- [x] #3 Repeated assigned GPU devices are accepted explicitly, and population size is not rounded or constrained by worker/GPU counts. Device identifiers preserve scheduler assignment semantics.
- [x] #4 The selected pretrained actor loads without a critic and retains feature definitions, architecture, clipping bounds, and direct C_S² output meaning; no extra parameter noise, adaptive normalization, or bound expansion is introduced.
- [x] #5 All actor weights and biases round-trip through an explicit canonical layer order with W[out,in] row-major and bias ordering. Search-vector precision is kept separate from float32 deployment conversion.
- [x] #6 A dedicated CMA adapter exports immutable existing-format DPG v1 snapshots directly from explicit candidate weights without fabricated pretraining artifacts or behavior-noise operations. Retain the original actor hash, compute behavior identity from actual candidate weights, use documented policy-revision semantics for base_version and zero noise scale/seed, and reuse existing source-field precision declarations/validation unchanged. Verify unchanged original vectors, expected float32 parameters, reader compatibility/inference parity, and existing RL snapshot behavior. CMA provenance belongs in campaign records linked by snapshot hash, not new snapshot metadata fields.
- [x] #7 The cma package is an optional dependency: foundation and existing RL imports/tests work without it, while attempting CMA functionality without it produces an actionable error.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 CPU tests for configuration validation, parameter round trips, float32 deployment parity, and optional-dependency isolation pass; commands and results are recorded in the task.
- [x] #2 Configuration fields and actor-vector ordering are documented without inventing scientifically justified defaults for experiment choices.
- [x] #3 A commented CMA TOML example and documentation explain path/restart resolution, source-field precision reuse, existing-format candidate snapshot metadata conventions, and CMA-managed solver step budgeting; the approved design document is kept consistent. Example experiment settings are explicitly illustrative, not production recommendations.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add CPU tests and a separate strict CMA TOML loader with retained per-worker input/placement resolution and restart-aware step budgets. Reuse existing mapping/reference and source-field contracts.
2. Add actor-only loading and explicit canonical float64 vector/layer conversion; export immutable DPG v1 candidates with original artifact provenance and zero behavior noise.
3. Add lazy optional cma dependency access, commented configuration example, and configuration/snapshot/design documentation.
4. Run focused CPU tests and existing snapshot/RL regressions, record results, and verify acceptance criteria. No solver launches.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented separate strict CMA TOML loading and read-only input preparation, restart-aware exact/bounded NSTEPS budgets, native mesh/flow hash and population checks, actor-only loading, canonical float64 vectors, direct zero-noise DPG v1 candidate export, lazy optional cma import, and illustrative example/documentation. Test-first missing API failures observed for budgets, conversion/export, and preparation; focused CPU suite currently 32 passed. Baseline existing snapshots/integration: 73 passed. No solver/GPU runs.

Final verification (CPU only):
- Baseline: .venv/bin/python -m pytest tests/test_snapshots.py tests/test_snapshot_integration.py -q -> 73 passed.
- Focused final CMA files: tests/test_cma_config.py, tests/test_cma_actor.py, tests/test_cma_integration.py -> all 43 cases passed (also included in final isolation run). Covers invalid TOML/settings, effective restarts, native mesh hashes/population, idle/resumed budgets, actor-only loading, pi5/pi10 layouts, signed zeros, float32 overflow/parity, behavior identity and exclusive publication.
- Final optional-dependency isolation: OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 .venv/bin/python with an import finder deliberately raising ModuleNotFoundError for cma, then pytest.main on the three CMA files plus tests/test_actor_pretraining.py tests/test_actor_learning.py tests/test_offline_learning.py tests/test_snapshots.py tests/test_snapshot_integration.py tests/test_config.py tests/test_contracts.py -q -> 422 passed in 107.07s. Separate subprocess test blocks cma/torch/numpy for foundation/config/explicit-weight imports and verifies actionable dependency error.
- Broader run with tests/test_live_run.py and tests/test_precursor.py: 551 passed, one existing timeout-sensitive launcher case [None] failed; isolated rerun passed. Subsequent focused CMA/live/precursor run: 179 passed, existing launcher [cleanup_error] failed because its 0.2-second learner sleep races its 0.2-second shutdown deadline; isolated fresh-process rerun passed (1 passed in 0.87s). Neither existing launcher code nor tests were changed. These runs used substitute CPU children, not real solvers.
- git diff --check and compileall on the three new modules passed. No real CharLES, GPU, native CUDA, or scientific validation runs.
Documentation: docs/cma-configuration.md and examples/cma-run.toml describe the complete schema, retained optional diagnostics from human solver input, source-field precision reuse, native compatibility checks, original/effective input ownership, vector ordering and deterministic revision convention. Updated approved design, snapshot specification and README.
Known boundary: configuration preparation checks fixed human DT and retains original input; full managed-input generation/conflicting-directive handling remains TASK-065, as agreed. Actual native source-type agreement remains TASK-064. No generation/CLI/solver work was added.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the separate strict CMA v1 TOML configuration and read-only resolved input preparation, restart-aware solver step budgets, actor-only canonical float64 vector conversion, immutable zero-noise explicit-weight DPG v1 candidate export, optional cma dependency access, and documented illustrative configuration. Final CPU/isolation verification: 422 passed with cma deliberately unavailable, including all 43 new CMA cases; existing snapshot baseline 73 passed. Broader RL launcher checks exposed unchanged timeout-sensitive cases that passed individually; recorded full results and limits in notes. No real solver/GPU runs, generation loop, CLI execution, or solver changes.
<!-- SECTION:FINAL_SUMMARY:END -->
