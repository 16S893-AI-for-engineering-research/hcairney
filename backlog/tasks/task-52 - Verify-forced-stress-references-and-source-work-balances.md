---
id: TASK-52
title: Verify forced stress references and source-work balances
status: Done
assignee:
  - '@openai'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-21 18:24'
labels:
  - implementation
milestone: m-8
dependencies:
  - TASK-51
  - TASK-15
references:
  - implementation_guide.md
  - docs/manufactured-forcing.md
  - docs/task-52-verification.md
  - docs/task-52-evidence.json
ordinal: 52000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.5; 4.3; 7 Phase 7b; docs/manufactured-forcing.md (TASK-51 handoff).

Purpose: bridge saved TASK-51 forcing artifacts to the implicit solver and independent steady references, and verify forced profiles, stress, momentum and energy accounting. Zero integrated momentum forcing changes interior stress and can supply nonzero work. These are numerical/software checks, not physical-model validation.

User-approved design:
- Support implicit advancement only in this task, for prescribed coefficients and closure callbacks, through Python and standalone configuration. Explicit forcing support is out of scope.
- Standalone configuration selects an existing TASK-51 artifact directory and realization index. Validate actual faces and physical case, consume saved arrays without resampling, and record artifact identity/index in outputs.
- Accept an owned, finite, mesh-sized cell-average forcing array. None explicitly means zero on every solve; no retained forcing between solves. Reject nonzero weighted integral beyond TASK-51's existing dimensional, scale-aware binary64 allowance; do not silently reproject solver inputs.
- Interpret saved forcing as piecewise constant and cumulative stress as piecewise linear. Extend independent reference inversion of nu*s + ell^2*abs(s)*s = T to signed stress/shear, without clipping. Use matching cumulative forcing in stress diagnostics.
- Include forcing throughout implicit assembly, refreshed residuals and convergence checks. Share correct diagnostic calculations; detailed balance fields need not enter learning observations, rewards or replay. Exercise detailed output in standalone verification.
- Refinement uses laminar and constant C=kappa closures, with a separate constant-returning callback parity check. Fix f(y)=A*sin(2*pi*y/h), provisionally A/G=1 and 2 for ordinary and negative-interior-stress fixtures. On N64/N128/N256, all tanh a=2, calculate analytic cell averages separately and apply TASK-51 projection on each mesh. Thus all grids represent the same smooth forcing, not transfers of an N64 staircase field. Compare each solve with its matching saved-field reference and check those references approach the smooth-forcing reference.
- Verify zero-forcing single-realization parity without implementing ensemble learning or full aggregation. Keep synthetic matched-closure fixtures separate from the physical objective. Production amplitudes, distributions, ensemble sizes and tuning remain TASK-53 work; ensemble aggregation remains TASK-54 work.

Implementation-time qualification: select and record a named current RL numerical configuration as the starting point, including physics, kappa, implicit controls, stopping criteria, work limits and reproducible initialization. Qualify tighter solve/reference controls and defensible pass thresholds during implementation; no further user design decision is required unless qualification exposes a scope or method change. Define checks before qualification, investigate failures rather than weakening thresholds to pass, and do not infer exact convergence order without assessing the existing method/wall treatment.

