---
id: TASK-012
title: Implement all-cell device means and terminal bin reductions
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-27 19:24'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-011
  - TASK-005
references:
  - implementation_plan.md
type: task
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.2. Source: implementation_plan.md §§3, 5–6, and §8 Stage 3.

Tracked rows cannot reconstruct nonlinear full-population returns. Own all-scored-owned-cell device accumulation and terminal statistics. Exclude tracked-row gathering and live delivery.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Collection starts with zeroed accumulators; accepted post-step velocities represent their preceding positive-duration intervals and are timestep-weighted, excluding start velocity and warmup; actual duration/counts are recorded.
- [ ] #2 Device finalization forms full-population temporal cell means, then volume-weighted observed and prepared-reference bin means over the same scored cells; bin denominator max(abs(U_ref_b), U_floor) and absolute/squared error follow averaging. Retain observed/reference weighted velocity sums, volumes/counts and fixed TASK-005 summary v1 identities; support all three return modes with global_volume/absolute defaults, not individual-cell error sums.
- [ ] #3 Small independent TASK-005 CPU fixtures reconstruct temporal means and all six mode/error combinations, including unequal volumes/durations, cancellation, bin-level floor, distinct halves/shared centreline and partition dependence; device comparison tolerance is documented.
- [ ] #4 Scoring covers the declared full owned population independent of tracking, uses the frozen mapping/reference contract without hard-coded bin count, and allocation sizes are validated/bounded.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Finish read-only mesh/velocity/MPI integration audit. Record bounded budgets and derive rounding bounds for the selected deterministic per-bin device sum before comparisons. Stop for new conflicts.
2. Test first and implement a project-owned native CUDA collector: double interval accumulators, CSR bin reductions over all owned cells, bounded/frozen ID-aligned inputs, device scoring after global MPI source reductions; leave legacy statistics untouched.
3. Add strict Python startup preparation using existing mapping/reference validators and summary-v1 reconstruction, and minimal opt-in solver/lifecycle hooks; retain reproducible patch and identities.
4. Verify tiny independent CPU/device fixtures, all six modes and failures, then full bounded regression. Publish exact resources and solver commands before execution.
5. Prepare a fresh TASK-011-equivalent four-actor/16-step case, preserve baseline/inputs, run only on an idle GPU within budget, independently verify scoring and exact matching flow fields/restart; defer real multi-rank execution. Record implemented/tested/blocked distinctions and continuation handoff.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TASK-005 handoff alignment only: docs/returns.md and src/channel_sgs/returns.py define the bin-profile objective and summary v1. Changing bin membership can change global-volume return; processor redistribution with fixed membership cannot change the mathematical objective. No device implementation or verification performed by this update.

Clarification decisions: support distributed ranks, using existing solver MPI_Allreduce patterns where suitable; combine owned-cell bin source sums/volumes/counts globally before calculating errors. Audit existing solver accumulation and its allocation/reset/sample/finalization timing before selecting an implementation; do not assume a new collector is necessary or existing legacy statistics satisfy TASK-005. Initial inspection found double rl_accum_u_d and rl_accum_step_count in cti_solver_ig_gpu.cu, and existing accumulation consumers plus MPI_Allreduce of observed/reference weighted sums and volumes in charles_ig.cu around lines 2009-2030. Full audit pending. User requires a bounded actual-solver GPU validation based on existing runs, following TASK-011 fresh-directory/input-preservation practice; publish exact resources/commands before execution, include distributed verification rather than treating a one-rank run as proof of MPI integration. Double accumulation with solver-native velocity input was recommended, not yet explicitly approved. Runtime mapping/reference loading approach remains to be explained/resolved. No implementation or solver execution performed during clarification.

Further user-approved validation scope: implement distributed-rank reduction support now, but defer explicit actual multi-rank validation until multi-rank training work. Do not treat single-rank evidence as distributed verification; report the distributed path as implemented but not concretely multi-rank validated. Reuse the TASK-011 four-actor/16-step case in a fresh run/output directory with the same inputs/settings and preserve its existing artifacts. Verify collector/solver modifications are observational only and do not alter the actual flow trajectory: compare against the TASK-011 baseline at matching steps using retained flow fields/restart data and independent checks, auditing available baseline coverage and defining comparison precision before execution. Scoring correctness and unchanged-flow verification are separate checks; matching scores alone cannot prove unchanged flow. No implementation or solver execution performed by this clarification update.

MANDATORY STOP / USER CLARIFICATION GATE: Audit findings requiring clarification must stop implementation and execution of the affected work until the user explicitly resolves them. Record the finding, supporting evidence, affected agreed requirements and proposed options in the task, then ask the user; do not proceed on assumptions or silently change scope, scoring semantics, solver timing, flow calculations, numerical acceptance criteria or validation commitments. This includes conflicts between existing accumulation and the agreed scoring contract, changes that could affect flow evolution, and insufficient TASK-011 baseline evidence to establish unchanged flow. Unaffected read-only investigation may continue, but the unresolved decision must not be implemented or tested through solver execution before explicit user clarification.

