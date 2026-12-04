---
id: TASK-12
title: Establish laminar and transient refinement evidence
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 16:47'
labels: []
milestone: m-1
dependencies:
  - TASK-11
references:
  - implementation_guide.md
  - docs/task-12-molecular-study.md
  - DECISIONS.md
  - docs/task-12/molecular-regression-v1.csv
  - docs/task-12/molecular-regression-policy-v1.json
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.3; 4.3; 7 Phase 2.

## Agreed scope
Establish reproducible molecular steady/transient verification evidence, measured errors/orders, and provisional molecular controls for the declared cases. This is not qualification against an application-level accuracy target, production-mesh selection, nonlinear qualification, or physical-model validation. Preserve the current cell-average finite-volume operator, wall approximation, centreline condition, and forward-Euler contracts. Do not assume second-order spatial convergence or polynomial reproduction to roundoff.

A dedicated C++ verification executable uses the existing solver APIs and produces raw machine-readable evidence. A separate Python post-processing script consumes that saved evidence to compute study summaries, plots, and a review report without rerunning the solver. Do not add runner initialization modes, profile import, or a production artifact-schema extension solely for this study. Existing runner steady cases remain part of integration evidence.

## Agreed study protocol
- Canonical dimensional case: h=1 m, nu=1 m^2/s, G=1 m/s^2. Meshes: uniform and one-sided tanh with fixed a=2, each at N=8,16,32,64 (user-approved runtime revision; replaces N=64,128,256,512). Extend only if trends are inconclusive and after runtime review; conclusions apply only to the tested cases.
- Steady runs start from zero. Compare against independently evaluated analytic laminar cell averages and Ub=G*h^2/(3*nu).
- Transient initial condition: exact cell averages of U_lam(y)+A*sin(pi*y/(2*h)), with A=0.1*G*h^2/nu. Run an unperturbed analytic-laminar companion on the same mesh and identical timestep sequence. Compare full solutions with analytic cell averages; use the paired difference to remove numerical adjustment of the laminar base when measuring perturbation decay.
- Let tau=nu*t/h^2. Compare transient profiles at tau=0.1,0.2,0.4; save denser amplitude evidence through tau=0.4. Measure amplitude by volume-weighted projection of the paired difference onto the cell-average sine mode; fit decay on the fixed interval tau in [0.1,0.4], against lambda=nu*(pi/(2*h))^2. Retain shape errors as well as amplitude/rate errors.
- Report volume-weighted L2 and maximum profile errors normalized by G*h^2/nu; bulk error relative to analytic bulk velocity (the corresponding analytic transient bulk for full transient comparisons); steady face-stress maximum error normalized by G*h. Include wall-flux and near-wall cell-average errors and exact centreline zero flux. Never treat the first cell average as the wall velocity or the equilibrium stress reference as a transient target.
- Temporal study: fixed-mesh timestep halving with caps that actually control steps, at least three levels, and further halving as needed. Use same-mesh differences/refined references to estimate temporal error and order, not continuum-error ratios once spatial error dominates. Spatial study: on every mesh, demonstrate estimated temporal contamination below 5% of each principal profile/bulk error. For steady results apply the same 5% rule to changes under convergence-control tightening; check timestep and observation-window sensitivity. Predeclare scale-aware near-zero/roundoff handling and report unresolved orders rather than dividing by noise.
- Initial controls: safety factor 0.8, explicitly declared timestep caps, steady observation interval Delta_tau=0.1 and K=3. Starting residual/profile tolerances, denser sampling cadence, exact temporal levels, and near-zero handling must be documented before the full sweep; tighten controls using the agreed protocol. Final provisional settings and regression thresholds are evidence outputs, not presupposed acceptance values.
- Use a small timing pilot to declare finite step and wall-clock budgets before the full sweep. Failed, incomplete, or budget-exhausted cases remain visible and do not count as successful evidence. Do not silently drop expensive cases, relax controls, or change the protocol to obtain a passing result.

## Balance interpretation
1. Semi-discrete momentum/energy identity defects test conservative algebra and should be near scale-aware roundoff, even on coarse meshes; they do not establish continuum accuracy.
2. Finite-step balances test time integration. Forward-Euler momentum uses the old-state flux. Energy additionally contains +0.5*dt^2*sum_i(width_i*R_i^2); save the discrepancy before and after accounting for this known term. Do not fold this term into the existing semi-discrete energy-defect diagnostic.
3. Analytic continuum profile/bulk/stress/decay comparisons establish approximation accuracy under refinement. Discrete cell-average-state energy is not the exact continuum kinetic-energy integral. A separate continuum-energy/dissipation qualification is outside this task.

