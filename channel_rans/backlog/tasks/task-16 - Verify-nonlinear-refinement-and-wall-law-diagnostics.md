---
id: TASK-16
title: Verify nonlinear refinement and wall-law diagnostics
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 22:32'
labels: []
milestone: m-2
dependencies:
  - TASK-14
  - TASK-15
references:
  - implementation_guide.md
  - DECISIONS.md
  - docs/task-15-reference-qualification.md
  - docs/reference-schema-v1.md
  - docs/task-16-nonlinear-study.md
ordinal: 16000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.4, 5.3 and Phase 4; DECISIONS.md D2/D4/D13; TASK-15 reference handoff.

Agreed scope
- Quantitative nonlinear refinement at Re_tau=180; visual near-wall/logarithmic-law diagnostics at Re_tau=10000. Use h=1 m, G=1 m/s^2, nu=1/Re_tau m^2/s, and derive wall scales from those dimensional inputs.
- Re_tau=180: constant physical C=0.4 and van Driest (kappa=0.4, A_plus=26, outer_model=none), on uniform and fixed-stretching tanh meshes. Compare converged PDE cell averages with independent TASK-15 continuum references. No assumed universal convergence order.
- Re_tau=10000: van Driest only, beginning with tanh N=64, a=4. Inspect solver U_plus against the viscous-sublayer guide U_plus=y_plus, and logarithmic-region velocity/slope plots against slope 1/kappa. Candidate viewing regions are 0<y_plus<=1 and 100<=y_plus<=300; document coverage and observations rather than impose numerical wall-law pass/fail thresholds. No independent log intercept or whole-channel log-law target. Finer high-Re meshes depend on timing; a full high-Re continuum-error study is not required.
- All PDE cases are unforced, fixed-coefficient, zero-initial-velocity runs to sustained steady convergence with the existing explicit solver. Use run_solver with saved configurations, organised by a study script; use generate_reference independently. Generate wall-law diagnostic plots with a separate post-processing script that reads saved solver outputs and metadata. Keep plotting separate from run_solver, generate_reference and the study orchestration script; plots must be regenerable without rerunning solves. Do not add a verify_nonlinear executable or duplicate solver logic. A small documented export of existing face shear may be added if needed for slope plots.
- Keep continuum error distinct from same-path parity discrepancy. Repeat one built-in van Driest case with identical explicitly prescribed C_i samples. Report its error against the continuum reference as the sampled-oracle error, and separately report its discrepancy from the built-in run. Parity does not establish continuum accuracy or reward correctness.
- Quantitative metrics: volume-weighted RMS and maximum velocity error in wall units, bulk-velocity error, and maximum face total-stress error normalized by Gh (not by local stress, which vanishes at the centreline). Reference uncertainty must be below 1% of the smallest assessed velocity-error metric; timestep/stopping contamination must be below 5% of the corresponding nonzero RMS, maximum and bulk velocity continuum-error metrics, demonstrated by control tightening. Normalized total-stress error is reported as a steady-balance diagnostic without a separate relative-contamination condition or newly adopted absolute stress threshold. Sustained momentum-residual and velocity-change convergence remain required. Establish actual controls from evidence rather than inheriting molecular values. Explain roundoff-limited metrics instead of forming meaningless ratios.
- Run a bounded timing pilot before committing the full matrix and budgets. Preserve failed/incomplete attempts and never count them as steady solutions. If cost prevents the required evidence, seek review rather than silently weaken the study or introduce implicit solves.

Proposed solve matrix for plan review (not qualified settings)
- Re_tau=180: 2 coefficient cases x 2 mesh families (uniform; tanh a=2) x N=32,64,128 = 12 main solves.
- On the finest mesh of each case/family, repeat separately with tighter stopping tolerances and a smaller effective timestep = 8 initial control-check solves. Extend checks if error separation remains unclear.
- One additional prescribed-sample parity solve, compared with an existing built-in van Driest run.
- Re_tau=10000: tanh a=4, N=64 initially; optionally N=128 and N=256 after timing review = 1-3 completed solves.
- Total starting programme: 22-24 completed solves, excluding short timing attempts, further evidence-driven checks, and independent reference generation. Moderate-Re counts and additional high-Re meshes remain pilot-dependent.

Explicit exclusions
No new nonlinear routine regression suite or frozen numerical baselines; retain the existing laminar regression coverage and accept its limited protection of nonlinear behaviour. No repeat laminar qualification study, separate transient-accuracy study, implicit solver, DNS comparison, reward/learning work, physical-fit threshold, production-mesh adoption, or physical-model-validation claim.

