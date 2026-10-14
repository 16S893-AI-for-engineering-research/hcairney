---
id: TASK-45
title: Qualify feedback stability and initial-guess sensitivity
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-14 22:12'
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

User-approved scope decision: qualification is limited to C=kappa, zero and van Driest initial profiles on both meshes; do not claim convergence from arbitrary initial profiles. The retained laminar failure no longer blocks qualification solely because it remains unexplained. Study-v1 remains paused and immutable. Before future runs, predeclare a new three-start study with explicit controls, budgets, comparison rules and evidence-use rules; do not resume or alter study-v1. TASK-46 promotion remains blocked until the revised qualification is complete and controls are approved. The subsequent study-v2 is also paused and immutable after an in-scope extra-tight N128 C=kappa-start failure. The bounded investigation and user review are complete; the user-approved revised qualification plan below replaces the previous diagnostic-only next phase. The later execution request is recorded in the current state below.

Completed bounded investigation and reviewed decision: docs/task-45-diagnostic-review.md records the one traced reproduction of study-v2 n128_kappa_review. It reproduced the original failure exactly and retained tiny repeating velocity/C states across rejected attempts; neither a precision floor nor the cause is established. Preserve study-v1, study-v2, negative-regression-v1 and diagnostic-v1 unchanged. The diagnostic run remains diagnostic-only, not qualification evidence. The user reviewed the findings and approved dropping the 1e-11 Picard residual requirement from future qualification, using 1e-10 as the tight candidate instead. This is an explicit prospective scope/control decision, not automatic recovery or retrospective acceptance of failed attempts.

Approved future continuation: predeclare a new separate continuation before any solves. Replace the extra-tight review trial's Picard threshold with 1e-10 while retaining its stricter final steady residual/profile checks (1e-10), timestep/relaxation settings and finite limits. Compare matched 1e-9 versus 1e-10 Picard controls with other settings fixed where possible; report final velocity width-weighted RMS/max/absolute bulk U+ and physical C differences. Use timestep and relaxation comparisons to assess numerical variation, then complete C=kappa, zero and van Driest initial-profile comparisons on both meshes. The failed 1e-11 trial has no converged profile, so no direct 1e-11-versus-1e-10 equilibrium comparison is available. Retain it as evidence, not a required pass or proof of a numerical fix. Pause again on unexpected failure or unresolved above-noise differences; no automatic retries, budget increases or further tolerance relaxation. Qualification and separate user approval of case-limited controls remain required before TASK-46 training promotion.

