---
id: TASK-45
title: Qualify feedback stability and initial-guess sensitivity
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-14 21:39'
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

User-approved scope decision: qualification is limited to C=kappa, zero and van Driest initial profiles on both meshes; do not claim convergence from arbitrary initial profiles. The retained laminar failure no longer blocks qualification solely because it remains unexplained. Study-v1 remains paused and immutable. Before future runs, predeclare a new three-start study with explicit controls, budgets, comparison rules and evidence-use rules; do not resume or alter study-v1. TASK-46 promotion remains blocked until the revised qualification is complete and controls are approved. The subsequent study-v2 is also paused and immutable after an in-scope extra-tight N128 C=kappa-start failure. Current authorized next phase is limited to the bounded diagnostic investigation below, followed by mandatory user review before any remaining TASK-45 work.

Bounded investigation and user gate: add diagnostic-only iteration logging, then predeclare one traced reproduction of study-v2 n128_kappa_review in a separate directory with the exact saved inputs, actor, controls and finite limits. Inspect all rejected attempts for decreasing residuals, stagnation, alternating velocity/C and persistent cell-local errors; a near-threshold terminal residual is not proof of a precision limit. Preserve study-v1, study-v2 and negative-regression-v1 unchanged. The diagnostic run is not qualification evidence or permission to adopt controls. After presenting the trace report, STOP: explicit user review and approval of the next plan are required before further diagnostic experiments, numerical fixes, new qualification solves, control adoption or the rest of TASK-45. TASK-46 remains blocked. This request updates task metadata only; do not implement logging or run tests/studies now.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A reproducibly frozen untrained state-only actor produces finite, bounded, measurably flow-changing C on the intended case; initial/candidate/final callback consistency is checked and constant-callback versus prescribed-field parity remains tested. No trained actor, coordinate labels or synthetic coefficient-recovery claim is required.
- [ ] #2 On unforced Re550 tanh a=2 N64 and N128, record controlled ordinary/tight and time-step variations using finite, explicit callback and solver budgets. Retain sustained momentum and interval profile checks, exact final deterministic C equality, numerical work/failure statuses, final velocity/C and per-run provenance. Compare width-weighted RMS, maximum and absolute bulk U+ ordinary-versus-tight differences with the existing provisional 2e-7 U+ working allowance; assess rather than assume its applicability to callbacks.
- [x] #3 Explicitly test callback/solver budget exhaustion and numerical nonconvergence: report and preserve attempts, pause qualification and block replay/selection/training promotion without automatic retry, budget increase, tolerance relaxation, noise redraw or partial acceptance. Approve only evidence-backed case-limited D13/D18 controls and finite budgets for TASK-46; if unresolved, keep the gate blocked for review.
- [ ] #4 For each mesh, compare fresh solves from the matching saved unforced C=kappa, zero velocity and sampled van Driest velocity profiles. Diagnose differences in final velocity (RMS/max/bulk U+) and physical C relative to measured tighter-control variation, report cross-mesh changes without asserting mesh independence, and investigate unresolved above-noise outcomes within this revised scope before claiming a unique equilibrium. Never substitute diagnostic starts for the required C=kappa training start. Preserve existing laminar results and the extra-tight failure as a documented, unexplained limitation, not a required pass or evidence of a fix. Limit conclusions to the tested initial-profile range; no arbitrary-start convergence claim.
- [x] #5 A separately predeclared, diagnostic-only investigation records every iteration/attempt of exactly one traced reproduction of the failed N128 C=kappa review trial, using unchanged saved inputs, actor, numerical controls and finite limits. Retain residual/worst-cell, velocity/C-change, timestep and stagnation/alternation evidence, provenance and outcomes; verify logging preserves solver/callback behaviour. Report observations and unresolved hypotheses without treating the run as qualification, automatically retrying or modifying budgets/tolerances.
- [ ] #6 Mandatory user review gate: after the bounded investigation report, stop and retain an explicit user decision approving the next plan before any further diagnostic experiment, numerical fix, qualification solve, control adoption or remaining TASK-45 work. Investigation completion or unexpected convergence does not release this gate. TASK-46 promotion stays blocked until revised qualification is complete and controls are separately approved.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Predeclared study manifest identifies actor weights/hash, callback response check, actual physics/mesh, independent initial-profile identities, ordinary/tight/time-step and relaxation controls, finite limits, comparison rules and retained outputs before qualification runs.
- [ ] #2 Save per-attempt resolved inputs, terminal profiles/C/diagnostics, counts, hashes and comparison report; update D13/D18 and the implementation guide/API study documentation during implementation with reviewed case-limited conclusions and remaining limitations. No source or documentation changes in this planning-only update.
- [ ] #3 Focused C++/Python regression and study checks cover nonconstant frozen inference, constant-field parity, exact final agreement, three independent initializations per mesh (C=kappa, zero and van Driest), with existing laminar evidence retained as a limitation, tightening/time-step comparisons, failure/budget reporting and noncommitment; run relevant Debug/Release checks and record commands, passes and gaps.
- [ ] #4 Review anomalous or failed cases within the revised three-start scope before adopting controls; keep the task open if that qualification fails. Preserve the excluded laminar failure as an unexplained limitation; resolving it is not a completion requirement. Hand off validated case-limited settings and fixed C=kappa training initialization to TASK-46, where training TOML and callback training integration are scoped. Do not claim arbitrary-start convergence or physical-model validation.
- [ ] #5 Present the bounded N128 kappa diagnostic report and record explicit user review/approval of the next plan before proceeding beyond the investigation. Preserve both paused studies and the existing laminar limitation; no automatic continuation or training promotion.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Current phase: bounded investigation of study-v2 n128_kappa_review, then mandatory user review. This replaces the previous execution plan; completed work and immutable evidence remain in the notes. The current request is task-metadata only; implementation awaits a later request to execute this phase.
1. Preserve study-v1, study-v2 and negative-regression-v1 byte-for-byte, including the excluded unexplained laminar failure. Record the original N128 kappa failure identity and hashes; do not resume either paused study.
2. Add opt-in diagnostic logging without changing the solver arithmetic, candidate updates, callback sequence/accounting, acceptance rules or budgets. For every iteration of every attempted step record attempt/iteration IDs, timestep, maximum full backward-Euler residual and its cell, maximum velocity and C changes, and indicators of identical successive velocities or alternating values. Retain sufficient candidate data to locate persistent cell-local discrepancies. Test observational behaviour and counted finite work with focused regressions; these checks are not additional qualification trials.
3. Before any diagnostic solve, freeze a new diagnostic-only manifest with exact saved n128_kappa_review inputs/settings, actor identity, instrumented source/build hashes, output schema and analysis rules. Permit exactly ONE traced reproduction in a separate directory: 100 iterations/attempt, 12 additional internal retries, 100000 callback calls, 20000 step attempts, 10000 simulated seconds and 60-second external guard, as in the failed trial. No driver retries, extra whole solves, larger budgets, relaxed tolerances or modified weights/starts. Retain failures, timeouts or nonreproduction; do not recover automatically.
4. Inspect the complete trace, including every rejected timestep, not just the last residual. Report evidence for continued decrease, unchanged-state stagnation, alternating velocity/C, and persistent worst-cell errors. Examine whether decreasing dt amplifies rounding in (U_new-U_old)/dt. Separate observations from hypotheses; do not assume insufficient iterations, oscillation or a precision floor from the terminal residual alone. Verify logging has not changed callback/solver semantics and report whether the original failure is reproduced. Diagnostic outputs cannot substitute for missing qualification cases.
5. USER REVIEW GATE — present retained evidence, instrumentation checks, limits/gaps and a proposed next step, then STOP. Require explicit user review and approval recorded in the task before continuing to any remaining TASK-45 work. Higher-precision recomputation, fixed-C comparisons, further reproductions, solver changes or additional qualification studies are NOT authorized by this phase, even if the reproduction unexpectedly converges. Do not adopt controls or mark qualification complete at this gate.
6. Only after explicit gate approval: follow the separately approved evidence-driven plan and any new predeclaration; complete the remaining revised three-start/two-mesh qualification, comparisons, regressions and reviewed D13/D18 handoff. Keep TASK-46 blocked until complete qualification and explicit control approval. No arbitrary-start convergence, mesh independence or physical-model validation claim.