Implementation and study completed; the user reviewed the velocity control-separation evidence and approved the revised velocity-only 5% contamination criteria and task closure. The original stress relative-contamination condition is superseded, not claimed to have passed. Existing saved evidence satisfies the revised criteria without solver reruns. TASK-14 and TASK-15 dependencies remain unchanged; no numerical wall-law threshold, production default or physical-validation claim is adopted.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 All study PDE solves use the existing run_solver explicit steady path with fixed coefficients, zero initial velocity, dimensional inputs and finite budgets recorded in independently rerunnable configurations; scripts organise runs and analysis without a separate nonlinear verification executable.
- [x] #2 A documented timing pilot determines feasible mesh levels and budgets, beginning the high-Re case at tanh N=64, a=4; the final matrix and any changes from the proposed 22-24-solve programme are recorded, and failed or incomplete attempts are not treated as converged evidence.
- [x] #3 At Re_tau=180, constant C=0.4 and van Driest cases on uniform and fixed-stretching tanh refinement sequences show credible convergence toward independent reference cell averages. Report volume-weighted RMS/max wall-unit velocity errors, bulk error, observed refinement trends and normalized total-stress error against G(h-y), without imposing an unverified universal order.
- [x] #4 TASK-15 references are regenerated and their uncertainty checked on the actual solver meshes. Reference uncertainty is below 1% of the assessed RMS, maximum and bulk velocity-error metrics; tighter stopping and smaller-effective-timestep repeats demonstrate less than 5% contamination of the corresponding nonzero velocity continuum-error metrics, with any roundoff limits or required extra checks explicitly documented. Normalized total-stress error remains a reported steady-balance diagnostic without a separate relative-contamination acceptance condition or newly adopted absolute stress threshold. Accepted PDE solves still meet sustained momentum-residual and velocity-change convergence requirements.
- [x] #5 One representative built-in van Driest solve agrees with an otherwise identical prescribed-sample solve to a justified numerical allowance. Its sampled-oracle continuum error and same-path parity discrepancy are separately labelled and reported; parity is not presented as zero continuum error or reward-system verification.
- [x] #6 At Re_tau=10000, a separate post-processing script reads saved solver outputs and metadata and generates reproducible solver-based plots, without rerunning solves or embedding plotting in run_solver, generate_reference or the study orchestration script. The plots show near-wall U_plus against y_plus and U_plus=y_plus, plus logarithmic-region velocity and y_plus*dU_plus/dy_plus against 1/kappa using solver face shear at stated locations. Visual inspection records coverage, selected viewing regions, agreement and limitations; no quantitative wall-law acceptance threshold or independently imposed log intercept is used.
- [x] #7 The study saves configurations, reference provenance/uncertainty, convergence statuses, timings, error tables, refinement plots and visual-inspection conclusions. Results are synthetic numerical evidence only; no new nonlinear routine regression suite or frozen baseline is introduced.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 The user-reviewed implementation plan, timing pilot, final solve matrix and explicit finite budgets are recorded; proposed settings are distinguished from evidence-qualified controls.
- [x] #2 A reproducible study report includes the quantitative Re_tau=180 findings, control/uncertainty checks, sampled-oracle/parity distinction, high-Re plots and recorded visual inspection, including limitations and failed attempts.
- [x] #3 Commands and saved configurations reproduce individual run_solver and generate_reference runs and regenerate analysis/plots; point-versus-cell-average conventions and any face-shear artifact change are documented.
- [x] #4 Relevant existing Debug/Release checks, including laminar regression coverage, pass after implementation; any newly changed script/output behaviour receives focused correctness checks, without adding nonlinear numerical-baseline regression tests. Record commands and results.
- [x] #5 During implementation, update DECISIONS.md and relevant study/runner documentation to reflect approved synthetic cases, evidence-qualified settings and visual-only wall-law assessment. Do not adopt physical-fit thresholds or production defaults.
- [x] #6 Present the completed study and remaining limitations for user review before closing TASK-16; do not declare numerical convergence, adequate resolution or physical validity solely from a successful process exit.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
User-approved implementation plan, executed and reviewed. Final acceptance revision applies the 5% control-contamination requirement to velocity errors only; stress remains a reported balance diagnostic.

