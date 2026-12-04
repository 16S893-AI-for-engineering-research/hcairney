---
id: TASK-23
title: Calibrate action bounds and numerical sensitivity
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 20:40'
labels: []
milestone: m-3
dependencies:
  - TASK-22
references:
  - implementation_guide.md
ordinal: 23000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.4; 6.1; 7 Phase 6. Governing decisions: D9 and D13.

User-approved scope:
- Fix the provisional physical bound at C_max=1, with direct physical coefficient output C=clip(C_raw,0,1), including exact zero. No scaled or smooth map, bound-selection sweep, hidden solver clipping, or special gradient workaround. Later RL work monitors saturation and can revisit the bound; 1 is a chosen bound, not an evidence-established guarantee of physical representability. TASK-27 implements the actor map and baseline-head initialization.
- Study the unforced NASA TMR Re550 case, authoritative Re_tau=546.73907, h=1 m, G=1 m/s^2, nu=1/546.73907 m^2/s, on one-sided tanh a=2 meshes with N=64 and N=128.
- Nine coefficient fields per mesh: constant C=0.4 baseline plus separate Delta C=-0.1 and +0.1 perturbations in each of four bands. Bands are wall 0<=y_plus<5; buffer 5<=y_plus<30; intermediate (overlap-labelled test band) 30<=y_plus<0.3*Re_tau; outer/centreline 0.3*Re_tau<=y_plus<=Re_tau. The outer boundary is y/h=0.3, y_plus=164.021721. These are practical test bands, not a demonstrated logarithmic overlap or physical coefficient labels.
- Define identical piecewise-constant coefficient profiles in physical coordinates on both meshes. A boundary-crossing cell gets C_i=0.4+Delta C*(cell width inside the perturbed band)/(cell width); do not assign bands solely by cell centre.
- Repeat every field with standard and tighter solver controls: 9 fields x 2 meshes x 2 control levels = 36 planned run entries. Reuse TASK-22 standard/tight N64 baseline artifacts only when compatible, with explicit provenance; this reduces new solves to 34. Failed attempts and any reviewed additional investigations are counted separately and retained.
- Every perturbed solve starts from the same qualified saved unforced C=0.4 velocity profile for its mesh, never from a preceding perturbation. The N128 standard baseline can supply its initialization profile after its tight comparison passes; no separate initialization solve is required. Record how the baseline-generating runs themselves are initialized.
- Measure full velocity-profile and bulk-velocity responses, standard/tight differences, and N64/N128 differences in both profiles and responses Delta U_N=U_perturbed,N-U_baseline,N. Weak near-wall or centreline sensitivity is a result, not a reason to silently enlarge perturbations or weaken numerical requirements.

Remaining implementation work: predeclare comparison rules and finite budgets using TASK-22 qualified controls as the starting point, then qualify the perturbation cases. Use tenfold tighter steady/profile-change/Picard tolerances for tight repeats. Record failures and seek review rather than silently changing the approved study or acceptance rules.

Out of scope: RL runs or settings, bound optimization, coefficient-recovery targets, additional Reynolds cases, a mesh-independence/convergence-order claim from two meshes, and physical-fit success thresholds (TASK-24). Target uncertainty, discretization error, stopping error and model limitations remain distinct. Passing tests or converged profiles are not physical-model validation.

