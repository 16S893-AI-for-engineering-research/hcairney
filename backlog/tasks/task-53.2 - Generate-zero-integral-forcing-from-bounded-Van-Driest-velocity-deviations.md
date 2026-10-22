---
id: TASK-53.2
title: Generate zero-integral forcing from bounded Van Driest velocity deviations
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-22 03:36'
updated_date: '2026-10-22 04:11'
labels: []
milestone: m-8
dependencies: []
references:
  - src/MomentumFlux.cpp
  - src/CoefficientField.cpp
  - docs/manufactured-forcing.md
  - docs/forcing-pilot.md
  - runs/task-53/
parent_task_id: TASK-53
ordinal: 89000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Exploratory forcing pilots under runs/task-53 show velocity deviations accumulating toward the channel centre. The user approved a new reference-calibrated forcing family: prescribe bounded deviations from a fixed Van Driest unforced discrete equilibrium, then back out the additional forcing. The velocity bound applies to cell-average velocities on that reference mesh and closure, not to responses under other closures. Saved forcing fields may later be used unchanged in training; Van Driest target profiles are not training targets.

Agreed mathematical contract: use modes n=1,...,N with b_n(y)=(1-cos(n*pi*y/h))/2; take analytic cell averages, subtract each mode's first-cell average from all its cells, and normalize each resulting vector by its maximum absolute value. The resulting q_n have q_n,0=0 and max_i|q_n,i|=1. Form delta U_i=sum_n a_n*q_n,i with sum_n|a_n|<=epsilon*max_i U_baseline,i. This is a conservative bound on discrete cell averages, not a guarantee on arbitrary continuous reconstructions. The centreline deviation may be nonzero.

Agreed sampling: independently draw z_n from unit exponential distributions, set p_n=z_n/sum(z), choose independent equiprobable signs s_n, draw r uniformly in [0,1], and use a_n=epsilon*U_baseline,max*r*s_n*p_n. No extra higher-mode attenuation initially. This is not uniform sampling over the coefficient ball; r controls the coefficient budget rather than the achieved maximum deviation. Do not normalize final profiles to hit the bound, clip coefficients, or redraw based on forcing magnitude or solve outcomes.

The fixed-coefficient baseline is constructed directly from the actual discrete balance: face stress T_j=G*(h-y_j), invert T=(nu+ell_j^2*abs(s))*s for face gradients using the solver's fixed Van Driest face mixing lengths, then reconstruct cell velocities using its wall and interior gradient formulas. The wall mixing length is zero. Target profiles preserve the first-cell velocity and hence wall stress; the solver directly imposes zero centreline stress. Calculate each forcing as f_i=-(T_right-T_left)/width_i-G using the actual transport operator. The sum of width_i*f_i then reduces to the boundary stress balance, up to rounding. Do not subtract the forcing mean afterward, because that changes the intended equilibrium.

Three separately usable stages: design deviations; calculate forcings from saved targets; confirm saved forcings through independent solver calls. Gate 1: explicit user review/approval of saved deviation shapes, sampling and amplitudes before advancing the exploratory ensemble to forcing calculation. Gate 2: explicit user review/approval of forcing profiles, magnitudes, integral checks and confirmation settings before ensemble confirmation solves. Small bounded checks needed for software verification are distinct from user-selected exploratory ensemble runs; gates must not be treated as automatically satisfied by tests.

Confirmation starts every solve from the same unforced discrete Van Driest baseline, not from its target or previous realization. Measure target-versus-recovered differences and achieved deviation; do not impose a required profile-error tolerance or fail a recovered profile merely for exceeding epsilon by a numerical amount. Existing solver convergence and forcing-integral validity checks remain meaningful and are reported separately. Preserve all failed attempts without modification or replacement.