Current state: the later user request authorized execution of the approved continuation. Separately predeclared study-v3 has completed all 42 fresh solves with no failures or unresolved above-noise differences; Debug/Release regression checks pass. Historical studies/diagnostics remain immutable. See docs/task-45-continuation-v3.md for complete evidence and proposed controls. Numerical qualification evidence is complete; separate user approval of case-limited D13/D18 controls remains pending before task completion or TASK-46 training promotion. The higher-precision diagnostic proposal was not selected or executed.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A reproducibly frozen untrained state-only actor produces finite, bounded, measurably flow-changing C on the intended case; initial/candidate/final callback consistency is checked and constant-callback versus prescribed-field parity remains tested. No trained actor, coordinate labels or synthetic coefficient-recovery claim is required.
- [x] #2 On unforced Re550 tanh a=2 N64 and N128, record controlled ordinary/tight and time-step variations using finite, explicit callback and solver budgets. Retain sustained momentum and interval profile checks, exact final deterministic C equality, numerical work/failure statuses, final velocity/C and per-run provenance. Compare width-weighted RMS, maximum and absolute bulk U+ ordinary-versus-tight differences with the existing provisional 2e-7 U+ working allowance; assess rather than assume its applicability to callbacks.
- [x] #3 Explicitly test callback/solver budget exhaustion and numerical nonconvergence: report and preserve attempts, pause qualification and block replay/selection/training promotion without automatic retry, budget increase, tolerance relaxation, noise redraw or partial acceptance. Approve only evidence-backed case-limited D13/D18 controls and finite budgets for TASK-46; if unresolved, keep the gate blocked for review.
- [x] #4 For each mesh, compare fresh solves from the matching saved unforced C=kappa, zero velocity and sampled van Driest velocity profiles. Diagnose differences in final velocity (RMS/max/bulk U+) and physical C relative to measured tighter-control variation, report cross-mesh changes without asserting mesh independence, and investigate unresolved above-noise outcomes within this revised scope before claiming a unique equilibrium. Never substitute diagnostic starts for the required C=kappa training start. Preserve existing laminar results and the extra-tight failure as a documented, unexplained limitation, not a required pass or evidence of a fix. Limit conclusions to the tested initial-profile range; no arbitrary-start convergence claim.
- [x] #5 A separately predeclared, diagnostic-only investigation records every iteration/attempt of exactly one traced reproduction of the failed N128 C=kappa review trial, using unchanged saved inputs, actor, numerical controls and finite limits. Retain residual/worst-cell, velocity/C-change, timestep and stagnation/alternation evidence, provenance and outcomes; verify logging preserves solver/callback behaviour. Report observations and unresolved hypotheses without treating the run as qualification, automatically retrying or modifying budgets/tolerances.
- [x] #6 Mandatory user review gate: after the bounded investigation report, stop and retain an explicit user decision approving the next plan before any further diagnostic experiment, numerical fix, qualification solve, control adoption or remaining TASK-45 work. Investigation completion or unexpected convergence does not release this gate. TASK-46 promotion stays blocked until revised qualification is complete and controls are separately approved.
- [x] #7 The revised continuation is separately predeclared and does not require Picard tolerance 1e-11. Assess tight Picard 1e-10 through matched 1e-9/1e-10 comparisons, retaining the replacement review trial's stricter final steady residual/profile checks and finite limits. Quantify final velocity RMS/max/absolute bulk U+ and physical C differences, and estimate numerical variation using timestep/relaxation controls before completing the three-start/two-mesh qualification. Preserve all failed historical 1e-11 attempts unchanged; do not assert a precision limit, a fix or a converged 1e-11 comparison. Pause on unexpected failures or unresolved differences; require separate user approval before training-control adoption.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Predeclared study manifest identifies actor weights/hash, callback response check, actual physics/mesh, independent initial-profile identities, ordinary/tight/time-step and relaxation controls, finite limits, comparison rules and retained outputs before qualification runs.
- [ ] #2 Save per-attempt resolved inputs, terminal profiles/C/diagnostics, counts, hashes and comparison report; update D13/D18 and the implementation guide/API study documentation during implementation with reviewed case-limited conclusions and remaining limitations. No source or documentation changes in this planning-only update.
- [x] #3 Focused C++/Python regression and study checks cover nonconstant frozen inference, constant-field parity, exact final agreement, three independent initializations per mesh (C=kappa, zero and van Driest), with existing laminar evidence retained as a limitation, tightening/time-step comparisons, failure/budget reporting and noncommitment; run relevant Debug/Release checks and record commands, passes and gaps.
- [ ] #4 Review anomalous or failed cases within the revised three-start scope before adopting controls; keep the task open if that qualification fails. Preserve the excluded laminar failure as an unexplained limitation; resolving it is not a completion requirement. Hand off validated case-limited settings and fixed C=kappa training initialization to TASK-46, where training TOML and callback training integration are scoped. Do not claim arbitrary-start convergence or physical-model validation.
- [x] #5 Present the bounded N128 kappa diagnostic report and record explicit user review/approval of the next plan before proceeding beyond the investigation. Preserve both paused studies and the existing laminar limitation; no automatic continuation or training promotion.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Current phase: study-v3 numerical evidence complete; awaiting separate user approval of proposed controls. No further solve, recovery or TASK-46 implementation is required or authorized by this handoff.
1. DONE: Preserve all 389 historical study-v1/study-v2/negative-regression-v1/diagnostic-v1 files byte-for-byte, including failed 1e-11 attempts and the unexplained excluded laminar limitation. No precision floor or root-cause/fix claim.
2. DONE: Test-first add explicit revised-continuation mode, predeclare immutable study-v3 with 42 fresh runs, frozen actor/hash, source/build/driver provenance, independently saved starts, comparison rules and finite limits; no historical positive equilibrium substitutes.
3. DONE: Run all three starts and both meshes at ordinary/tight/dt20/relaxation/review controls. Replacement review uses Picard=1e-10, final residual/profile=1e-10, dt20, relaxation .7, unchanged 100 iterations/12 retries/100000 calls/20000 attempts/10000 simulated seconds/60-second external guard. Matched review_picard9 differs only in Picard=1e-9. All 42 converge with sustained checks and exact deterministic final C.
4. DONE: Quantify U+ RMS/max/absolute bulk and physical C, timestep/relaxation noise, initial-profile and cross-mesh changes. Zero-start flags resolve under predeclared review; no unresolved above-noise differences. Failed 1e-11 trial has no converged comparison profile.
5. DONE: Independently verify evidence/final C/historical hashes, run focused Debug/Release checks (187 Python tests and 30 CTest checks each), retain logs and update D13/D18, implementation guide, API/script/study docs. No training TOML, rewards, replay, learned actor or numerical solver change.
6. PENDING USER APPROVAL: propose case-limited ordinary dt40/relaxation .7/Picard=1e-9/final=1e-8/K=3 with unchanged finite budgets and matching saved C=kappa start; tight checks Picard=1e-10/final=1e-9 and 2e-7 U+ working screen. User approval of execution is not control adoption. Keep TASK-45 In Progress and TASK-46 blocked until separate approval; do not silently adopt defaults.

