---
id: TASK-45
title: Qualify feedback stability and initial-guess sensitivity
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-14 21:08'
labels:
  - decision-needed
milestone: m-7
dependencies:
  - TASK-44
references:
  - implementation_guide.md
ordinal: 45000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.2; 6.5; 7 Phase 9; DECISIONS.md D13/D18.

Purpose: qualify the TASK-44 implicit frozen flow-dependent callback for the unforced Re550 state-only study before TASK-46 connects it to training. Mechanism/parity tests alone do not establish feedback stability. No trained actor is required: construct and freeze an untrained state-only actor with predeclared weights chosen to give measurable, nonconstant physical C as velocity changes. Do not fit it to DNS or treat the sampled van Driest coefficient field as state-only labels; the actor sees local chi, not wall position. Van Driest is an initial-velocity diagnostic and prescribed-field comparison.

Approved scope: unforced Re550, tanh a=2 N64 and N128. Start production-protocol solves from the saved unforced C=kappa profile on the matching mesh. Compare diagnostic starts from that profile, zero velocity and saved sampled van Driest equilibria on each mesh. Laminar initialization is excluded from the required qualification matrix because future training uses the matching saved C=kappa start. Preserve all existing laminar evidence, including the failed extra-tight run, as a documented limitation; removing this requirement does not establish the cause of the failure or fix it. TASK-22/23 fixed-field controls and 2e-7 U+ ordinary-versus-tight working allowance are starting points, not qualified callback defaults. Predeclare variations, finite budgets and analysis rules before study runs. Use callback tightening evidence to assess that provisional allowance; compare alternative-guess results against measured callback numerical noise, not against 2e-7 alone. Distinguish a flagged difference from a proven distinct equilibrium.

Boundary: keep TASK-44 callback semantics (velocity-only relaxation, exact deterministic final C agreement, sustained momentum/profile checks and counted finite callback calls). No callback training, reward/replay operations or automatic recovery. Training TOML configuration and wiring belong to TASK-46, not this task. Record only case-limited D13/D18 settings and limitations; test success is not physical-model validation.

User-approved scope decision: qualification is limited to C=kappa, zero and van Driest initial profiles on both meshes; do not claim convergence from arbitrary initial profiles. The retained laminar failure no longer blocks qualification solely because it remains unexplained. Study-v1 remains paused and immutable. Before future runs, predeclare a new three-start study with explicit controls, budgets, comparison rules and evidence-use rules; do not resume or alter study-v1. TASK-46 promotion remains blocked until the revised qualification is complete and controls are approved. This update records the decision only: do not continue implementation or run studies/tests until the user asks.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A reproducibly frozen untrained state-only actor produces finite, bounded, measurably flow-changing C on the intended case; initial/candidate/final callback consistency is checked and constant-callback versus prescribed-field parity remains tested. No trained actor, coordinate labels or synthetic coefficient-recovery claim is required.
- [ ] #2 On unforced Re550 tanh a=2 N64 and N128, record controlled ordinary/tight and time-step variations using finite, explicit callback and solver budgets. Retain sustained momentum and interval profile checks, exact final deterministic C equality, numerical work/failure statuses, final velocity/C and per-run provenance. Compare width-weighted RMS, maximum and absolute bulk U+ ordinary-versus-tight differences with the existing provisional 2e-7 U+ working allowance; assess rather than assume its applicability to callbacks.
- [x] #3 Explicitly test callback/solver budget exhaustion and numerical nonconvergence: report and preserve attempts, pause qualification and block replay/selection/training promotion without automatic retry, budget increase, tolerance relaxation, noise redraw or partial acceptance. Approve only evidence-backed case-limited D13/D18 controls and finite budgets for TASK-46; if unresolved, keep the gate blocked for review.
- [ ] #4 For each mesh, compare fresh solves from the matching saved unforced C=kappa, zero velocity and sampled van Driest velocity profiles. Diagnose differences in final velocity (RMS/max/bulk U+) and physical C relative to measured tighter-control variation, report cross-mesh changes without asserting mesh independence, and investigate unresolved above-noise outcomes within this revised scope before claiming a unique equilibrium. Never substitute diagnostic starts for the required C=kappa training start. Preserve existing laminar results and the extra-tight failure as a documented, unexplained limitation, not a required pass or evidence of a fix. Limit conclusions to the tested initial-profile range; no arbitrary-start convergence claim.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Predeclared study manifest identifies actor weights/hash, callback response check, actual physics/mesh, independent initial-profile identities, ordinary/tight/time-step and relaxation controls, finite limits, comparison rules and retained outputs before qualification runs.
- [ ] #2 Save per-attempt resolved inputs, terminal profiles/C/diagnostics, counts, hashes and comparison report; update D13/D18 and the implementation guide/API study documentation during implementation with reviewed case-limited conclusions and remaining limitations. No source or documentation changes in this planning-only update.
- [ ] #3 Focused C++/Python regression and study checks cover nonconstant frozen inference, constant-field parity, exact final agreement, three independent initializations per mesh (C=kappa, zero and van Driest), with existing laminar evidence retained as a limitation, tightening/time-step comparisons, failure/budget reporting and noncommitment; run relevant Debug/Release checks and record commands, passes and gaps.
- [ ] #4 Review anomalous or failed cases within the revised three-start scope before adopting controls; keep the task open if that qualification fails. Preserve the excluded laminar failure as an unexplained limitation; resolving it is not a completion requirement. Hand off validated case-limited settings and fixed C=kappa training initialization to TASK-46, where training TOML and callback training integration are scoped. Do not claim arbitrary-start convergence or physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Decision-only update; execution remains paused until the user requests further work. This plan supersedes the original four-start plan; historical implementation notes and study-v1 evidence remain unchanged.

