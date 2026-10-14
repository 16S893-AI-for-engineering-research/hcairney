---
id: TASK-45
title: Qualify feedback stability and initial-guess sensitivity
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-14 20:49'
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
- [ ] #1 A reproducibly frozen untrained state-only actor produces finite, bounded, measurably flow-changing C on the intended case; initial/candidate/final callback consistency is checked and constant-callback versus prescribed-field parity remains tested. No trained actor, coordinate labels or synthetic coefficient-recovery claim is required.
- [ ] #2 On unforced Re550 tanh a=2 N64 and N128, record controlled ordinary/tight and time-step variations using finite, explicit callback and solver budgets. Retain sustained momentum and interval profile checks, exact final deterministic C equality, numerical work/failure statuses, final velocity/C and per-run provenance. Compare width-weighted RMS, maximum and absolute bulk U+ ordinary-versus-tight differences with the existing provisional 2e-7 U+ working allowance; assess rather than assume its applicability to callbacks.
- [ ] #3 For each mesh, compare fresh solves from the matching saved unforced C=kappa, zero velocity, saved laminar and sampled van Driest velocity profiles. Diagnose differences in final velocity (RMS/max/bulk U+) and physical C relative to measured tighter-control variation, report cross-mesh changes without asserting mesh independence, and investigate any unresolved above-noise outcomes before claiming a unique equilibrium. Never substitute these diagnostic starts for the required training start.
- [ ] #4 Explicitly test callback/solver budget exhaustion and numerical nonconvergence: report and preserve attempts, pause qualification and block replay/selection/training promotion without automatic retry, budget increase, tolerance relaxation, noise redraw or partial acceptance. Approve only evidence-backed case-limited D13/D18 controls and finite budgets for TASK-46; if unresolved, keep the gate blocked for review.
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
1. Recheck TASK-44 callback, frozen state actor, existing fixed-field baseline/qualification data and test harness. Declare Re550 tanh a=2 N64/N128 cases, identify saved initial-profile artifacts and generate/qualify missing N128 laminar/van Driest/constant baselines independently; never silently resample N64 state.
2. Construct a reproducible untrained state-only actor with explicitly fixed weights and transforms. Before the study, verify on representative velocity inputs that the actor is deterministic, bounded in [0,1], and measurably nonconstant without relying on van Driest C or DNS labels; freeze and hash it. Recheck constant-callback parity.
3. Predeclare a manifest and comparison script/tests: ordinary TASK-22/23 controls as starting points, tenfold-tightened Picard and steady tolerances, at least one smaller maximum/initial time step than 40 s with the observation interval kept explicit, velocity relaxation variations where needed, finite Picard/retry/attempt/elapsed/callback budgets and an outer process guard. Define full-profile width-weighted RMS/max/absolute bulk U+ differences, physical-C differences, provisional 2e-7 U+ ordinary/tight screen and measured-noise-based initial-guess review; retain all settings and failed attempts. Review pilot-derived budgets before qualifying runs, not as automatic failure recovery.
4. Write focused checks and run fresh callback solves on N64 and N128 with matching saved C=kappa initialization, then separately from zero, laminar and van Driest velocity profiles. Repeat under tight controls and smaller steps; log callback calls (including rejected/final), nonlinear and steady diagnostics, final U/C and exact final re-evaluation. Report between-guess and cross-mesh differences without claiming mesh independence or multiple attractors from one comparison.
5. Exercise exhausted callback and solver budgets and numerical failure paths; confirm no accepted partial result is eligible for replay/selection, no recovery or redraw occurs, and qualification pauses for review. Investigate any above-noise difference with tighter/controlled repeats before interpreting it; preserve all outcomes.
6. Run targeted Python and standalone Debug/Release regressions; record per-run inputs, hashes, commands, results and caveats. Seek review of case-limited relaxation/tolerance/work settings and unresolved outcomes, then during implementation update D13/D18 and study/interface docs and hand off only approved settings to TASK-46. Do not add training TOML or change source/docs in this planning update.
<!-- SECTION:PLAN:END -->
