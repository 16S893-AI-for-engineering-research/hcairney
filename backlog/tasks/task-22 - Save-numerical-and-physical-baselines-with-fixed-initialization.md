---
id: TASK-22
title: Save numerical and physical baselines with fixed initialization
status: Done
assignee:
  - '@pi'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-10 20:06'
labels: []
milestone: m-3
dependencies:
  - TASK-18
  - TASK-21
references:
  - implementation_guide.md
ordinal: 22000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 5.3; 6.8; 7 Phase 6. Governing decisions: D13 and D14.

End product: a checked, versioned baseline package with saved profiles, configurations, convergence diagnostics, hashes, separately labelled synthetic/physical errors, and a short evidence report. Every later policy, selection and future forcing-realization solve must begin from the saved unforced C=kappa profile for its physical case/mesh, never from a previous policy or forcing-matched equilibrium. Later tasks wire this package into the full evaluation lifecycle.

User-approved scope:
- Physical runs: NASA TMR Re550, authoritative Re_tau=546.73907; h=1 m, G=1 m/s^2, nu=1/546.73907 m^2/s; N=64, one-sided tanh a=2. Run laminar C=0, undamped constant C=kappa=0.4, and the sampled synthetic van Driest oracle with kappa=0.4, A_plus=26, outer_model=none. Report all three against the projected DNS target without treating the oracle as physical truth.
- Synthetic checks: reuse the established Re180 reference cases and meshes to demonstrate the undamped-versus-oracle gap and compare the sampled oracle with the independent continuous reference. The van_driest mode samples C at cell centres; prescribed identical samples must use the same numerical path. Keep continuum-reference comparisons distinct from same-path sampled-oracle checks.
- Numerical controls: use TASK-18 settings only as a starting point; qualify convergence and repeat with tighter controls for the new physical baseline runs. Re550 and its laminar run are not covered by TASK-18 qualification. Record explicit settings, finite budgets and comparison requirements before running; preserve failures and seek review rather than silently relaxing requirements.
- Artifact layout and versioned format may be chosen to fit existing project conventions. Include focused integrity, compatibility and fixed-initialization tests.

Out of scope: source changes during this planning update; a new high-Re study; a physical mesh-refinement study or mesh-independence claim; action-bound selection; learning settings; trained policies; physical-fit success thresholds (TASK-24); full later evaluation lifecycle integration. Synthetic coefficients are not physical labels and the synthetic oracle does not establish attainable DNS error. Passing tests and converged profiles are not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 All three unforced Re550/N64/tanh a=2 baseline runs (C=0, constant C=0.4, sampled van Driest kappa=0.4/A_plus=26/outer_model=none) retain profiles, resolved settings, complete sustained convergence diagnostics and separately labelled physical DNS errors using the existing projected target and shared metrics.
- [x] #2 Reused established Re180 cases and meshes provide separately labelled continuum-reference errors and same-path sampled-oracle checks, demonstrate the expected undamped-versus-oracle synthetic gap, and verify agreement between van_driest mode and identical prescribed cell-centre samples without claiming physical coefficient truth or attainable DNS error.
- [x] #3 The newly added physical runs pass recorded convergence and tighter-control comparisons under explicit finite budgets. TASK-18 controls are qualified for these runs rather than inherited as universal defaults; failed attempts remain recorded and requirements are not silently relaxed.
- [x] #4 One converged unforced C=0.4 physical initialization profile is published for the selected Re550/N64 mesh in a versioned, hashed package identifying physical scales, actual mesh, coefficient mode/values, numerical settings, convergence evidence and profile content. Its documented contract requires reuse for every later policy, selection and future forcing-realization solve on that case/mesh.
- [x] #5 Focused automated tests verify package round-trip/integrity, rejection of altered or incompatible case/mesh/profile data, and repeated initialization from the saved profile without dependence on a preceding solve. Full evaluation-lifecycle integration remains with later tasks.
- [x] #6 A reproducible evidence report documents the approved run set, numerical checks, synthetic gap, separate synthetic/physical metrics, artifact identities and limitations; it makes no physical-validation, mesh-independence or physical-fit acceptance claim.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Relevant automated tests pass, with commands and outcomes recorded in implementation notes; acceptance criteria are checked only against saved evidence.
- [x] #2 Baseline generation and checking commands, package format, hash coverage, compatibility rules and fixed-initialization usage are documented.
- [x] #3 Run manifests, successful artifacts, tighter-control comparisons and any failed attempts are retained and linked from the report; incomplete or failed profiles are not published as valid initialization baselines.
- [x] #4 D13/D14 decisions and relevant project documentation are updated during implementation to record the selected scope, qualified controls, artifact contract and remaining limitations.
- [x] #5 Implementation plan and notes match the delivered package, and the handoff identifies later lifecycle integration and deferred sensitivity/physical-fit work.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect existing runner artifacts, geometry, reference generation, physical projection, reward-reporting APIs and initialization support. Reuse existing formats and numerical paths where possible; do not build the later evaluation lifecycle.
2. Define the versioned baseline package, hash coverage and compatibility checks. Prepare a run manifest using the approved Re550/N64 setup and established Re180 reference cases/meshes; record exact comparisons, tighter controls and finite budgets before execution. TASK-18 settings are trial starting controls, not automatic Re550 qualification.
3. Add focused tests for package serialization, corruption and case/mesh mismatches, oracle-mode parity and repeatable saved-profile initialization. Implement the minimum generation/checking support needed to satisfy them.
4. Generate the three independent unforced physical baselines and run tighter-control repeats. Retain profiles, convergence diagnostics, settings and every attempted run. If convergence or comparison requirements fail, preserve the evidence and seek review rather than loosening them silently.
5. Reuse established Re180 synthetic evidence where compatible and generate any required matching runs. Compare undamped and sampled-oracle results against independent continuous references, verify van_driest/prescribed parity, and report the same-path oracle check separately. Do not start a new high-Re or physical refinement study.
6. Score the physical profiles against the existing projected Re550 target using shared metrics. Publish only the qualified unforced C=0.4 profile as the physical fixed-initialization baseline, with versioned metadata and hashes. Test repeated initialization without carry-over from a preceding solve.
7. Write the short evidence report and reproducible commands; update D13/D14 and relevant documentation to reflect approved choices and measured qualification. State physical uncertainty, initial-mesh limitations and later integration responsibilities explicitly.
8. Run relevant automated checks, record evidence against each acceptance criterion and Definition of Done item, and finalize only after verification.

