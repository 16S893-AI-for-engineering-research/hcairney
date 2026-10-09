---
id: TASK-12
title: Establish laminar and transient refinement evidence
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-09 15:18'
labels: []
milestone: m-1
dependencies:
  - TASK-11
references:
  - implementation_guide.md
  - docs/task-12-molecular-study.md
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.3; 4.3; 7 Phase 2.

## Agreed scope
Establish reproducible molecular steady/transient verification evidence, measured errors/orders, and provisional molecular controls for the declared cases. This is not qualification against an application-level accuracy target, production-mesh selection, nonlinear qualification, or physical-model validation. Preserve the current cell-average finite-volume operator, wall approximation, centreline condition, and forward-Euler contracts. Do not assume second-order spatial convergence or polynomial reproduction to roundoff.

A dedicated C++ verification executable uses the existing solver APIs and produces raw machine-readable evidence. A separate Python post-processing script consumes that saved evidence to compute study summaries, plots, and a review report without rerunning the solver. Do not add runner initialization modes, profile import, or a production artifact-schema extension solely for this study. Existing runner steady cases remain part of integration evidence.

## Agreed study protocol
- Canonical dimensional case: h=1 m, nu=1 m^2/s, G=1 m/s^2. Meshes: uniform and one-sided tanh with fixed a=2, each at N=64,128,256,512. Extend only if trends are inconclusive and after runtime review; conclusions apply only to the tested cases.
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
- [ ] #1 A dedicated C++ verification executable emits reproducible raw machine-readable evidence for the agreed uniform/tanh steady and paired transient cases, including geometry, numerical states, relevant operator/balance quantities, actual times/timestep information, resolved controls, statuses, budgets/costs, and build/source provenance sufficient for independent post-processing.
- [ ] #2 Steady refinement from zero compares independent analytic laminar cell averages and bulk velocity using the specified norms, and records steady face-stress, wall-flux, near-wall and centreline evidence. Tightening convergence controls demonstrates stopping-error contamination below the protocol allowance, with timestep/window sensitivity documented.
- [ ] #3 Transient refinement compares full analytic cell-average solutions at tau=0.1,0.2,0.4 and paired-run sine shape/amplitude decay against nu*(pi/(2*h))^2. Paired runs use identical timestep sequences and the declared projection/fitting interval; base adjustment is not mistaken for perturbation decay.
- [ ] #4 Fixed-mesh timestep-halving studies establish temporal convergence separately from spatial refinement. Spatial results satisfy the 5% temporal-contamination rule for principal profile/bulk errors; measured orders, uncertainty estimates, near-zero handling, and any unresolved trends are recorded without assuming a spatial order.
- [ ] #5 Raw evidence and post-processing distinguish semi-discrete roundoff balance defects, finite-step momentum/energy balances including the known Euler energy term, and continuum approximation errors. Coarse-grid conservation is not presented as continuum accuracy, and discrete energy is not mislabeled as continuum energy.
- [ ] #6 A separate Python script reads saved raw evidence without running the solver and generates summary CSVs, plots with underlying data, and a review report: steady profile/near-wall errors, mesh and timestep refinement, perturbation amplitude/decay-rate errors, and balance categories. Failed/incomplete cases are visibly identified and excluded from successful convergence claims.
- [ ] #7 The report establishes credible convergence for the declared cases and proposes separately justified provisional molecular controls and regression tolerances, with tightening evidence, solve costs, tested applicability, limitations, and no production or physical-accuracy claim.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Document exact generation and Python post-processing commands, raw-evidence schema/units/completion semantics, predeclared sweep settings, pilot-derived budgets, and the committed-summary versus regenerated-raw-artifact policy. Raw profiles/histories remain available for user review.
- [ ] #2 Focused C++ and Python tests cover reference cell averaging, metrics/error-order calculations, paired-run alignment, balance accounting, and invalid/incomplete evidence handling; relevant existing tests and the small regression subset pass in the applicable Debug/Release workflows. Keep the full sweep separately runnable.
- [ ] #3 Run the full declared study and retain reproducible summary CSVs and the review report with links to plots and raw evidence; investigate inconclusive trends and record any user-approved protocol changes.
- [ ] #4 Obtain and record explicit user review/approval of the evidence and proposed calibration before adopting regression tolerances, updating D4/D13 conclusions, or moving this task to Done.
- [ ] #5 After approval, document case-limited provisional D4/D13 findings, final molecular controls and evidence-derived regression allowances, remaining nonlinear/production work, and verification results; keep the implementation plan aligned with the delivered study.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect the current molecular solver, geometry, diagnostics, runner artifacts and test/build conventions. Preserve existing numerical contracts. Define a study-specific raw-evidence schema and stable case identifiers; ensure all Python-derived metrics and plots can be reconstructed from saved data without rerunning C++.
2. Add a dedicated C++ verification target using existing solver APIs. Implement independently checked analytic cell-average references and exact cell-average sine initialization, zero-start steady cases, paired transient cases with identical timestep sequences, and raw state/operator/balance/provenance output with explicit completion and failure status. Exercise existing runner steady output as integration evidence without expanding its schema.
3. Add focused tests for reference formulas, paired stepping, raw-output integrity and the distinct semi-discrete/finite-step identities. Run a small timing pilot; record finite budgets, exact timestep levels/caps, initial residual/profile tolerances, dense sampling schedule, and near-zero policy before the full sweep. Seek review before material protocol or scope changes.
4. Implement a separate Python post-processing script with validated input/completeness checks, analytic comparisons, normalized norms, paired sine projection/fitting, timestep-difference error estimates, measured orders and balance decomposition. Test calculations on independent fixtures, including incomplete runs and roundoff-dominated cases.
5. Execute fixed-mesh temporal refinement, then temporally resolved mesh refinement and tightened steady studies for both mesh families at N=64,128,256,512. Enforce the 5% contamination protocol; retain actual controls, failed cases and computational costs. Investigate unexpected trends and review runtime before extending refinement.
6. Generate review plots, summary CSVs and a report from raw evidence only. Show near-wall/profile errors, mesh/time trends, analytic exponential comparisons, decay-rate errors and all balance categories. Propose provisional controls and separate regression allowances with supporting tightening evidence, not application-level accuracy targets.
7. Pause for user review of the outputs and proposed conclusions. Do not adopt calibrated tolerances, update D4/D13 conclusions or close the task before explicit approval. Record requested investigations or approved protocol changes and regenerate evidence as needed.
8. After approval, establish the small routine regression subset, retain the full reproducible sweep separately, document generation/post-processing and artifact retention, update case-limited D4/D13 findings, run relevant Debug/Release and Python checks, and finalize against verified acceptance criteria and Definition of Done.