7. User explicitly approved the proposed settings and requested closure. Record adopted case-limited D13/D18 controls and rationale in decision/guide/API/study documentation; preserve all raw evidence, including its original pending-review gate. Reverify hashes/final fields and focused evidence checks, complete remaining DoD items and mark TASK-45 Done. TASK-46 wiring remains future work; do not begin it.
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

User review decision recorded: user approved the revised plan to drop the 1e-11 Picard tolerance requirement and investigate final-profile sensitivity using tight Picard 1e-10, matched 1e-9/1e-10 comparisons, retained stricter final steady checks, timestep/relaxation variation and the remaining three-start/two-mesh qualification. The approval follows review of docs/task-45-diagnostic-review.md and discussion of near-precision velocity cycles. It does not establish an unavoidable precision floor, accept failed trials, or adopt training controls. Existing studies and diagnostic evidence remain immutable. A new separately predeclared continuation is required; no automatic recovery. The prior proposal for offline higher-precision diagnostics is not selected. AC6/DoD5 user-review checkpoint is satisfied by this explicit decision, but actual continuation is PAUSED: the user expressly requested task update only and no further work yet. TASK-45 remains In Progress; TASK-46 remains blocked until complete qualification and separate control approval. No implementation, manifest, tests, studies, diagnostics or source/document changes performed in this update.

User later authorized continuation execution. Test-first baseline 22 passes after retained base-Python missing-pytest failure; intended red missing revised API, then green. Frozen study-v3 predeclares 42 fresh three-start/two-mesh runs with review Picard=1e-10 and matched 1e-9 controls (all other settings identical); all 42 sustain convergence/exact final C, no failure or unrun entry. 854 accepted/0 rejected steps, 10125 iterations/10209 calls; max per-run 30 steps/357 iterations/359 calls. Ordinary/tight U+ RMS/max/bulk maxima=2.19619e-11/2.47073e-11/2.16517e-11; matched Picard=1.81897e-14/1.95399e-14/1.80944e-14. Zero-start tight differences exceed measured noise on both meshes but predeclared review resolves them (max 3.19744e-14/2.48690e-14); van-Driest and C differences within noise. No unresolved flags. All 389 historical files hash-checked unchanged; no precision floor/fix/general uniqueness/physical-validation claim. Evidence/report: docs/task-45/study-v3, docs/task-45/continuation-v3, docs/task-45-continuation-v3.md. Debug/Release each pass 187 focused Python and 30 split standalone checks; existing diagnostic-capable builds reused, no C++/binding change. Full learner suite/training not run. Source and staged evidence whitespace checks pass; generated ignored evidence force-added, no commit. AC2/4/7 and DoD3 checked against evidence. Proposed ordinary controls/unchanged limits and fixed matching C=kappa start await separate user adoption approval; DoD2/4 and terminal status remain pending. TASK-45 stays In Progress and TASK-46 remains blocked.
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

author: @pi
created: 2026-10-14 21:57
---
User approved dropping the 1e-11 Picard requirement and the revised profile-sensitivity qualification plan. Replacement review uses Picard 1e-10 while keeping stricter steady checks and finite limits; new manifest/outputs required, old evidence unchanged. User review gate satisfied for this plan, NOT training-control adoption. Explicit request: update task only, do not continue work yet. Execution stays paused until requested.
---

author: @pi
created: 2026-10-14 22:07
---
Numerical evidence is complete: study-v3 has 42 successes, no failures or unresolved differences. Please review docs/task-45-continuation-v3.md and separately approve the proposed case-limited ordinary controls/budgets before TASK-45 closure and TASK-46 release. No control adoption or training promotion has occurred.
---
<!-- COMMENTS:END -->