Execution checkpoint: bounded investigation completed and report retained at docs/task-45-diagnostic-review.md. STOP at step 5 awaiting explicit user review and next-plan approval; do not execute step 6 or any further experiment/fix/solve. No controls adopted; TASK-46 remains blocked.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Predeclared study-v1 and ran independently generated N128 laminar/van-Driest ordinary/tight profiles (all qualified). Study paused exactly as required on n64_laminar_review: retries_exhausted, 0 accepted/13 rejected attempts, 1301 callback calls, last Picard residual 1.9857906430331695e-9 at dt=0.0048828125 against 1e-11. No rerun or relaxed tolerance/budget was applied. Earlier 17 callback attempts converged, including ordinary/tight/dt20/relaxation variants for kappa/zero and ordinary/tight variants for laminar. Remaining study cases are intentionally unrun; qualification and TASK-46 promotion remain blocked pending review. Adding partial-evidence reporting and Debug/Release regressions, not recovering the failed study.

Evidence: docs/task-45-feedback-stability.md, docs/task-45/study-v1/{manifest,evidence}.json and separately predeclared negative-regression-v1. 4 missing-profile baseline attempts succeeded; callback matrix has 17 sustained successes, 1 unexpected retries_exhausted failure, 40 unrun entries. Maximum completed N64 ordinary/tight difference 4.12133e-11 U+ (<provisional 2e-7); tight zero-start difference above measured noise is resolved by independently predeclared review repeat. Laminar review failure remains unresolved, N128 positive and four-start/cross-mesh comparisons incomplete. Ten retained expected negatives on both meshes verify callback/attempt/elapsed/Picard/numerical failure statuses and no eligibility; constant parity/final deterministic C checks pass. Fresh Debug/Release each pass 178 focused Python tests and 30 standalone checks (split CTest invocation avoids existing external-build Git-context test conflict). git diff --check passes. Initial environment and test-harness failures are retained in logs. The original unrun Picard negative manifest spec had invalid easy threshold=10 with max iterations=1; separate regression predeclares threshold=1, without mutating or resuming old study. Only AC1 and AC4 are checked; AC2/3 and overall completion remain blocked. No callback scientific defaults or training controls are adopted; task deliberately remains In Progress.