This request authorizes Backlog planning updates only: no source or project-documentation edits and no study execution yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 All 36 planned study entries are accounted for: baseline and eight regional +/-0.1 fields on Re550/tanh a=2 N64 and N128, each with standard and tighter controls. Compatible reused TASK-22 N64 baseline entries identify their artifacts and settings; all new attempts retain configurations, coefficient arrays, profiles and sustained convergence diagnostics.
- [x] #2 The four approved bands and physical-coordinate cell-average perturbation rule are used on both meshes. Focused checks verify band boundaries, boundary-crossing fractions, field bounds and absence of mesh-dependent band reassignment.
- [x] #3 Every perturbed run is independently initialized from the qualified saved unforced C=0.4 profile for its own mesh. N128 baseline standard/tight qualification and the saved profile identity are retained; no previous perturbed equilibrium is reused.
- [x] #4 For all eight perturbations, saved evidence quantifies full-profile and bulk-velocity response relative to the same-mesh baseline, standard/tight stopping differences, and N64/N128 differences in profiles and responses using a documented common comparison representation. Weak responses are reported explicitly; two meshes do not establish mesh independence or an observed convergence order.
- [x] #5 Comparison rules, sustained convergence controls and finite budgets are recorded before new runs. Evidence supports the final controls for the approved fixed coefficient fields and assesses response size against stopping and refinement differences. Failures or unresolved response/error separation trigger review and remain visible rather than silently relaxing requirements.
- [x] #6 D9 handoff records provisional C_max=1, direct C=clip(C_raw,0,1), exact endpoints, ordinary zero gradients outside bounds, no hidden solver action modification, and later saturation monitoring/review. No bound sweep or physical representability guarantee is claimed; actor-map implementation remains TASK-27.
- [x] #7 A reproducible evidence report separates solver error, two-mesh differences, unknown uncertainty in the physical mean target and model/bound limitations. D13 controls and limitations are handed off to TASK-24 without setting physical-fit success or coefficient-recovery thresholds.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Relevant automated tests pass with commands and outcomes recorded, including perturbation construction, cross-mesh comparison, artifact compatibility and independent fixed initialization.
- [x] #2 Run manifest, resolved settings, field/profile identities, reused-artifact provenance, all successful artifacts and failed attempts are retained and linked from the evidence report; planned entries and actual new attempts are counted separately.
- [x] #3 Reproduction commands, common-mesh comparison method, numerical comparison rules and finite budgets are documented; no silent tolerance or budget relaxation is used.
- [x] #4 During later authorized implementation, update D9/D13 and relevant project documentation to reflect the chosen direct bound, measured sensitivity/refinement evidence, qualified controls and explicit limitations. No documentation edits are authorized by the current planning request.
- [x] #5 Acceptance criteria are checked only against saved evidence; implementation notes and final handoff match the delivered study, distinguish provisional choices from measured findings, and identify TASK-27 mapping and TASK-24 fit-threshold responsibilities.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Reuse verified TASK-22 N64 standard/tight baselines and controls; implement strict supplied-cell-average runner initialization to consume fresh saved profiles (no lifecycle or actor mapping).
2. Test physical band fractions, conservative union-partition comparison, artifact compatibility, initial state persistence and independent ownership before implementation.
3. Save 36-entry manifest before any new solve: same TASK-22 finite budgets; tenfold tighter tolerances; stopping differences <=2e-7 U+ and <=5% of response RMS and absolute bulk; report all refinement differences, seek review when RMS or bulk response is no larger than its cross-mesh response difference. These are numerical separation rules, not physical-fit gates.
4. Generate zero-start N128 standard/tight baselines and qualify before publishing standard initialization; independently run 32 perturbations from saved mesh-specific baselines, stop on failure, retain all artifacts and attempts.
5. Save full profile/response comparisons on union of actual physical cell faces using piecewise-constant conservative reconstruction; hash evidence and verify all entries and initialization provenance.
6. Update D9/D13, evidence report and reproduction documentation. Run focused Python tests and Debug/Release CTests; finalize only criteria supported by evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved C_max=1 with direct clipping, four regional +/-0.1 coefficient perturbations, N64/N128 comparisons for every case, and standard/tight repeats for all nine fields per mesh (36 planned entries; 34 new solves if compatible TASK-22 N64 baseline results are reused). Current authorization is task-only planning; status remains To Do and no implementation, source/documentation edits or runs are authorized.

User authorized implementation and study execution in this conversation: go ahead and complete backlog task 23. Earlier planning-only restriction is superseded; approved study scope remains unchanged.

Executed the predeclared study without changes: 36 entries accounted for, 2 compatible TASK-22 N64 baseline entries reused, 34 new solves (2 zero-start N128 baselines plus 32 independently initialized perturbations), no failures or added investigations. N128 tight comparison passed before baseline publication. All stopping and response/refinement separation rules pass. Driver snapshot and complete attempt artifacts are retained. Focused suite currently passes 5 tests; evidence report retains full union-partition arrays, signed bulk responses, controls and identities.

Final verification: 36/36 entries, 2 reused TASK-22 N64 baselines and exactly 34 new study attempts; 32 perturbations independently initialized from mesh-specific saved ordinary C=0.4 profiles. No failed study attempts or unresolved comparison flags. Largest full-profile ordinary/tight difference 4.9557e-11 U+; maximum stopping/response fraction 3.124e-10; maximum RMS/bulk N64/N128 response-difference fraction 1.8853%. Fixed provisional C_max=1/direct clipping is recorded in D9; measured controls and limits in D13. TASK-27 retains map implementation and TASK-24 retains physical-fit gates.
Validation commands: ctest --test-dir build/task23-debug --output-on-failure -j4 and Release equivalent: 29/29 each. Five focused tests are registered in CTest and use the actual build runner. SENSITIVITY_SOLVER=build/task23-release/run_solver build/task-4-dev-venv/bin/python -m unittest discover -s tests -p test_*.py: 53/53. Bare python3 discovery initially lacked NumPy for two unrelated suites; output retained, existing dependency-complete environment passed. Both TASK-23 and TASK-22 read-only evidence hash verification pass; git diff --check passes.
Evidence: docs/task-23-action-sensitivity.md, docs/task-23/evidence.json, predeclared manifest, study provenance/compile settings, original executed driver snapshot, first-analysis report and all 34 attempt folders. The original executable hash is recorded but binary bytes are not bundled; later rebuilt provenance differs, and bitwise binary reproducibility is not claimed. No physical-model validation, mesh-independence/order claim, target-uncertainty estimate or physical representability guarantee is made. The user authorization at the start of this conversation superseded the earlier task-only planning restriction.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed approved 36-entry Re550 regional sensitivity study: 2 compatible N64 baseline entries reused, 34 new solves, no failures or tolerance/budget relaxation. Added strict supplied-cell-average runner initialization, qualified/published N128 baseline, and retained independently initialized perturbations plus conservative full-profile/response comparisons. Saved evidence passes stopping/refinement separation rules. D9/D13 and reproduction documentation updated; provisional direct clipping at C_max=1 is not a representability guarantee. Verified 29/29 Debug and Release CTests, 53/53 Python checks, evidence hashes and clean diff formatting. TASK-24 owns fit thresholds; TASK-27 owns actor-map implementation.
<!-- SECTION:FINAL_SUMMARY:END -->