Read-only audit / clarification gate (current implementation request): reviewed TASK-005/011 handoffs and actual selected solver. No source edits, builds, tests or solver execution. Existing rl_accum_u_d is not a compliant collector: charles_ig.cu:3204-3220 samples each RK stage under RL_SGS, uses a global-step warmup threshold and increments a stage count; :2000-2050 copies all cell sums to host, divides by count, uses factor_x_ym/group_data and legacy reference/floor/aggregation. Allocation/reset at cti_solver_ig_gpu.cu:3346-3349 belongs to legacy initialization; legacy resets also exist at charles_ig.cu:4082-4085,4164-4167. Reusing/changing this would conflict with post-completed-step, episode-relative, duration-weighted TASK-005/011 semantics and legacy-preservation requirements. Mandatory gate: recommend a separate opt-in project-owned LOCAL_EPISODES collector, leave legacy accumulation/consumers unchanged, sample read-only completed u_f_d immediately after advanceSolutionGpu (cti_solver_ig_gpu.cu:6300-6306), using lifecycle eligibility, zero at collection start and finalize before next policy activation. Alternative is invasive retiming/replacement of legacy collector, not recommended and not authorized. Await explicit user resolution before affected implementation/execution.
Other still-unresolved settings from prior task notes: recommend binary64 accumulation with solver-native velocity converted on input; startup bridge loads and validates saved mapping/prepared-reference against actual mesh, freezes their TASK-005 identities, matches owned cells by original global ID, transfers only local bin/reference/volume arrays to device, with global source-sum/volume/count reduction before errors. Do not use legacy runtime groups/reference interpolation. Native artifact loading/bridge details must preserve independent expected identities and reject missing/duplicate/mismatched owned coverage; multi-rank execution remains deferred as already agreed.
Baseline audit: runs/task011_four_actors_v1 retains per-step full owned u/dudx/rho/mu_lam/mu_sgs binary snapshots for all16 steps, native snapshots with u/rho/rhoE/mu_lam/mu_sgs, plus result.02000016.sles. docs/episodes-validation.md:88-91 documents coverage. No baseline insufficiency established by this inspection. Proposed unchanged-flow acceptance: exact numerical equality of retained flow arrays at all matching steps plus parsed final restart flow fields (not byte equality of whole files with potentially different metadata); score agreement is separate. Stop for clarification rather than silently relaxing if exact equality fails. CPU/device arithmetic tolerance proposed separately: abs(actual-CPU) <= 1e-12 + 1e-11*abs(CPU) for tiny binary64 fixtures; native velocity rounding must be reflected in CPU inputs. These precision choices await user approval. Concrete resource/launch commands will be published before execution after these gates are resolved.

User explicitly approved separate legacy-independent collector, binary64 accumulation of solver-native velocity, validated/frozen mapping/reference and exact numerical unchanged-flow comparison. User also approved deriving an a-priori scoring comparison bound from implemented arithmetic/fixture sizes rather than the earlier heuristic 1e-12+1e-11 relative proposal; that heuristic is withdrawn. Thresholds must be fixed before comparisons and not relaxed to pass.

Declared execution budgets before checks: CPU commands <=300s each, <=10min total, one numerical thread, <=2GiB RSS; builds <=2 jobs/1800s/16GiB host/5GiB files. Device fixtures only on idle GPU, <=256MiB explicit device storage, <=300s/command and <=10min total. Actual solver only on idle GPU/one rank, exactly16 new steps per main attempt, <=300s/attempt, <=1200s total, <=1GiB output, fresh run/output each attempt. All five visible GPUs busy at initial audit; no device/solver execution while occupied. Multi-rank execution deferred, not verified by one-rank evidence.

Implementation progress, not acceptance: separate native CUDA collector, strict Python preparation, C bridge/lifecycle hooks and MPI global source reduction path implemented; native and selected solver compile successfully. Coherent startup agreement now covers prepared-file hash, episode settings and policy-hash sequence; global original-ID coverage checked exactly once. Existing legacy collector/consumers unchanged. Read-only baseline audit found all133120 actual owned centres/volumes exactly equal to MLES and all186 TASK-011 artifact hashes preserved. Existing baseline reader self-comparison tests parsing only, NOT candidate flow preservation. Four-actor configs prepared in fresh runs/task012_four_actors_v1 (superseded/unlaunched) and v2 (current/unlaunched); no solver/device execution. All5 GPUs remain occupied. Final pre-comparison bounds recorded in evidence/task012/a-priori-bounds-final.json, derived only from baseline inputs and operation counts; mathematical review includes perturbed magnitudes in subsequent rounded divisions/squares/global sums near zero. Earlier a-priori-bounds.json is an intermediate pre-comparison calculation, not the final threshold. No device output was seen or tolerance fitted.
<!-- SECTION:NOTES:END -->