## Review and decision ownership
D4/D13 findings remain provisional and case-limited. Calibration means evidence-based selection of solver controls that do not obscure discretization error, and separately justified regression allowances; it is not physical-model fitting or proof of production adequacy. Credible convergence and error separation are required; merely recording arbitrary results is insufficient.

Present the evidence and proposed conclusions to the user before adopting calibrated tolerances, recording D4/D13 conclusions, or closing the task. Unexpected or inconclusive trends require investigation and explicit review, not silent threshold adjustment.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A dedicated C++ verification executable emits reproducible raw machine-readable evidence for the agreed uniform/tanh steady and paired transient cases, including geometry, numerical states, relevant operator/balance quantities, actual times/timestep information, resolved controls, statuses, budgets/costs, and build/source provenance sufficient for independent post-processing.
- [x] #2 Steady refinement from zero compares independent analytic laminar cell averages and bulk velocity using the specified norms, and records steady face-stress, wall-flux, near-wall and centreline evidence. Tightening convergence controls demonstrates stopping-error contamination below the protocol allowance, with timestep/window sensitivity documented.
- [x] #3 Transient refinement compares full analytic cell-average solutions at tau=0.1,0.2,0.4 and paired-run sine shape/amplitude decay against nu*(pi/(2*h))^2. Paired runs use identical timestep sequences and the declared projection/fitting interval; base adjustment is not mistaken for perturbation decay.
- [x] #4 Fixed-mesh timestep-halving studies establish temporal convergence separately from spatial refinement. Spatial results satisfy the 5% temporal-contamination rule for principal profile/bulk errors; measured orders, uncertainty estimates, near-zero handling, and any unresolved trends are recorded without assuming a spatial order.
- [x] #5 Raw evidence and post-processing distinguish semi-discrete roundoff balance defects, finite-step momentum/energy balances including the known Euler energy term, and continuum approximation errors. Coarse-grid conservation is not presented as continuum accuracy, and discrete energy is not mislabeled as continuum energy.
- [x] #6 A separate Python script reads saved raw evidence without running the solver and generates summary CSVs, plots with underlying data, and a review report: steady profile/near-wall errors, mesh and timestep refinement, perturbation amplitude/decay-rate errors, and balance categories. Failed/incomplete cases are visibly identified and excluded from successful convergence claims.
- [x] #7 The report establishes credible convergence for the declared cases and proposes separately justified provisional molecular controls and regression tolerances, with tightening evidence, solve costs, tested applicability, limitations, and no production or physical-accuracy claim.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Document exact generation and Python post-processing commands, raw-evidence schema/units/completion semantics, predeclared sweep settings, pilot-derived budgets, and the committed-summary versus regenerated-raw-artifact policy. Raw profiles/histories remain available for user review.
- [x] #2 Focused C++ and Python tests cover reference cell averaging, metrics/error-order calculations, paired-run alignment, balance accounting, and invalid/incomplete evidence handling; relevant existing tests and the small regression subset pass in the applicable Debug/Release workflows. Keep the full sweep separately runnable.
- [x] #3 Run the full declared study and retain reproducible summary CSVs and the review report with links to plots and raw evidence; investigate inconclusive trends and record any user-approved protocol changes.
- [x] #4 Obtain and record explicit user review/approval of the evidence and proposed calibration before adopting regression tolerances, updating D4/D13 conclusions, or moving this task to Done.
- [x] #5 After approval, document case-limited provisional D4/D13 findings, final molecular controls and evidence-derived regression allowances, remaining nonlinear/production work, and verification results; keep the implementation plan aligned with the delivered study.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Delivered the dedicated C++ verification executable, raw schema/provenance, paired transients, steady sensitivity variants and independent offline analysis while preserving the numerical contracts.
2. Recorded the user-approved mesh revision to uniform/tanh a=2 at N=8,16,32,64 and pilot-derived finite budgets; completed all 56 declared cases.
3. Verified temporal/stopping separation, measured spatial/decay orders, balance categories and accepted limitations; retained full raw evidence, reproducible CSVs and readable plots.
4. Obtained explicit user review: near-wall transient cancellation limitation accepted; molecular controls and exact case-specific allowances approved without production/physical-accuracy claims.
5. Froze all 96 exact adopted allowances and provenance/policy; implemented the cheap N8 two-family 14-case routine regression with 24 metrics, 18 temporal and 18 steady separation checks and invalid/missing/regressed-evidence rejection.
6. Updated D4/D13, relevant guide/README/script documentation and the study approval record; left nonlinear, production, target-uncertainty and physical-fit thresholds open.
7. Completed final Debug/Release, focused Python, plotting and raw/source/baseline integrity verification; all acceptance criteria and Definition of Done verified, then closed task 12 after approval.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented study-only verification executable and offline analysis under development. Release timing pilot (1000 steps per mesh, saved in runs/task-12/pilot) estimates tanh N512 cap=1.10238e-8 s, paired tau=.4 level-0 cost ~1.71 h and steady tau=15 upper-bound cost ~32.11 h. Full 56-case sweep is deferred for explicit runtime review; no mesh, operator, controls, or cases silently changed. Completing small regression subset and review report before requesting runtime/evidence review.