Scope excludes training/replay integration, guarantees under other closures, production distribution/size selection, production or held-out ensemble freezing, and physical-validation claims. Configuration example values are illustrative; actual preview settings and solve budgets require user agreement. This task authorizes specification only at creation: no source edits or solves yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 An explicit configuration identifies case/mesh, fixed Van Driest parameters, epsilon, maximum mode number N, realization count and dedicated random seed. Invalid or nonfinite inputs are rejected, the exact zero-deviation case is supported, and submitted/resolved settings are retained. Example numerical values are clearly non-production.
- [x] #2 The unforced reference is obtained from the discrete equilibrium stress and fixed Van Driest mixing lengths, with stable inversion of the stress-gradient relation and reconstruction using the actual wall/interior distances. Re-evaluation reports baseline residual, wall stress and centreline stress; no iterative convergence tolerance silently sets its boundary balance.
- [x] #3 Design outputs use analytically cell-averaged shifted cosine modes, first-cell subtraction and per-mode maximum-absolute normalization. Every generated deviation has zero first-cell value and satisfies the maximum cell-average deviation bound relative to the fixed baseline maximum within floating-point allowance; centreline deviations are not forced to zero.
- [x] #4 Coefficient sampling follows the agreed exponential-fractions, independent-signs and uniform-budget rule reproducibly, without extra spectral attenuation, profile-amplitude normalization, clipping or outcome-based redraw. Coefficients, mode shapes, budget fraction and achieved maximum deviations are saved and distinguished in reports.
- [ ] #5 Deviation generation can stop with saved baseline, targets and preview plots. Gate 1 requires recorded explicit user approval before the exploratory ensemble advances to forcing calculation; the preview stage does not implicitly launch that calculation or confirmation solves.
- [ ] #6 Forcing calculation consumes the saved targets and uses the actual discrete transport operator with fixed reference coefficients. Every field passes the existing width-weighted zero-integral validity check without subtracting its mean. Report dimensional forcing RMS/peak, boundary stresses and integral diagnostics without imposing a new forcing-magnitude rejection threshold.
- [ ] #7 Calculated fields and reference/provenance data are saved reproducibly with content hashes and explicit mesh/physics/closure identity. Reload and downstream stages consume saved arrays rather than redraw coefficients; the representation is versioned and does not mislabel inverse-generated fields as original Fourier-forcing coefficients. Existing forcing artifacts and consumers remain supported.
- [ ] #8 Forcing calculation can stop with plots and diagnostics for Gate 2. Explicit user approval of forcing outputs and finite confirmation settings is required before exploratory ensemble confirmation; neither review gate is implicitly passed by successful tests.
- [ ] #9 Confirmation capability loads saved forcing fields and independently solves each with the same fixed Van Driest coefficients and unforced reference initializer. It saves recovered profiles, convergence/failure status and solver work, maximum and width-weighted RMS target differences, and actual maximum relative deviation using the fixed baseline denominator.
- [ ] #10 Confirmation measures differences without a required profile-error tolerance or an epsilon-based acceptance threshold. Existing solver and integral checks are retained; all failed fields/attempts remain visible without clipping, weakening, replacement or redraw. Reports clearly separate construction guarantees from measured solver recovery and do not claim a bound for other closures.
- [ ] #11 Focused automated tests and user documentation cover the three-stage workflow, two approval gates, reproducibility, discrete boundary/bound contracts, artifact identity and failure reporting. Exploratory runs, production choices and training integration are not launched or added implicitly.
- [ ] #12 The stage-1 design configuration explicitly controls the number of generated deviation profiles (a positive integer). Stage 1 saves exactly that many deviations and target profiles, their coefficients, baseline, mesh, fixed closure and resolved settings, and visualizes example deviations from those saved profiles. After Gate 1 approval, this saved stage-1 output is the direct input to stage 2: calculate one forcing for every saved target, retaining profile identities and ordering, without resampling, regeneration from the seed, or a second independently specified design configuration.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Run and record focused tests covering analytic cell averages, boundary shifts, coefficient budgets, zero amplitude, seed repeatability, discrete baseline balance, transport/forcing consistency, zero integral, saved-array reload/integrity, and confirmation success/failure accounting. Numerical assertions in software tests are permitted; they do not establish an ensemble profile-error acceptance threshold.
- [ ] #2 Provide a minimal illustrative configuration and documented stage invocations/output layout, sampling equations and units, fixed normalization, cell-average-only bound, reference-closure dependence, and potential for large forcing from detailed profiles.
- [ ] #3 Record test commands/results and any bounded software-verification solves separately from exploratory runs. Record user approvals at the two gates before advancing user-selected ensembles; leave larger runs pending if approval is absent.
- [ ] #4 Document the artifact/schema compatibility decision and downstream handoff for fixed fields without expanding into training integration or freezing production/held-out ensembles. Keep parent TASK-53 open for its remaining decisions.
- [ ] #5 Tests verify that the configured profile count matches saved stage-1 arrays and the number of stage-2 forcing fields, that stage 2 uses the saved target values and ordering without resampling, and that preview plots are derived from the saved stage-1 profiles.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Authorized scope: stage 2 through Gate 2 only; stage 3 and confirmation settings remain pending.
1. Record explicit user Gate 1 approval against the saved runs/velocity-design-preview manifest; preserve stage-1 files unchanged.
2. Add tested stage-2 calculation consuming saved targets and fixed coefficient field in saved order using core transport, with no mean subtraction or resampling.
3. Save a distinct versioned fixed-field artifact with source manifest identity, arrays/hashes, closure/physics/mesh, per-profile integral and boundary diagnostics and Gate 1 approval; Gate 2 pending.
4. Add reload-derived forcing plots/reports, CLI, focused tests and documentation while preserving existing Fourier consumers.
5. Calculate all 12 approved saved targets, report magnitudes and checks, and stop for explicit Gate 2 review. No iterative solves or automatically selected confirmation budget.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Stage-1-only implementation completed at user-requested boundary. Added python/channel_rans/velocity_design.py, scripts/design_velocity_deviations.py, illustrative configs/velocity-design-example.toml, docs/velocity-design.md and a link from docs/manufactured-forcing.md. C++ Solver bindings now expose construction-only van_driest_reference and evaluate_transport using the actual CoefficientField and transport diagnostics. Baseline uses rationalized quadratic inversion and actual wall/interior distances; no iterative solve sets its balance.
Stage 1 strictly validates config, generates exactly count saved targets with analytic shifted/normalized cosine cell averages and dedicated PCG64 exponential/sign/uniform-budget sampling, and retains coefficients, modes, budgets, achieved deviations, baseline balance, mesh/physics/closure, submitted/resolved settings and content hashes. Distinct channel-rans-velocity-design-v1 schema; existing Fourier forcing consumers unchanged. Preview/report reload saved arrays; gate_1 remains pending. Original TOML line endings retained. Degenerate/unresolvable shifted modes are rejected, never replaced.
Verification: test-first failures observed for the missing core reference API and missing design module before implementation. Rebuilt editable compiled package via channel-rans-dev Python pip install -e . --no-build-isolation and built matched run_solver via cmake --build build/python/cp311-cp311-linux_x86_64/Release --target run_solver -j2. Final command (OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1, TASK25_RUN_SOLVER=$PWD/build/python/cp311-cp311-linux_x86_64/Release/run_solver): python -m pytest tests/python/test_velocity_design.py tests/python/test_forcing.py tests/python/test_forced_solver.py tests/python/test_forcing_pilot_sources.py tests/python/test_solver.py -q => 193 passed in 6.73 s (27 new stage-1 tests). git diff --check passed. Illustrative configuration resolved/validated only; no profiles generated from it. A temporary test preview was visually inspected. An earlier regression invocation had 186 passes and six setup failures solely because TASK25_RUN_SOLVER was unset; rerun with the matched fresh runner passed.
Only small temporary software fixtures and existing bounded regression solves ran; no exploratory ensemble, forcing calculation, confirmation campaign, production/held-out freeze or training integration was launched. Gates are not passed by tests. AC 1-4 verified; later/combined stage criteria and DoD remain unchecked because stages 2/3 are deliberately pending. Task 53.2 remains In Progress and parent TASK-53 remains open. Next user action: agree preview settings (case/mesh, fixed closure, epsilon, N, positive count, seed), then generate/review saved stage-1 deviations. Explicit Gate 1 approval against the saved manifest is still required before advancing to forcing calculation.

User explicitly approved stage 1 and requested stage 2 through the next review gate. Reviewed source: runs/velocity-design-preview, manifest SHA-256 ae10acf7f262f21a423d8c5a20f5a9c0cbe463bce53297af2cec65cabcd2dcc8. Saved original.toml matches current configs/velocity-design-example.toml: Re550 case, epsilon 0.10, N=4, count=12, seed=532, kappa=0.4, A_plus=26. Gate 1 approval applies to these saved targets; stage-1 immutable metadata remains its historical pending state. Gate 2 and all confirmation settings remain unapproved.
<!-- SECTION:NOTES:END -->