Generated study/log artifacts were force-added because /docs/task-[0-9]*/ is ignored, keeping the complete retained evidence available to version control. Source/document diff whitespace checks pass; raw compiler and initial pytest logs preserve their original trailing whitespace, which git diff --cached --check reports (no source-code whitespace defect). No commit was made.

User approved removing laminar initialization from the blocking qualification requirements. Required starts are now C=kappa, zero and van Driest on N64/N128. Ordinary/tight laminar runs converged and agreed closely with the anchor; only the extra-tight review failed before an accepted step. Large initial-profile change or a numerical precision limit are possible explanations, not established causes. Retain the failed run and all historical evidence as a limitation, without claiming a fix or arbitrary-start convergence. A newly predeclared study is required before later execution; study-v1 must not be resumed or changed. The historical four-start requirements and request to investigate the laminar failure before continuing are superseded by this scope decision. Qualification and TASK-46 promotion remain blocked pending the revised evidence and approval. User explicitly requested task update only: no further work now.

Continuation authorized by user. Test-first revised driver inventory/predeclaration from four starts to three; baseline 20 tests passed, intended red had 2 behavioral failures, green passed. Predeclared immutable study-v2 with actor/build/source/driver hashes, qualified saved initial-profile identities, unchanged six controls and finite budgets, comparison rules and explicit evidence-use policy. All 36 positive callback trials are fresh; only saved initial profiles and historical negative evidence are reused.
Study-v2 paused as required at in-scope n128_kappa_review: retries_exhausted / picard_iteration_limit, zero accepted and 13 rejected attempts, 1300 iterations, 1301 calls; last dt=.0048828125, residual/G=1.3542345033996234e-11 versus 1e-11. No rerun, budget increase, tolerance relaxation or recovery. 23 sustained successes verified, 1 failure, 12 unrun (N128 zero/van Driest). All 18 N64 cases completed. Maximum completed ordinary/tight RMS/max/bulk difference 2.47073e-11 U+; N64 zero above-noise flag resolves in predeclared review and van-Driest differences lie within noise. N128 noise lacks failed review anchor and diagnostic starts remain unmeasured. Ordinary kappa cross-mesh U+ RMS/max/bulk=.03995037/.32750789/.01544264; no mesh-independence claim.
Updated D13/D18, implementation guide, API/scripts/study documentation for revised scope and preserved laminar limitation. 220 historical study-v1/negative-regression-v1 files unchanged byte-for-byte. Both existing Debug/Release builds pass 180 focused Python tests and 30 split standalone CTest checks each; no C++/binding change or rebuild needed. git diff --check passes. Logs and full retained v2 attempts/results are under docs/task-45/{study-v2,continuation-v2}; ignored generated evidence force-added consistently with prior work. No commit made; full learner suite not run.
AC2/AC4 remain unchecked: revised qualification incomplete due to new in-scope failure. Only predeclaration DoD1 newly checked. Task remains In Progress and TASK-46 promotion blocked pending failure review and complete evidence/control approval; no callback defaults adopted, arbitrary-start convergence or physical-model validation claimed.

