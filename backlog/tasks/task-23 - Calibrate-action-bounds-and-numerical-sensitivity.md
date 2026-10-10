---
id: TASK-23
title: Calibrate action bounds and numerical sensitivity
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 20:29'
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
- [ ] #1 All 36 planned study entries are accounted for: baseline and eight regional +/-0.1 fields on Re550/tanh a=2 N64 and N128, each with standard and tighter controls. Compatible reused TASK-22 N64 baseline entries identify their artifacts and settings; all new attempts retain configurations, coefficient arrays, profiles and sustained convergence diagnostics.
- [ ] #2 The four approved bands and physical-coordinate cell-average perturbation rule are used on both meshes. Focused checks verify band boundaries, boundary-crossing fractions, field bounds and absence of mesh-dependent band reassignment.
- [ ] #3 Every perturbed run is independently initialized from the qualified saved unforced C=0.4 profile for its own mesh. N128 baseline standard/tight qualification and the saved profile identity are retained; no previous perturbed equilibrium is reused.
- [ ] #4 For all eight perturbations, saved evidence quantifies full-profile and bulk-velocity response relative to the same-mesh baseline, standard/tight stopping differences, and N64/N128 differences in profiles and responses using a documented common comparison representation. Weak responses are reported explicitly; two meshes do not establish mesh independence or an observed convergence order.
- [ ] #5 Comparison rules, sustained convergence controls and finite budgets are recorded before new runs. Evidence supports the final controls for the approved fixed coefficient fields and assesses response size against stopping and refinement differences. Failures or unresolved response/error separation trigger review and remain visible rather than silently relaxing requirements.
- [ ] #6 D9 handoff records provisional C_max=1, direct C=clip(C_raw,0,1), exact endpoints, ordinary zero gradients outside bounds, no hidden solver action modification, and later saturation monitoring/review. No bound sweep or physical representability guarantee is claimed; actor-map implementation remains TASK-27.
- [ ] #7 A reproducible evidence report separates solver error, two-mesh differences, unknown uncertainty in the physical mean target and model/bound limitations. D13 controls and limitations are handed off to TASK-24 without setting physical-fit success or coefficient-recovery thresholds.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Relevant automated tests pass with commands and outcomes recorded, including perturbation construction, cross-mesh comparison, artifact compatibility and independent fixed initialization.
- [ ] #2 Run manifest, resolved settings, field/profile identities, reused-artifact provenance, all successful artifacts and failed attempts are retained and linked from the evidence report; planned entries and actual new attempts are counted separately.
- [ ] #3 Reproduction commands, common-mesh comparison method, numerical comparison rules and finite budgets are documented; no silent tolerance or budget relaxation is used.
- [ ] #4 During later authorized implementation, update D9/D13 and relevant project documentation to reflect the chosen direct bound, measured sensitivity/refinement evidence, qualified controls and explicit limitations. No documentation edits are authorized by the current planning request.
- [ ] #5 Acceptance criteria are checked only against saved evidence; implementation notes and final handoff match the delivered study, distinguish provisional choices from measured findings, and identify TASK-27 mapping and TASK-24 fit-threshold responsibilities.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect completed TASK-22 artifacts, qualified controls, initialization package APIs, geometry and existing reporting tools. Check whether both N64 baseline control levels can be reused without configuration/profile incompatibility; preserve their original provenance.
2. Prepare the explicit 36-entry manifest for the approved nine fields, two meshes and two control levels. Record standard controls from TASK-22, tenfold tighter steady/profile/Picard tolerances, baseline-generation initialization, finite budgets and comparison rules before execution. Material changes to approved scope or requirements require review.
3. Add focused tests first for physical-coordinate band construction and cell-average fractions, field bounds, constant-baseline preservation, common-coordinate profile/response comparisons, compatible artifact reuse and fresh initialization ownership. Implement the minimum study support consistent with existing conventions.
4. Obtain standard/tight C=0.4 baselines on both meshes, reusing compatible TASK-22 N64 results. Generate and qualify the N128 baseline, then save its standard profile with identity and compatibility metadata for every N128 perturbation initialization. Do not launch perturbations from an unqualified baseline.
5. Execute the eight regional perturbations on each mesh under both control levels, each independently reset to its mesh-specific saved baseline profile. Retain every attempt, settings, convergence diagnostics and wall-time/work counts. Preserve failures and seek review rather than silently relaxing controls, changing amplitudes or adding studies.
6. Calculate Delta U relative to the corresponding same-mesh/same-control baseline and bulk response for every perturbation. Measure standard/tight profile and response differences. Conservatively compare cell averages on a documented common physical partition for N64/N128 profile and response differences; do not compare unequal cell-index arrays directly.
7. Assess response/error separation with the predeclared rules, retaining weak responses and unresolved cases honestly. Freeze controls and budgets only within the supported fixed-field scope; do not infer qualification for arbitrary learned or feedback-dependent fields.
8. Write the reproducible evidence report and D9/D13 handoff during authorized implementation, including direct clipping at C_max=1, later saturation review, two-mesh limitations, physical uncertainty and model limits. Hand off fit-threshold decisions to TASK-24 and actor-map implementation to TASK-27.
9. Run relevant automated checks, record outcomes and verify saved evidence against acceptance criteria and Definition of Done before finalization.

Planning only at present: do not edit source or project documentation or execute runs until separately authorized.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved C_max=1 with direct clipping, four regional +/-0.1 coefficient perturbations, N64/N128 comparisons for every case, and standard/tight repeats for all nine fields per mesh (36 planned entries; 34 new solves if compatible TASK-22 N64 baseline results are reused). Current authorization is task-only planning; status remains To Do and no implementation, source/documentation edits or runs are authorized.

User authorized implementation and study execution in this conversation: go ahead and complete backlog task 23. Earlier planning-only restriction is superseded; approved study scope remains unchanged.
<!-- SECTION:NOTES:END -->