Runtime/evidence review checkpoint: dedicated verify_molecular C++ target, immutable raw-study JSON, pilot-derived dispatch budgets/source archives, offline NumPy/Matplotlib analysis and review CSVs/plots implemented. Current active-clock pilot supersedes the first overlapping-clock pilot: use runs/task-12/pilot-v2 only. Full 56-case estimate is 173.49 h; summed finite case wall budgets 694.42 h; default runtime gate refused launch before creating runs/task-12/full. Seven uniform-N64 subset cases succeeded; estimated principal transient temporal contamination below 0.93%, observed same-mesh order ~1.00004; steady tightening/window/timestep comparisons below 5%. Increasing continuum decay-rate error with halving was investigated as spatial/Euler bias cancellation, documented without threshold changes. These results do NOT qualify spatial refinement or tanh cases. Review docs/task-12-molecular-study.md and docs/task-12/{subset,pilot}/review.md; local raw states/histories and exact source/executable snapshots retained under ignored runs/task-12. Debug and Release CTest: 14/14 each; Python study tests 8/8; existing plotting tests 5/5; git diff --check clean. Full sweep, evidence-derived controls/regression proposals, D4/D13 adoption and completion remain pending explicit user runtime/evidence review; no acceptance criteria or DoD items checked.

User explicitly approved replacing N=64,128,256,512 with N=8,16,32,64 and performing the revised sweep. Both mesh families, tanh a=2, physics, paired runs, time-halving/tightening studies and 5% separation requirement are unchanged. Approval is for protocol/runtime revision, not approval of evidence or calibration.

Fresh revised eight-mesh Release pilot retained at runs/task-12/revised-pilot: projected full-sweep solve/audit cost 0.36 h (~22 min), summed finite wall budgets 1.93 h. Declared aggregate gate=2 h before launch. Per-case attempt/wall formulas and all controls unchanged; 56 cases at N8/16/32/64. These budgets and commands are documented in docs/task-12-molecular-study.md; revised-full manifest is persisted before dispatch.

Revised full sweep completed: 56/56 successful study cases at uniform/tanh a=2 N8/16/32/64, no invalid/incomplete/budget-exhausted cases. Full manifest dispatch_complete; saved source archives, executable copies and raw SHA256 records verified for full/pilot/Debug subset. Actual active solve/audit work including both companions=572.25 s (9.54 min). Temporal separation 72/72 pass, maximum contamination .9202%; steady tightening/window/timestep separation 72/72 pass, maximum .004303%; spatial principal gates 96/96 pass. Temporal orders .996639–1.004693; finest principal spatial orders ~1.98–2.00; N64 decay relative errors 4.01607e-5 uniform and 2.74356e-4 tanh. Semi-discrete balance defects below 9.2e-17 and corrected Euler energy defect below 2.9e-17 versus uncorrected 2.17e-6. Investigated coarse tanh tau=.1 first-cell nonmonotonicity: signed base/paired cancellation at N16 explains smaller full error than N32; near_wall_decomposition.csv preserves all components. No first-cell asymptotic-order claim or automatic mesh extension. Uniform shape orders remain roundoff-limited and unresolved; continuum rate time-refinement cancellation documented. Candidate controls/96 case-specific regression allowances are proposed only in proposals.csv, not adopted. Cheap N8 two-family Debug regression (14 cases) succeeded; all 24 compared principal metrics lie within candidate sensitivity allowances, remaining 72 metrics explicitly not_run in cross_build.csv. Offline full-report regeneration byte-identical; Debug/Release CTest 14/14 each; focused Python study tests 12/12; plotting tests 5/5; git diff --check clean. Evidence docs/task-12/revised-full/review.md; commands/schema/limits docs/task-12-molecular-study.md; raw data runs/task-12/revised-{full,pilot,debug-regression}. Technical AC and DoD evidence recorded; DoD4/5 and task completion remain pending explicit user evidence/calibration approval. D4/D13 unchanged.

