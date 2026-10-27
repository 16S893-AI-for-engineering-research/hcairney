---
id: TASK-012
title: Implement all-cell device means and terminal bin reductions
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-27 18:05'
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

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TASK-005 handoff alignment only: docs/returns.md and src/channel_sgs/returns.py define the bin-profile objective and summary v1. Changing bin membership can change global-volume return; processor redistribution with fixed membership cannot change the mathematical objective. No device implementation or verification performed by this update.

Clarification decisions: support distributed ranks, using existing solver MPI_Allreduce patterns where suitable; combine owned-cell bin source sums/volumes/counts globally before calculating errors. Audit existing solver accumulation and its allocation/reset/sample/finalization timing before selecting an implementation; do not assume a new collector is necessary or existing legacy statistics satisfy TASK-005. Initial inspection found double rl_accum_u_d and rl_accum_step_count in cti_solver_ig_gpu.cu, and existing accumulation consumers plus MPI_Allreduce of observed/reference weighted sums and volumes in charles_ig.cu around lines 2009-2030. Full audit pending. User requires a bounded actual-solver GPU validation based on existing runs, following TASK-011 fresh-directory/input-preservation practice; publish exact resources/commands before execution, include distributed verification rather than treating a one-rank run as proof of MPI integration. Double accumulation with solver-native velocity input was recommended, not yet explicitly approved. Runtime mapping/reference loading approach remains to be explained/resolved. No implementation or solver execution performed during clarification.

Further user-approved validation scope: implement distributed-rank reduction support now, but defer explicit actual multi-rank validation until multi-rank training work. Do not treat single-rank evidence as distributed verification; report the distributed path as implemented but not concretely multi-rank validated. Reuse the TASK-011 four-actor/16-step case in a fresh run/output directory with the same inputs/settings and preserve its existing artifacts. Verify collector/solver modifications are observational only and do not alter the actual flow trajectory: compare against the TASK-011 baseline at matching steps using retained flow fields/restart data and independent checks, auditing available baseline coverage and defining comparison precision before execution. Scoring correctness and unchanged-flow verification are separate checks; matching scores alone cannot prove unchanged flow. No implementation or solver execution performed by this clarification update.

MANDATORY STOP / USER CLARIFICATION GATE: Audit findings requiring clarification must stop implementation and execution of the affected work until the user explicitly resolves them. Record the finding, supporting evidence, affected agreed requirements and proposed options in the task, then ask the user; do not proceed on assumptions or silently change scope, scoring semantics, solver timing, flow calculations, numerical acceptance criteria or validation commitments. This includes conflicts between existing accumulation and the agreed scoring contract, changes that could affect flow evolution, and insufficient TASK-011 baseline evidence to establish unchanged flow. Unaffected read-only investigation may continue, but the unresolved decision must not be implemented or tested through solver execution before explicit user clarification.
<!-- SECTION:NOTES:END -->