This update records approved scope and a future implementation plan only; no source edits or baseline runs are authorized by the current request.

Implementation detail: use a standard-library package reader returning a fresh owned cell-average list for later state replacement (no runner/lifecycle changes). Predeclare 10000 simulated seconds for Re550, since laminar diffusion time 4/(pi^2*nu) is about 222 s and 1000 s cannot cover decay to 1e-8 plus sustained windows. Retain TASK-18 dt40/relaxation0.7 controls; tighter repeats use tenfold smaller steady/profile/Picard tolerances. Require every RMS/max/bulk difference <=2e-7 U+ before publication; 20000 attempts, 100 Picard iterations, 12 retries, 30 wall seconds per run. Synthetic reuse is the six Re180 uniform/tanh N32/64/128 pairs plus existing prescribed tanh N128 parity.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User approved the physical Re550/N64 three-mode baselines, existing Re180 synthetic checks, TASK-18-based trial controls with new physical tighter-control qualification, and a versioned hashed package with focused tests. Requested this task-only planning update; implementation has not started. Exact file layout is delegated to implementation. Physical-fit thresholds remain TASK-24 work.

Current user request authorizes implementation of the previously approved scope. Starting implementation; prior task-only restriction applied to the earlier planning request.

Delivered scripts/baselines.py (exclusive versioned publication and fresh owned initialization reads), scripts/check_baseline_study.py (offline exact-control/sustained qualification, shared physical scoring, synthetic comparisons and file-hash verification), focused tests registered in CTest, docs/task-22-baselines.md and DECISIONS/README/implementation guide updates. Pre-run docs/task-22/manifest.json declares dt40/relaxation0.7, main 1e-8 steady/profile and 1e-9 Picard, tenfold tighter repeats, 2e-7 U+ RMS/max/bulk limits, 20000 attempts/100 Picard/12 retries/30 wall seconds. Before execution selected 10000 simulated seconds from the ~222 s laminar diffusion timescale rather than assuming TASK-18 1000 s covers Re550. All six physical runs pass sustained convergence (three intervals) and tightening; maximum difference 5.398754865e-8 U+ (laminar). No unsuccessful attempts or relaxed requirements. All process/configuration/profile/convergence artifacts retained under docs/task-22/physical; evidence.json hashes 269 files and separately labels all shared DNS scores, six reused Re180 continuous-reference comparisons, oracle self checks and exact prescribed-sample parity. Package identity sha256:25c921b33c74993f22132dc442fc2b5cb3b65c18548054eead41896a14619d21 publishes only unforced Re550 C=0.4. Tests prove exclusive round-trip, corruption/incompatibility rejection, sustained/declared-control enforcement, changed evidence rejection and fresh initialization after a preceding oracle state. Source changes do not add solver lifecycle support.

Verification: python3 -m unittest discover -s tests -p test_baselines.py: 7/7 passed (initial missing API red, then exact-controls missing API red before implementation). Pre-work implicit study suite: 5/5 passed. Fresh standalone Release and Debug configure/build plus ctest --test-dir build/task22-{release,debug} --output-on-failure -j4: 28/28 each, logs docs/task-22/checks-{release,debug}.txt. build/task-4-dev-venv/bin/python -m pytest tests/python/test_rewards.py -q: 9/9 passed. Offline baseline reanalysis completed; python3 scripts/check_baseline_study.py --verify docs/task-22/evidence.json passed. TASK-19 raw-target audit passed unchanged source hashes. git diff --check passed. Report records commands, package/hash coverage, compatibility rules, numerical and physical limitations. Later solver/lifecycle wiring stays TASK-29 and related tasks; sensitivity/bounds TASK-23, physical-fit gates TASK-24. No physical validation, physical mesh independence or attainable DNS fitting claim.

Correction to the file-count typo above: final evidence.json records 151 hashed evidence files, not 269. All six physical scores, six synthetic mesh comparisons and exact parity are verified against saved evidence.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed the approved Re550/N64 three-mode baseline package and reused Re180 synthetic checks. All six physical ordinary/tighter solves converge and pass predeclared 2e-7 U+ comparisons; largest difference 5.399e-8 U+. Published a versioned hashed unforced C=0.4 fixed-initialization profile with exact case/actual-mesh compatibility and fresh-copy reads. docs/task-22-baselines.md links manifests, retained run artifacts, separately labelled shared DNS metrics, continuum-reference errors and exact prescribed-sample parity. Seven focused tests, 28/28 CTests in each Debug/Release build, 9/9 reward tests, evidence-hash verification, unchanged raw-target audit and diff checks pass. D13/D14 and project documentation updated. No physical-validation, mesh-independence or physical-fit acceptance claim; later solver/lifecycle integration and TASK-23/24 work remain deferred.
<!-- SECTION:FINAL_SUMMARY:END -->