Explicit user evidence/calibration approval received: user accepted the near-wall transient limitation given the emphasis on converged profiles, approved the proposed molecular controls, exact case-specific regression allowances and molecular-only D4/D13 conclusions, and instructed documentation update and task completion. No production mesh, physical target threshold, nonlinear qualification or universal default was approved.

Post-approval adoption and finalization: updated DECISIONS.md D4/D13 with case-limited molecular findings/controls and retained open nonlinear/production/target/action-sensitivity work; documented user acceptance of the transient first-cell cancellation limitation. Frozen molecular-regression-v1.csv contains all 96 exact reviewed numerical baselines/uncertainties/allowances unchanged; policy JSON pins its hash, original evidence/build provenance and 14 routine case controls/finite budgets. No universal/core defaults or example configurations changed. Added standard-library-only check_molecular_regression.py and CTest fresh N8 two-family regression: 14 cases, 24 adopted metric checks, 18 temporal and 18 steady separation checks plus completion/control/geometry/pairing/balance checks. Missing/incomplete/nonfinite/wrong-control/pilot/regressed-profile evidence and edited-baseline recalibration are rejected; temporary failures retained. Final tests: Debug CTest 16/16, Release CTest 16/16, Python analysis 12/12, checker contract 4/4, existing plotting 5/5; offline checks pass on saved full/Debug evidence; git diff --check clean. Full raw/source/executable hashes remain intact and all 96 adopted values match original reviewed proposals exactly. Approved full study remains 56/56 successes, maximum temporal/stopping contamination .9202%/.004303%, measured principal finest orders ~1.98–2.00, active solve/audit cost 572.25 s. Documentation and regenerated reports distinguish computational proposals from authoritative frozen calibration. No additional mesh extension, physical-model validation, production-mesh claim or downstream task implementation.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-09 15:18
---
Please review the pilot/subset evidence and approve the runtime budget or request investigation of scope-preserving cost reductions before the full sweep. Full evidence approval will still be requested before adopting calibration or marking Done.
---

author: @pi
created: 2026-10-09 15:47
---
Revised evidence is ready for your review: docs/task-12/revised-full/review.md and proposals.csv. Please assess proposed case-limited controls/allowances and the coarse tanh first-cell cancellation limitation (near_wall_decomposition.csv). No calibration or D4/D13 adoption, further mesh extension, or task closure will occur without explicit approval.
---

author: @pi
created: 2026-10-09 16:31
---
User approval: "yes that sounds good, go ahead and update the relevant documentation and complete the task" approves the preceding proposed molecular controls and exact case-specific allowances, with the accepted transient near-wall limitation. Proceeding with adoption and final verification; no production/physical adequacy claim.
---

author: @pi
created: 2026-10-09 16:47
---
Finalized after explicit user approval. Exact adopted allowances are frozen; D4/D13 resolve only the declared molecular case. Final tests and provenance checks passed. TASK-12 is Done; no production/physical-accuracy qualification or downstream work was implied.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed user-reviewed molecular refinement/calibration for uniform and tanh a=2 meshes at N=8,16,32,64: 56/56 successful steady/paired-transient cases, with temporal/stopping error separated below 5%, measured orders, decay/shape evidence and distinct balance categories. Evidence/report: docs/task-12/revised-full/review.md; commands/schema/approval/limits: docs/task-12-molecular-study.md; local raw/provenance: runs/task-12/revised-{full,pilot,debug-regression}.

Recorded explicit user evidence/calibration approval and acceptance of coarse transient near-wall cancellation. Adopted molecular-only D4/D13 controls and froze the exact 96 case-specific allowances; production/nonlinear/physical-target choices remain unresolved. Added standalone-library-compatible routine N8 regression against frozen approved baselines, with failure/completeness and no-recalibration checks.

Final verification: Debug and Release CTest 16/16 each; focused Python analysis/checker tests 12/12 and 4/4; plotting 5/5; saved regression checks and source/executable/raw/baseline integrity passed; git diff --check clean. All AC and DoD verified; task closed only after user approval.
<!-- SECTION:FINAL_SUMMARY:END -->