Documentation reconciliation is implementation work: update the guide/decision record and TASK-51 handoff as needed to reflect approved signed-stress support, implicit/configuration scope and resolved ownership. Do not retain the older unconditional initial nonnegative-stress restriction. No source or documentation edits are authorized by this task-specification update alone.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Implicit prescribed-coefficient and closure-callback solves accept owned finite mesh-sized cell-average forcing through the Python interface; None resets to zero on each solve. Wrong shape/size/nonfinite inputs and weighted integrals outside TASK-51 tolerance are rejected without silent reprojection; ownership and forced/unforced/re-forced reuse are tested.
- [x] #2 Standalone configuration loads a saved TASK-51 artifact realization, validates actual mesh faces and physical case, uses saved arrays without regeneration, and records artifact identity and realization index for reproducibility.
- [x] #3 Forcing enters implicit right-hand-side assembly, refreshed nonlinear/steady residuals and convergence checks consistently. Constant-returning callback results agree with the corresponding prescribed-coefficient forced solve.
- [x] #4 Independent forced references use T(y)=G(h-y)+integral_y^h f with piecewise-constant saved forcing and support signed inversion of nu*s+ell^2*abs(s)*s=T. Positive, zero and negative stress/shear cases are verified without clipping or unsigned-reference misuse; PDE stress diagnostics use matching cumulative discrete forcing.
- [x] #5 Momentum diagnostics verify sum(dy*R)=Gh+sum(dy*f)-T_wall for arbitrary states; converged zero-integral cases recover wall stress Gh within source-roundoff and solve tolerances, without requiring that equality during transients.
- [x] #6 Energy diagnostics expose separate pressure work and forcing work sum(dy*f*U), and verify dE/dt=pressure_work+forcing_work-dissipation, including a zero-integral field with nonzero work and signed-shear cases. Shared calculations remain correct; no new learning observation/reward/replay fields are required.
- [x] #7 Laminar and constant C=kappa forced fixtures use a fixed k=2 sine with provisional A/G=1 and 2 on N64/N128/N256 tanh a=2 meshes. Each mesh receives separately calculated/projected cell averages of the same smooth forcing and satisfies the zero-integral allowance; include observable profile changes and verified negative interior stress.
- [x] #8 Forced refinement compares solver cell averages with matching independent saved-field references using width-weighted RMS, maximum and bulk velocity errors normalized by sqrt(Gh). Check reference tightening/subdivision, a smooth laminar analytic solution, and approach of mesh-specific references to the smooth-forcing reference; demonstrate solve/reference uncertainty is smaller than measured mesh error using documented qualified thresholds.
- [x] #9 None and explicit zero forcing preserve unforced results in Python and standalone single-realization checks. Full ensemble aggregation/learning is not added, and synthetic matched-closure references are not substituted for the physical target.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record the exact baseline RL configuration, physical case, closure/forcing settings, initialization, implicit and stopping controls, work limits, mesh definitions and tighter qualification runs needed to reproduce the checks.
- [x] #2 Document pass rules before qualification and retain measured evidence: TASK-51 integral allowance, scale-aware rounding-level balance tolerances, independent reference checks, solve/reference accuracy separation, refinement changes/rates and observable forcing effects. Explain any absolute floors or departures from expected refinement; investigate failures rather than relaxing gates to pass.
- [x] #3 Focused C++/Python and standalone tests pass, including input validation/ownership/reset, signed reference, implicit callback parity, momentum/energy identities, forced refinement and zero-forcing regression. Run relevant existing implicit/unforced regressions and record commands/results.
- [x] #4 As part of implementation, reconcile implementation_guide.md, DECISIONS.md and docs/manufactured-forcing.md as needed with approved signed-stress policy and TASK-52 interface/configuration ownership; document standalone usage and reproducible verification fixtures/results.
- [x] #5 Review confirms no explicit-solver forcing expansion, ensemble learning/aggregation, production forcing selection or physical-validation claims were introduced; record numerical limitations and any genuine follow-up work.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Record baseline configuration and pass rules before qualification; use channel-rans-dev. Accept actual-face differences only within 64*eps*h, with physical case checks and forcing-integral revalidation on solver widths; preserve saved values and hashes (user-approved).
2. Test and implement owned per-solve forcing for implicit prescribed/callback advancement, shared residual/stress/momentum/energy diagnostics, input rejection and zero/reset parity; leave explicit advancement unchanged.
3. Extend independent reference integration to signed stress with piecewise-constant forcing; test signed inversion and analytic laminar cases.
4. Add standalone saved-artifact selection, integrity/mesh/case checks and identity output, with detailed balance verification and standalone parity.
5. Qualify laminar and constant C=0.4 k=2 sine A/G=1,2 on N64/128/256 tanh a=2, using independently generated/projected averages, tighter solver/reference repeats and smooth-reference comparisons; retain measured evidence.
6. Reconcile guide, decisions and forcing handoff; run focused and relevant unforced regressions, and finalize only verified criteria.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Initial inspection only; no source or documentation changes. Paused for user review as requested after the active Python could not import channel_rans (ModuleNotFoundError). A channel-rans-dev Conda environment exists and README.md identifies it as the persistent development environment; proposing to use it without changing the active/base environment. Implementation plan and qualification remain pending.

