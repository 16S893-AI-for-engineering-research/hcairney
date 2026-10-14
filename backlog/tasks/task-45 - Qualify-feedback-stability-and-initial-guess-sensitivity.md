---
id: TASK-45
title: Qualify feedback stability and initial-guess sensitivity
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-14 21:00'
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

Approved scope: unforced Re550, tanh a=2 N64 and N128. Start production-protocol solves from the saved unforced C=kappa profile on the matching mesh. Compare diagnostic starts from that profile, zero velocity, saved laminar and van Driest equilibria (independently generate/qualify and identify any missing N128 profiles before comparisons). TASK-22/23 fixed-field controls and 2e-7 U+ ordinary-versus-tight working allowance are starting points, not qualified callback defaults. Predeclare variations, finite budgets and analysis rules before study runs. Use callback tightening evidence to assess that provisional allowance; compare alternative-guess results against measured callback numerical noise, not against 2e-7 alone. Distinguish a flagged difference from a proven distinct equilibrium.

Boundary: keep TASK-44 callback semantics (velocity-only relaxation, exact deterministic final C agreement, sustained momentum/profile checks and counted finite callback calls). No callback training, reward/replay operations or automatic recovery. Training TOML configuration and wiring belong to TASK-46, not this task. Record only case-limited D13/D18 settings and limitations; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A reproducibly frozen untrained state-only actor produces finite, bounded, measurably flow-changing C on the intended case; initial/candidate/final callback consistency is checked and constant-callback versus prescribed-field parity remains tested. No trained actor, coordinate labels or synthetic coefficient-recovery claim is required.
- [ ] #2 On unforced Re550 tanh a=2 N64 and N128, record controlled ordinary/tight and time-step variations using finite, explicit callback and solver budgets. Retain sustained momentum and interval profile checks, exact final deterministic C equality, numerical work/failure statuses, final velocity/C and per-run provenance. Compare width-weighted RMS, maximum and absolute bulk U+ ordinary-versus-tight differences with the existing provisional 2e-7 U+ working allowance; assess rather than assume its applicability to callbacks.
- [ ] #3 For each mesh, compare fresh solves from the matching saved unforced C=kappa, zero velocity, saved laminar and sampled van Driest velocity profiles. Diagnose differences in final velocity (RMS/max/bulk U+) and physical C relative to measured tighter-control variation, report cross-mesh changes without asserting mesh independence, and investigate any unresolved above-noise outcomes before claiming a unique equilibrium. Never substitute these diagnostic starts for the required training start.
- [x] #4 Explicitly test callback/solver budget exhaustion and numerical nonconvergence: report and preserve attempts, pause qualification and block replay/selection/training promotion without automatic retry, budget increase, tolerance relaxation, noise redraw or partial acceptance. Approve only evidence-backed case-limited D13/D18 controls and finite budgets for TASK-46; if unresolved, keep the gate blocked for review.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Predeclared study manifest identifies actor weights/hash, callback response check, actual physics/mesh, independent initial-profile identities, ordinary/tight/time-step and relaxation controls, finite limits, comparison rules and retained outputs before qualification runs.
- [ ] #2 Focused C++/Python regression and study checks cover nonconstant frozen inference, constant-field parity, exact final agreement, four independent initializations per mesh, tightening/time-step comparisons, failure/budget reporting and noncommitment; run relevant Debug/Release checks and record commands, passes and gaps.
- [ ] #3 Save per-attempt resolved inputs, terminal profiles/C/diagnostics, counts, hashes and comparison report; update D13/D18 and the implementation guide/API study documentation during implementation with reviewed case-limited conclusions and remaining limitations. No source or documentation changes in this planning-only update.
- [ ] #4 Review anomalous or failed cases before adopting controls; keep the task open if qualification fails. Hand off validated settings and fixed C=kappa training initialization to TASK-46, where training TOML and callback training integration are scoped. Do not claim physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse verified N64 TASK-22 and N128 TASK-23 C=kappa packages; predeclare and independently generate missing N128 laminar/van-Driest ordinary/tight zero-start profiles with the standalone runner.
2. Add a test-first, offline study driver with an explicitly weighted one-input untrained frozen Actor, canonical weight hash and measured response checks. Freeze inputs/controls/comparison rules before solves.
3. Run each mesh and each of four independent starts with ordinary, tenfold tight, dt20 ordinary/tight, tight relaxation0.5 and hundredfold-tight review controls. Use finite original solver limits plus 100000 callback calls and 60s external guard per attempt; stop on unexpected failures without recovery.
4. Preserve subprocess attempts, resolved settings, full final U/C/diagnostics, callback audits, initial/source hashes and comparison evidence. Measure tighter-control noise separately from the provisional 2e-7 screen, conservatively report cross-mesh differences and flag unresolved outcomes.
5. Exercise callback, attempt, elapsed and Picard exhaustion as explicitly expected negative controls, with promotion blocked; verify constant callback parity and exact deterministic final agreement.
6. Run focused Python and standalone Debug/Release checks, document case-limited evidence and propose D13/D18 settings for review. Keep qualification/training promotion blocked if evidence or required control approval remains unresolved.