1. Review the completed TASK-15 handoff, qualified reference controls and uncertainty allowances, existing run_solver configuration/artifact support, and current analysis utilities. Confirm the shared nonlinear solver path and identify whether a small face-shear export is necessary. Preserve independent reference construction and existing artifact compatibility.
2. Add a study orchestration script that writes explicit case configurations and runs run_solver/generate_reference as separate processes. Record build/configuration provenance, wall-clock timings, solver statuses and finite budgets; retain incomplete attempts. Do not implement a new solver executable. Add only the focused script/output correctness checks needed for new code, not a nonlinear baseline regression suite.
3. Run short bounded timing pilots for representative Re_tau=180 cases and the Re_tau=10000 tanh N=64, a=4 case. Review feasibility of the proposed moderate-Re N=32,64,128 sequences, optional high-Re N=128/256 and full-run budgets. Document adjustments and seek approval for material scope/sequencing changes; do not borrow molecular controls as qualified nonlinear defaults.
4. Generate independent constant-C and van Driest continuum references on every chosen Re_tau=180 solver mesh. Repeat integration tightening/subdivision checks as required by TASK-15, record uncertainty, and check the 1% budget against measured solver errors once available.
5. Execute the 12 proposed Re_tau=180 main solves (or reviewed pilot-adjusted matrix). Save volume-weighted RMS/max velocity, bulk and normalized stress errors and observed refinement trends. Repeat each finest case/family separately with tighter stopping and smaller effective timesteps (8 initial additional solves), confirming the timestep reduction actually changes accepted steps. Extend checks where needed to establish the 5% contamination budget for RMS/max/bulk velocity errors; qualify controls from evidence, not a presumed convergence order.
6. Repeat one representative van Driest case through explicit prescribed coefficient samples with otherwise identical inputs. Compare with the matching built-in run, report the same-path parity discrepancy separately from both runs' continuum errors, and document a justified parity allowance. Do not add reward machinery or permanent nonlinear regression baselines.
7. Complete the Re_tau=10000 tanh N=64, a=4 steady run and any pilot-approved finer runs. Use a separate post-processing script to read saved solver outputs and metadata and generate solver-based sublayer, semilog velocity and logarithmic-slope plots with stated cell/face sampling conventions. Keep plotting out of run_solver, generate_reference and the study orchestration script, and document a command that regenerates plots without rerunning solves. Inspect candidate regions and document resolution, observed behaviour and limitations; do not fit an independent intercept or introduce a numerical wall-law gate.
8. Assemble the reproducible report, configurations, tables, plots and commands. Update relevant documentation and DECISIONS.md during implementation, distinguishing proposals from measured settings and retaining explicit scope exclusions. Run relevant existing Debug/Release tests and focused checks for changed script/output behaviour. Present results for review before final acceptance or closure.

User approved implementation on 2026-10-09. Execute the recorded eight-step plan; first inspect existing artifacts and run bounded pilots. Face shear can be recovered directly from saved total flux divided by nu plus saved face eddy viscosity, avoiding an artifact schema change.

Final execution: retained the proposed 22 completed solves and all Re180 meshes. No optional high-Re refinements. Initial high-Re attempt exhausted 20 million steps; measured cost justified a separate zero-start retry with 40 million attempts/600 wall seconds, same 500 simulated-second limit and controls. One harness-interrupted control was preserved and separately retried. Existing v2 artifacts recover face shear via total_flux/(nu+eddy_viscosity), so no C++ or schema change was required. After reviewing the velocity checks and exact-zero ideal stress error, the user approved retaining stress as a reported balance diagnostic without a separate contamination gate and closing the task. No additional solver runs or absolute stress threshold were required.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TASK-15 handoff: docs/task-15-reference-qualification.md and docs/reference-schema-v1.md describe independent reference artifacts under docs/task-15/{laminar,constant,van_driest_re180,van_driest_re10000}/. Approved nonlinear cases derive Re_tau=180/10000 from h=1, G=1, nu=1/Re_tau, with kappa=0.4, A_plus=26, outer_model=none. Qualified reference controls for uniform/tanh a=2 N=1,8,64: absolute/relative 1e-12, two initial subdivisions, max evaluations 1000000 and visited intervals 100000; tightening and four-subdivision evidence saved in Debug/Release CSVs. Working U_plus uncertainty allowances: 1e-13 laminar, 3e-12 constant Re180, 4e-12 van Driest Re180, 1e-11 van Driest Re10000 (estimates, not rigorous bounds). Reproject and requalify on each solver mesh; require reference uncertainty below 1% of the smallest solver error assessed, tightening further if needed. Candidate high-Re overlap 100<=y_plus<=300 remains unaccepted; TASK-16 owns interval/threshold decisions and separate continuum vs sampled-oracle reporting. No production mesh/solver setting adopted and no TASK-16 implementation started.

Planning-only scope update following user discussion: quantitative refinement is limited to Re_tau=180; high-Re wall-law assessment is visual, with no numerical interval/slope acceptance threshold. This supersedes the earlier TASK-15 handoff statement that TASK-16 must select wall-law thresholds, while preserving its reference uncertainty requirements. Use existing run_solver plus orchestration/analysis scripts and independent generate_reference; no verify_nonlinear executable and no new nonlinear routine regression suite. The 22-24-solve matrix is a proposed starting programme, subject to timing and plan review. Source code and decision-register contents are unchanged by this task update. TASK-15 is now Done; leave TASK-16 To Do pending implementation-plan approval.