User approved channel-rans-dev; import succeeds there. Inspection found a TASK-51/TASK-52 mesh handoff issue before implementation: on configs/production_steady_re180.json (N64 tanh a=2, h=1), forcing._case faces and Solver.geometry faces differ in 45 entries, max absolute difference 5.551115123125783e-16 m. Python forcing.py and C++ Grid.cpp evaluate equivalent tanh formulas with different arithmetic, so exact face equality would reject an otherwise matching existing artifact. Pausing for requested review of actual-face compatibility policy; propose a documented scale-aware roundoff allowance plus integral revalidation on solver widths, without changing saved arrays or mesh hashes. Alternative exact saved-face geometry needs an explicit geometry-input extension. Baseline Python invocation: 86 tests passed; six standalone parity cases failed only because TASK25_RUN_SOLVER was not supplied, not a solver failure; rerun with a matched build is pending. No source changes.

User approved the tolerance-based mesh compatibility approach. The allowance is dimensional (64*eps64*h); it is not a mesh-accuracy allowance and does not authorize field reprojection.

Implemented initial forcing/implicit/diagnostic slice and signed independent reference integration. Red tests confirmed prior rejection/missing API; current focused results: 101 Python forcing/solver tests, 7 standalone artifact tests, 6 C++ implicit/balance/reference regressions passed. Native TASK-51 stored-NPZ reading with OpenSSL SHA-256 verifies saved arrays without RNG or Python at execution. Standalone checks actual faces with approved 64*eps*h allowance and rechecks forcing integral on solver widths. Prequalification exploratory runs with TASK-22 relaxation 0.7 converged at all meshes/amplitudes/closures, main and tenfold tighter. Qualification plan now explicitly names current TASK-48 tanh-state-local-replay-cells-s1 RL configuration (relaxation override 0.5); pass rules recorded in docs/task-52-verification.md before the full qualification campaign. Running reproducible scripts/verify_forced.py next.

Final verification: all 165 campaign checks passed in Debug and Release for 12 laminar/constant-C k=2 sine fixtures (A/G=1,2; N64/128/256; tanh a=2). Named starting RL configuration is configs/task-48/task48-tanh-state-local-replay-cells-s1.toml with explicit relaxation=0.5 and reconstructed TASK-22/TASK-29 physics/numerical controls; each mesh uses its independently converged unforced C=0.4 initializer. Predeclared rules, exact settings, reproduction commands, error/rate table and limitations are in docs/task-52-verification.md; retained measurements/build/environment/field identifiers are in docs/task-52-evidence.json. Worst solve/reference uncertainty-to-mesh-error ratio is 6.1823e-5 (<0.01 gate); all RMS/max/bulk errors and saved-to-smooth reference differences decrease with refinement. Verified negative interior stress/reverse shear and nonzero forcing work; no relaxed gates. Source balance defects remain below documented rounding allowances. Final Release tests: 149 focused Python tests, including direct standalone zero-vs-unforced parity and fixed-time assembly against an independent linear system; 20 selected CTest implicit/unforced/reference/geometry/explicit-transient/runner/build-safety regressions. Earlier matched Debug build: 137 Python tests, 14 selected CTest regressions, and 165 campaign checks. Final git diff --check passes and retained runner hash matches final Release executable. Broader training/retained-study suite not run. Native stored-NPZ loader adds documented OpenSSL Crypto build dependency; no Python at standalone execution, no regeneration. Forced CSV uses v3; unforced v1/v2 is preserved. Guide, decisions, schema, Python docs and TASK-51 handoff reconciled. Scope review found no explicit forcing advancement, ensemble learning/aggregation, production distribution choice, physical-target replacement or physical-validation claims; no new follow-up task needed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented owned per-solve forcing for implicit prescribed/callback solves, native saved-artifact selection with approved actual-face tolerance and reproducible identity, signed independent references, and consistent stress/momentum/energy diagnostics. Qualified all 12 fixed refinement fixtures against tighter solves/references and smooth analytic/reference cases: 165 checks passed with worst uncertainty/error ratio 6.1823e-5. Final Release verification: 149 Python tests and 20 selected CTest regressions passed; Debug qualification also passed. Reproduction/results: docs/task-52-verification.md and docs/task-52-evidence.json. Explicit forcing, ensemble learning and production tuning remain out of scope.
<!-- SECTION:FINAL_SUMMARY:END -->