7. Qualification paused on the retained n64_laminar_review failure. Do not rerun study-v1. Partial reporting, independent expected-failure regressions and documentation are complete; review and a newly predeclared investigation are required before the remaining matrix or TASK-46 handoff can proceed.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Predeclared study-v1 and ran independently generated N128 laminar/van-Driest ordinary/tight profiles (all qualified). Study paused exactly as required on n64_laminar_review: retries_exhausted, 0 accepted/13 rejected attempts, 1301 callback calls, last Picard residual 1.9857906430331695e-9 at dt=0.0048828125 against 1e-11. No rerun or relaxed tolerance/budget was applied. Earlier 17 callback attempts converged, including ordinary/tight/dt20/relaxation variants for kappa/zero and ordinary/tight variants for laminar. Remaining study cases are intentionally unrun; qualification and TASK-46 promotion remain blocked pending review. Adding partial-evidence reporting and Debug/Release regressions, not recovering the failed study.

Evidence: docs/task-45-feedback-stability.md, docs/task-45/study-v1/{manifest,evidence}.json and separately predeclared negative-regression-v1. 4 missing-profile baseline attempts succeeded; callback matrix has 17 sustained successes, 1 unexpected retries_exhausted failure, 40 unrun entries. Maximum completed N64 ordinary/tight difference 4.12133e-11 U+ (<provisional 2e-7); tight zero-start difference above measured noise is resolved by independently predeclared review repeat. Laminar review failure remains unresolved, N128 positive and four-start/cross-mesh comparisons incomplete. Ten retained expected negatives on both meshes verify callback/attempt/elapsed/Picard/numerical failure statuses and no eligibility; constant parity/final deterministic C checks pass. Fresh Debug/Release each pass 178 focused Python tests and 30 standalone checks (split CTest invocation avoids existing external-build Git-context test conflict). git diff --check passes. Initial environment and test-harness failures are retained in logs. The original unrun Picard negative manifest spec had invalid easy threshold=10 with max iterations=1; separate regression predeclares threshold=1, without mutating or resuming old study. Only AC1 and AC4 are checked; AC2/3 and overall completion remain blocked. No callback scientific defaults or training controls are adopted; task deliberately remains In Progress.

Generated study/log artifacts were force-added because /docs/task-[0-9]*/ is ignored, keeping the complete retained evidence available to version control. Source/document diff whitespace checks pass; raw compiler and initial pytest logs preserve their original trailing whitespace, which git diff --cached --check reports (no source-code whitespace defect). No commit was made.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-14 21:00
---
Review needed: extra-tight N64 laminar start fails before any accepted step (13 rejected attempts/1301 calls; last residual 1.98579e-9 versus 1e-11 at dt .0048828125). May expose transient finite-precision residual limits, but retained last-failure evidence does not prove that cause. Authorize a new bounded diagnostic plan before any further qualification runs; do not recover by raising budgets or loosening tolerances.
---
<!-- COMMENTS:END -->