Runtime gate after step 3: retain pilot cost evidence and complete uniform-N64 regression subset; do not start the full expensive sweep until user reviews the pilot-derived aggregate budget. Full sweep and calibrated conclusions remain pending, not qualified by the subset.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented study-only verification executable and offline analysis under development. Release timing pilot (1000 steps per mesh, saved in runs/task-12/pilot) estimates tanh N512 cap=1.10238e-8 s, paired tau=.4 level-0 cost ~1.71 h and steady tau=15 upper-bound cost ~32.11 h. Full 56-case sweep is deferred for explicit runtime review; no mesh, operator, controls, or cases silently changed. Completing small regression subset and review report before requesting runtime/evidence review.

Runtime/evidence review checkpoint: dedicated verify_molecular C++ target, immutable raw-study JSON, pilot-derived dispatch budgets/source archives, offline NumPy/Matplotlib analysis and review CSVs/plots implemented. Current active-clock pilot supersedes the first overlapping-clock pilot: use runs/task-12/pilot-v2 only. Full 56-case estimate is 173.49 h; summed finite case wall budgets 694.42 h; default runtime gate refused launch before creating runs/task-12/full. Seven uniform-N64 subset cases succeeded; estimated principal transient temporal contamination below 0.93%, observed same-mesh order ~1.00004; steady tightening/window/timestep comparisons below 5%. Increasing continuum decay-rate error with halving was investigated as spatial/Euler bias cancellation, documented without threshold changes. These results do NOT qualify spatial refinement or tanh cases. Review docs/task-12-molecular-study.md and docs/task-12/{subset,pilot}/review.md; local raw states/histories and exact source/executable snapshots retained under ignored runs/task-12. Debug and Release CTest: 14/14 each; Python study tests 8/8; existing plotting tests 5/5; git diff --check clean. Full sweep, evidence-derived controls/regression proposals, D4/D13 adoption and completion remain pending explicit user runtime/evidence review; no acceptance criteria or DoD items checked.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @pi
created: 2026-10-09 15:18
---
Please review the pilot/subset evidence and approve the runtime budget or request investigation of scope-preserving cost reductions before the full sweep. Full evidence approval will still be requested before adopting calibration or marking Done.
---
<!-- COMMENTS:END -->