User agreed to diagnostic logging plus one bounded reproduction and requested a mandatory personal review gate before the rest of TASK-45. Recorded the investigation, unchanged limits, separate retained outputs, analysis rules and stop condition in the plan, description, AC5/AC6 and DoD5. Additional experiments or fixes require a new user decision. This action changes task metadata only; no implementation, tests, studies or source/document edits performed.

Execution authorized by user: proceeding only with approved opt-in logging, observational regression checks and one separately predeclared N128 kappa reproduction; mandatory review gate remains in force. Existing six-step plan retained unchanged.

Bounded investigation complete; mandatory user review gate active. Opt-in C++/Python completed-iteration observer added without solver arithmetic/control changes. Test-first baseline 11 passes, intended red 4 missing-API failures, then Debug/Release 185 focused Python tests and 30 split standalone CTest checks each passed. One predeclared diagnostic-v1 reproduction (exact saved study-v2 n128_kappa_review inputs/actor/controls; unchanged 100 iterations, 12 retries, 100000 calls, 20000 attempts, 10000 simulated seconds, 60-second guard) ended in 3.02016 s with exactly the original full raw result and callback audit: retries_exhausted/picard_iteration_limit, 0 accepted/13 rejected, 1300 iterations/1301 calls, residual 1.3542345033996234e-11 at dt=.0048828125. All 1300 iterations retained in trace.jsonl. All attempts initially decrease to ~1e-11; attempts 2-13 end in exact tiny two/four-state velocity/C cycles, no unchanged-state tails; first attempt has an irregular tail. Final attempt alternates worst cells 37/67, velocity changes 1.77636e-15, C changes 2.22045e-16; smaller dt increases spacing/dt scales but does not establish a precision floor or root cause. 368 files across study-v1/study-v2/negative-regression-v1 unchanged byte-for-byte. Evidence/report: docs/task-45/diagnostic-v1/{manifest,input,attempt-start,attempt,trace,result,summary,inspection} and checks/, docs/task-45-diagnostic-review.md; API/study documentation updated for diagnostic-only logging and stop gate. AC5 verified; AC6/DoD5 remain unchecked because next-plan approval is not yet received. Proposed, NOT executed: separately predeclared offline higher-precision residual breakdown of the two saved terminal candidates with velocity/C held fixed, no new solve or numerical changes. No additional experiments, recovery, qualification solves, control adoption or training promotion; historical laminar limitation retained. Full learner suite not run. No commit made; task remains In Progress and TASK-46 blocked.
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

author: @pi
created: 2026-10-14 21:13
---
Review needed: revised three-start study-v2 failed on extra-tight N128 C=kappa (required training start), before any accepted step. Residual 1.35423e-11 vs 1e-11, 13 rejected attempts/1301 calls. Need explicit authorization for a newly bounded diagnostic plan; no resumption, retries, budget increases or tolerance relaxation performed. Excluded historical laminar failure remains unexplained and is not the blocker.
---

author: @pi
created: 2026-10-14 21:28
---
User gate added: carry out only the separately predeclared logging/one-reproduction investigation when execution is requested, present findings, then STOP for explicit user review and next-plan approval before any remaining TASK-45 work. Do not interpret this task update as permission to execute now.
---

author: @pi
created: 2026-10-14 21:39
---
USER REVIEW REQUIRED: one bounded reproduction exactly matches the original failure. Complete trace shows tiny repeating velocity/C states (two/four-state tails), not evidence of continuing residual decrease or a proven precision limit. Review docs/task-45-diagnostic-review.md. Suggested next plan is offline higher-precision decomposition of the saved terminal pair only, without new solves or fixes; this is NOT authorized. Work stopped at the mandatory gate pending explicit user approval.
---
<!-- COMMENTS:END -->
