---
id: TASK-010
title: Integrate direct C_S² SGS coefficient application
status: To Do
assignee: []
created_date: '2026-10-24 22:15'
updated_date: '2026-10-26 02:40'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-009
references:
  - implementation_plan.md
type: task
ordinal: 10000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.5. Source: implementation_plan.md §§3–4, 7, and §8 Stage 2. User-approved boundary: this task owns initial real CharLES integration of TASK-009 field preparation/inference and direct SGS coefficient application.

Connect the same project-local TASK-009 native component to actual CharLES device arrays and its stream; do not create a second inference implementation. Add the separate explicit local adapter build path and necessary selected-solver hooks, without enabling/reusing smarties integration. Schedule existing CharLES velocity filtering and gradient operations whenever either actor or critic needs pi10, passing gradients of filtered velocity to local feature construction. The critic remains learner-side. Verify actual types/layouts/source precision, owned-cell validity, buffer/stream lifetime and ordering against the selected solver.

Consume clipped C_S² directly, preserving strain, filter-width, density, viscosity cap and RK-stage retention conventions. TASK-009 owns standalone native reading/features/inference; this task owns their solver connection and actual solver-stream/filter verification. Exclude episode collection, live orchestration, policy boundary replacement and expensive scientific validation. Inspect cti_solver_ig_gpu.cu and charles_ig.cu anchors in §7; preserve legacy smarties.

Session boundary: future implementation plus small deterministic tests and explicitly approved bounded solver build/GPU/CFD smoke checks. Announce/document CPU/GPU/CFD budgets before execution; long validation is a handoff, not implicit authorization. Review prerequisite handoffs/current code before planning. Keep project-specific implementation under channel_sgs, with only necessary hooks/build integration in the selected external CharLES source. Reference projects remain inspection-only. This clarification authorizes Backlog edits only, not source edits/builds/tests or runs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The separate local adapter/build option connects the reusable TASK-009 component to actual CharLES fields and solver stream without RANS/smarties dependencies or altered legacy behavior. Confirm field types/layouts/source precision and owned-cell validity, output lifetime and stream ordering; no per-cell Python callbacks or normal per-step host field transfers.
- [ ] #2 Existing CharLES velocity filtering followed by gradient construction is scheduled whenever either independently configured model requires pi10. Local pi10 consumes grad(filtered velocity), not filter(velocity gradient). Bounded actual-solver evidence verifies field preparation and real stream scheduling; standalone fixtures alone do not establish this.
- [ ] #3 Adapter consumes clipped C_S² directly while preserving existing strain, filter-width, density, viscosity cap and RK-stage retention conventions. No double squaring occurs.
- [ ] #4 Bounded equivalence tests show a=c² reproduces old C_S=c behavior including caps and retained fields. Diagnostics distinguish raw prediction, mapped/clipped action and viscosity-cap activity; capped viscosity is not mislabeled as unconstrained action.
- [ ] #5 Invalid deployments fail before use; evaluation failures/nonfinite fields/results/CUDA errors prevent action consumption and advancement without silent action fallback. Solver integration checks TASK-009 failure reporting before using outputs.
- [ ] #6 Exact required solver hooks, separate build configuration and bounded integration/equivalence commands/results are documented. Legacy smarties regression checks remain valid or explicitly blocked. Unavailable GPU/CharLES checks are explicitly blocked, not inferred from mocks or standalone tests.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
- [ ] #4 Record actual solver hook/build changes, field/precision/stream/filter contracts, invocation order, ownership and failure handling, plus exact bounded solver/GPU/equivalence commands and artifacts. Distinguish standalone TASK-009 evidence from real solver evidence and explicitly blocked checks.
- [ ] #5 Before any solver build or GPU/CFD smoke execution obtain explicit approval with prerequisites and CPU/GPU/CFD resource/time/output limits. Report standalone tests, actual integration and long-run/physical validation separately; do not claim later lifecycle or scientific gates passed.
<!-- DOD:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved boundary clarification only; leave To Do and retain TASK-009 dependency.
- TASK-009 delivers a standalone C++/CUDA library and test executable without invoking/linking CharLES. Reuse its API/weights/features/inference unchanged where possible; this task supplies actual solver arrays/stream and connects execution to the SGS path.
- Real filtering is owned here: reuse existing CharLES velocity filter and gradient operations; prepare gradients whenever actor OR critic requires pi10, while keeping critic evaluation in Python. TASK-009 only consumes supplied filtered-velocity gradients.
- Actual solver-stream execution, solver build/hooks, filtering integration and coefficient/RK equivalence are TASK-010 evidence, not TASK-009 claims. One environment/one rank remains the initial boundary.
- Maintain solver ownership of fields/stream, explicit local weight/work/output buffer lifetime and failure-before-application behavior. Do not add per-step allocations or device-wide synchronization to normal inference.
- Separate explicit approval/budget is required before solver compilation or bounded CFD/GPU checks; no such execution is authorized by this task-text update. Episode lifecycle, collection and live policy replacement remain later tasks.
- The agreed task boundary supersedes original TASK-009 real-filter/solver-stream wording; implementation_plan.md/docs updates remain deferred to source implementation.
<!-- SECTION:NOTES:END -->
