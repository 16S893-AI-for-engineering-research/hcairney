---
id: TASK-18
title: Qualify production steady convergence and Release safety
status: Done
assignee:
  - '@codex'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 04:37'
labels: []
milestone: m-2
dependencies:
  - TASK-17
references:
  - implementation_guide.md
ordinal: 18000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 4.3–4.4; 7 Phase 5, narrowed by user scope review.

Objective: qualify reliable sustained steady convergence with a stable final velocity profile while minimizing measured wall-clock time. Repeat TASK-16 physical cases with the implicit solver and compare against saved explicit steady profiles on matching meshes and coefficient fields.

Main progressive settings study: van Driest, Re_tau=180, N=64, tanh a=2, using the TASK-16 physical parameters. A separate large, constant-C test on the same Re180/N64/tanh mesh probes robustness; constant C is not the main sweep case.

Every solve starts independently from zero velocity in every cell, including comparison runs, pilots, settings sweeps, timing repeats and stress tests. Coefficient fields are fixed throughout each solve. No warm starts or reuse of a previous converged state. Recommendations are qualified for zero-start solves only.

The user authorizes progressive, evidence-guided selection and refinement of numerical sweep ranges. Try bounded pilot settings, inspect accuracy/convergence/cost, and use recorded results to choose subsequent trials. This exploration must be auditable and reproducible, not an undocumented manual search.

Implement scripts that write explicit configurations and invoke the standalone run_solver executable. Use a separate offline analysis script, following the nonlinear verification example; analysis must not launch solves. Save all attempts, including failures, with commands, configurations, executable/build identity, timings and solver outputs. Record why each successive batch changes settings and which earlier results informed it.

Scope: steady-only, case-limited qualification. Transient accuracy/refinement, warm-start performance and other-initial-condition studies are excluded. Retain Debug/Release safety, bounded honest failures and protection against false steady convergence. No hidden tolerance loosening or changes to solver acceptance contracts.

Remaining numerical choices: declare the large-C value, profile comparison allowances and finite budgets. Sweep ranges may be selected from collected evidence without repeated user selection. Establish the accuracy requirement before ranking settings; do not weaken it to favour a faster run. D13 numerical uncertainty will be related to physical uncertainty/action sensitivity in later tasks. Passing tests is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Implicit repeats of TASK-16 physical cases demonstrate steady-profile agreement with saved explicit results on matching meshes and coefficient fields, with independent zero-velocity initialization, documented velocity comparison allowances and residual/stress diagnostics. Transient refinement is explicitly out of scope.
- [x] #2 A progressive van Driest Re_tau=180, N=64, tanh a=2 settings study and a separate declared large constant-C stress test measure profile sensitivity, convergence/failure behaviour and cost. Every attempt starts from zero velocity with fixed coefficients; case-limited recommendations minimize measured wall-clock cost subject to reliable sustained steady convergence and the declared profile-agreement requirement.
- [x] #3 Study scripts invoke run_solver through explicit saved configurations and commands; a separate offline script regenerates comparison tables and cost/convergence summaries without executing solves. Tests cover study orchestration and analysis, including rejection of incomplete/non-steady evidence.
- [x] #4 Each progressive batch records trial settings, finite budgets, the prior evidence and rationale for choosing/refining ranges, and unique attempt identifiers. Preserve exact commands/configurations, executable hash/build provenance, stdout/stderr, wall time, statuses, solver outputs, accepted/rejected steps and nonlinear iterations. Failed/interrupted attempts remain visible; retries never overwrite earlier attempts. Saved manifests/configurations allow replay of the actual study independently of the exploratory decisions.
- [x] #5 Promising configurations receive repeated serial timing trials under consistent build/environment and output settings; report timing variability alongside accuracy and failures. Do not rank premature or inaccurate results as improvements, or claim explicit/implicit speedup from incomparable timings.
- [x] #6 Tightening nonlinear/steady tolerances stabilizes profiles; tiny steps cannot pass falsely and retry exhaustion is observable. Failures and incomplete runs are excluded from successful steady evidence. Profile allowances and finite budgets are explicit, and are not silently relaxed to obtain favourable results.
- [x] #7 Integrated Debug and Release tests reject nonfinite states/actions/residuals and inspect actual compile flags.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Identify and document a reasonable set of production settings for reliable zero-start steady solves within the declared case range, supported by final-profile agreement, sustained convergence, measured wall-clock cost and finite work/retry budgets. Explain why these settings offer a practical accuracy/reliability/cost trade-off; no claim of a globally optimal setting is required.
- [x] #2 Publish an auditable experiment history covering the progressive numerical-setting trials: exact configurations and commands, build/executable identity, outcomes and failures, timing/work measurements, and the evidence and rationale behind each change of ranges and the final settings selection. Preserve all attempts and provide replay instructions plus separate offline analysis instructions.
- [x] #3 Document checks of the recommended settings against TASK-16 steady profiles and the separate large constant-C stress case, including repeated timing results, known failure limits and any case-specific overrides. State the supported zero-start case range and exclusions; unsupported cases must not inherit an unqualified production recommendation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Implement a transparent run_solver study driver and a separate offline analysis script, with focused tests and immutable per-attempt records. Declare initial bounded pilot configurations, comparison policy and study budgets before running them.
2. Establish a tightly converged zero-start van Driest Re180/N64/tanh a=2 comparison profile; check against saved TASK-16 explicit evidence and further tolerance tightening.
3. Progressively explore timestep/relaxation settings, then iteration tolerance/limits, growth/retry controls and steady stopping settings. Begin with isolated changes and then promising combinations. Before each batch save its manifest, rationale and links to preceding evidence; after it save all outcomes and analysis. Select subsequent ranges from results rather than executing an unnecessarily large fixed Cartesian sweep.
4. Repeat promising configurations serially to assess wall-time variability and reliability at comparable final-profile accuracy. Preserve failures and quantify work as well as elapsed wall time.
5. Apply selected settings to the TASK-16 physical-case comparison matrix and a separately declared large constant-C stress test on Re180/N64/tanh a=2. All runs independently start from zero velocity; reference/control repeats do not automatically require duplicating the entire TASK-16 control matrix.
6. Verify honest tiny-step/retry/budget failures and nonfinite rejection in Debug and Release; inspect and archive actual compiler flags.
7. Publish replay commands/manifests and offline analysis instructions, measured comparisons, progressive-search history, case-limited zero-start recommendations, finite budgets and known limitations. No transient-accuracy or physical-model-validation claim.