User clarification: wall-law diagnostic plots must be generated by a separate post-processing script from saved solver outputs and metadata, with a documented standalone command and no need to rerun solves. Plotting stays outside the solver, reference generator and study orchestration script. Description, plan step 7 and acceptance criterion 6 updated; task remains To Do and no implementation was started.

Timing pilot saved under docs/task-16/pilot: Re180 tanh a2 N128 constant advanced t=5 in 2.07s/153515 steps, van Driest in 2.52s/153380 steps; high Re10000 tanh a4 N64 used 200000 steps in 2.22s, reaching t=2.173. All statuses budget-exhausted, excluded from steady evidence. Proceed with proposed minimum 22 completed solves (12 main, 8 controls, 1 parity, 1 high); no optional high-Re refinements. Trial explicit controls safety=0.4, cap=1s, tolerances=1e-8, observations=1s and 3 consecutive intervals; controls separately tighten tolerances to 1e-10 or halve safety/cap. Finite full budgets t=500s, 20 million attempts, 300s wall per process. These remain trial controls pending measured evidence.

Implemented scripts/nonlinear_study.py, separate scripts/plot_nonlinear_study.py and six focused offline script checks (no nonlinear solver numerical-baseline regression). Completed 22 steady solves and 24 reference CLI runs on actual meshes; pilot/budget failures and interrupted output preserved under docs/task-16. All Re180 velocity errors decrease under refinement. Maximum reference uncertainty/error fraction 1.580e-9; stopping velocity contamination 0.002255%, timestep 0.000002568%, actual step ratios about 2. Prescribed parity is zero in saved values while sampled-oracle RMS continuum error is 0.003320358 U+. High Re64 retry converged at t=322/29,637,989 steps in 257s; separate saved-output plots show one sublayer cell and nine log-region cells/eight faces, slopes 2.493 to 2.454 versus guide 2.5. Report: docs/task-16-nonlinear-study.md; full CSV/JSON/PDF/PNG evidence under docs/task-16/study. Updated DECISIONS.md, runner artifact and script docs, and superseded TASK-15 threshold handoff. Debug and Release each passed 21/21 CTests, including unchanged laminar regression; six script tests also passed in plotting environment; git diff --check passed. Stress diagnostic changes 99% under tighter stopping and is not demonstrated roundoff-limited. Its exact ideal discrete-equilibrium continuum error is zero; literal 5% stress-contamination criterion is NOT met. Leave AC4 and task open for user review; no production defaults or physical-validity claims.

User reviewed the quadrature reference, cell-average velocity metrics and measured stopping/timestep discrepancies, then explicitly approved revised acceptance criteria and Done status. Apply the 5% contamination requirement to RMS/max/bulk velocity continuum errors only. Retain normalized total stress as a reported balance diagnostic; do not introduce a separate relative or absolute stress gate. Sustained residual and profile-change convergence remain mandatory. The former stress criterion was superseded, not passed or relabelled roundoff-limited. Existing 22 steady solves satisfy the revised criteria; no PDE or reference reruns needed. Report, DECISIONS.md, runner/script documentation and saved analysis now reflect approval.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-09 22:02
---
Ready for review of saved study. AC4 remains open: velocity/reference budgets pass, but stress is remaining steady imbalance with zero ideal discrete-equilibrium continuum error, so tighter stopping changes the nonzero diagnostic about 99%, not <5%. Should this stress diagnostic be assessed as an absolute steady-balance check rather than a relative nonzero continuum-error separation requirement? No criterion change, roundoff waiver or task closure has been made.
---

author: @pi
created: 2026-10-09 22:32
---
User approved the velocity-only control-separation requirement and task closure following review. Revised criteria are satisfied by the existing saved study; no separate absolute stress limit was adopted and no solver reruns were necessary.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed the user-reviewed 22-solve explicit nonlinear study with independent cell-average quadrature references, finite-budget timing/failure records, separate offline wall-law plots and documented visual limitations. All four Re180 velocity refinement sequences decrease toward the continuum reference. Maximum reference uncertainty/error fraction is 1.580e-9; velocity stopping/timestep contamination is at most 0.002255%/0.000002568%, below 5%. Prescribed parity is zero while continuum error remains nonzero. User approved revising AC4 to apply the 5% gate to RMS/max/bulk velocity errors only; total stress remains a reported balance diagnostic, with sustained residual/profile convergence still required and no new absolute stress threshold. Existing saved evidence satisfies the revised criteria without solver reruns. Debug and Release each passed 21/21 CTests after the acceptance update. Report: docs/task-16-nonlinear-study.md. No production defaults, nonlinear numerical baselines or physical-validation claims adopted.
<!-- SECTION:FINAL_SUMMARY:END -->