1. Preserve study-v1, all successful and failed laminar attempts, and negative-regression-v1 without rerunning or modifying them. Exclude laminar initialization from the required qualification matrix; its failure remains unexplained and is not treated as fixed or passed.
2. Before future solves, predeclare a new study for unforced Re550 tanh a=2 N64/N128 using the matching saved C=kappa, zero and sampled van Driest profiles. Reuse qualified saved initial profiles and the frozen untrained actor; record identities/hashes. Explicitly declare controls, finite budgets, comparison rules and whether/how existing evidence may be used. Do not resume study-v1.
3. Complete the revised three-start/two-mesh tightening, time-step and relaxation comparisons under the new predeclaration. Retain sustained momentum/profile checks, exact deterministic final C equality, finite counted work, terminal outputs and provenance. Stop on unexpected in-scope failures without recovery; do not loosen tolerances or raise budgets to bypass a failure.
4. Assess ordinary/tight differences against the provisional 2e-7 U+ allowance and measured callback noise; investigate unresolved in-scope above-noise differences and report cross-mesh changes without claiming mesh independence or arbitrary-start convergence.
5. Retain expected-failure, noncommitment, constant-callback parity and deterministic final-agreement checks; run relevant focused Debug/Release checks when execution resumes.
6. During later implementation, update D13/D18, the implementation guide and study/API documentation to reflect the revised scope, preserved laminar limitation and evidence-backed case-limited conclusions. Keep TASK-46 promotion blocked until the revised qualification and control approval are complete; preserve C=kappa as the required training start.

No implementation, study execution, tests or documentation edits are authorized by this task-metadata update.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Predeclared study-v1 and ran independently generated N128 laminar/van-Driest ordinary/tight profiles (all qualified). Study paused exactly as required on n64_laminar_review: retries_exhausted, 0 accepted/13 rejected attempts, 1301 callback calls, last Picard residual 1.9857906430331695e-9 at dt=0.0048828125 against 1e-11. No rerun or relaxed tolerance/budget was applied. Earlier 17 callback attempts converged, including ordinary/tight/dt20/relaxation variants for kappa/zero and ordinary/tight variants for laminar. Remaining study cases are intentionally unrun; qualification and TASK-46 promotion remain blocked pending review. Adding partial-evidence reporting and Debug/Release regressions, not recovering the failed study.

Evidence: docs/task-45-feedback-stability.md, docs/task-45/study-v1/{manifest,evidence}.json and separately predeclared negative-regression-v1. 4 missing-profile baseline attempts succeeded; callback matrix has 17 sustained successes, 1 unexpected retries_exhausted failure, 40 unrun entries. Maximum completed N64 ordinary/tight difference 4.12133e-11 U+ (<provisional 2e-7); tight zero-start difference above measured noise is resolved by independently predeclared review repeat. Laminar review failure remains unresolved, N128 positive and four-start/cross-mesh comparisons incomplete. Ten retained expected negatives on both meshes verify callback/attempt/elapsed/Picard/numerical failure statuses and no eligibility; constant parity/final deterministic C checks pass. Fresh Debug/Release each pass 178 focused Python tests and 30 standalone checks (split CTest invocation avoids existing external-build Git-context test conflict). git diff --check passes. Initial environment and test-harness failures are retained in logs. The original unrun Picard negative manifest spec had invalid easy threshold=10 with max iterations=1; separate regression predeclares threshold=1, without mutating or resuming old study. Only AC1 and AC4 are checked; AC2/3 and overall completion remain blocked. No callback scientific defaults or training controls are adopted; task deliberately remains In Progress.

Generated study/log artifacts were force-added because /docs/task-[0-9]*/ is ignored, keeping the complete retained evidence available to version control. Source/document diff whitespace checks pass; raw compiler and initial pytest logs preserve their original trailing whitespace, which git diff --cached --check reports (no source-code whitespace defect). No commit was made.

User approved removing laminar initialization from the blocking qualification requirements. Required starts are now C=kappa, zero and van Driest on N64/N128. Ordinary/tight laminar runs converged and agreed closely with the anchor; only the extra-tight review failed before an accepted step. Large initial-profile change or a numerical precision limit are possible explanations, not established causes. Retain the failed run and all historical evidence as a limitation, without claiming a fix or arbitrary-start convergence. A newly predeclared study is required before later execution; study-v1 must not be resumed or changed. The historical four-start requirements and request to investigate the laminar failure before continuing are superseded by this scope decision. Qualification and TASK-46 promotion remain blocked pending the revised evidence and approval. User explicitly requested task update only: no further work now.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-14 21:00
---
Review needed: extra-tight N64 laminar start fails before any accepted step (13 rejected attempts/1301 calls; last residual 1.98579e-9 versus 1e-11 at dt .0048828125). May expose transient finite-precision residual limits, but retained last-failure evidence does not prove that cause. Authorize a new bounded diagnostic plan before any further qualification runs; do not recover by raising budgets or loosening tolerances.
---

author: @pi
created: 2026-10-14 21:08
---
Decision approved: exclude laminar initialization from the required qualification matrix and retain its failure as a documented limitation. Require C=kappa, zero and van Driest starts on both meshes, with a new predeclaration before any future runs. Do not resume study-v1. This is a task-only update; execution stays paused until requested.
---
<!-- COMMENTS:END -->