Execution detail: predeclare maximum/RMS/bulk profile allowance 2e-6 U+ against matching TASK-16 steady artifacts, and 2e-7 U+ against a tightened implicit control (all three metrics). Constant stress case C=4 (10x TASK-16 constant). Per-attempt limits initially 500 simulated seconds, 20000 attempts, 100 Picard iterations, 12 retries, 30 wall seconds; at most 150 study attempts. Tight controls use residual/profile 1e-10 and Picard 1e-11, with a further tightening test; unattainable tolerances remain recorded failures. Serial repeated timing of finalists; no solver acceptance changes. Implement immutable manifest-driven orchestration and separate offline analysis with real-CLI tests; archive compile commands and full Debug/Release test logs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User scope review: remove transient-accuracy work; compare implicit steady repeats against TASK-16 and focus numerical-setting/cost exploration on Re180 N64 tanh with a large-C stress case. No sweep values, error thresholds or production defaults have yet been approved.

User refinement: main settings sweep is van Driest at Re_tau=180, N=64, tanh mesh; large-C stress testing is a separate constant-C case. The assistant may select and refine numerical sweep ranges from collected evidence. Objective: reliable sustained steady convergence with stable final profiles at minimum measured wall-clock cost, not minimum step count. Implement transparent study scripts that invoke the standalone run_solver executable with saved configurations/commands; use a separate offline post-processing script, following the nonlinear verification example. Exact large-C value, comparison allowances and finite study budgets remain to be declared; sweep-range discretion does not authorize weakening solver acceptance contracts.

User confirmed zero velocity in every cell for all independent runs, without warm starts. User explicitly requests progressive exploration of numerical settings in an auditable and reproducible way. Consolidated the agreed scope, evidence-guided exploration authority, script separation, audit trail, timing methodology and zero-start qualification into the description, acceptance criteria and implementation plan. This update does not start implementation or numerical runs.

Implemented manifest-driven serial study runner and separate offline analyser; predeclared policy in docs/task-18/policy.json. Batches b01–b07 preserve 91 attempts including precision, elapsed, tiny-step, retry and work-budget failures. Seven interleaved timing repeats each at dt=20/30/40/60 all qualified; dt40 had lowest observed median (6.234ms), with overlapping variability. Selected dt40/observation40, relaxation0.7, Picard1e-9, residual/profile1e-8, K3 and explicit 1000s/20000-attempt budgets. All 14 TASK-16 physical-profile repeats and three C=4 stress repeats passed unchanged comparison allowances. Tightening selected controls also passed. Adding integrated script, nonfinite and actual-flag checks before final documentation.

Final correction and verification: 92 attempts (not the preliminary count of 91): 84 complete sustained steady solves, eight bounded failures. 83 have passing comparison requirements; the remaining steady run is the independently tightened C4 reference with no prior comparison, deliberately unranked. Audited every saved initial cell as exactly zero and all runs against one study executable hash. All 14 TASK-16 repeats pass; maximum discrepancy 1.34802e-7 U+. Offline JSON/CSV regenerated with initial-state, finite-terminal-field and input-hash checks. Final Debug and Release each pass 26/26 CTests; git diff --check passes. Report, replay instructions, actual compile flags and recommended example are in docs/task-18-production-steady.md, docs/task-18/, and configs/production_steady_re180.json. No solver acceptance or numerical implementation changed; no transient, warm-start or physical-validation claim.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed case-limited zero-start steady qualification through 92 preserved attempts in seven evidence-guided batches. Added immutable manifest-driven runner, separate offline JSON/CSV analysis, orchestration/comparison/timing tests and Debug/Release nonfinite/actual-flag checks. All 14 matching TASK-16 profiles and repeated C=4 stress solves satisfy predeclared allowances; selected controls remain stable under tightening. Seven timing repeats per finalist support dt40/observation40, relaxation0.7, Picard1e-9, steady1e-8/K3 with explicit 1000s/20000-attempt/100-iteration/12-retry budgets. Median main-case time 6.234ms, overlapping dt60 variability; no universal-optimum or historical explicit-speedup claim. Both builds pass 26/26 tests. Full evidence, known failure limits, supported cases and replay instructions: docs/task-18-production-steady.md.
<!-- SECTION:FINAL_SUMMARY:END -->
