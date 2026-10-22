---
id: TASK-53
title: Select forcing distribution and freeze training/final-test ensembles
status: Done
assignee:
  - '@openai'
created_date: '2026-10-05 21:56'
updated_date: '2026-10-22 18:43'
labels: []
milestone: m-8
dependencies:
  - TASK-52
references:
  - implementation_guide.md
  - DECISIONS.md
  - docs/manufactured-forcing.md
  - fluctuation_data/
  - runs/task-48-retry-enabled/
  - docs/task-53-forcing-freeze.md
  - docs/task-53-forcing-freeze.json
ordinal: 53000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User-approved Stage 2 closeout (supersedes the original actor-selection and pre-run/fresh-generation requirements below): select bounded velocity inversion epsilon=0.10, max_mode=4, 96 training fields from runs/forcing-pilot-velocity-count96 (PCG64 seed532); seed533/count96-seed2 is independent confirmation only; use 96 final-test fields from count96-seed3 (seed534). User confirms seed534 was independently reserved and neither its results nor seed choice informed settings/size selection. Its pre-existing Van Driest evaluation is disclosed; closeout checks only integrity/provenance, never its outcomes. User explicitly accepts Van Driest-only selection evidence and waives frozen-actor production confirmation; learned-actor reliability/input/action ranges remain later-study evidence. Selection and decision rules are retrospective from user-run pilots, not preregistered; this replaces the original before-run decision-rule requirement without claiming it occurred. No feature-scaling/adaptive preprocessing change. Exact frozen hashes, evidence/limits and workflow seal/handoff: docs/task-53-forcing-freeze.md and docs/task-53-forcing-freeze.json. The retained fields and all historical attempts remain unchanged. Ensemble learning/replay belongs to TASK-54/55 and study operations to TASK-56; physical ensemble-mean objective, signed stress and all-member convergence remain unchanged.

Original specification and Stage 1 history:

Source: implementation_guide.md, Sections 1.4; 2.5; 6.5; 7 Phase 7b; DECISIONS.md D16.

Purpose: choose fixed manufactured forcing ensembles that meaningfully vary a frozen state-dependent actor's inputs and velocity profiles while retaining reliable equilibrium solves. Qualitative comparison with the supplied LES examples guides useful variation; it is not a physical-validation or pointwise-fitting claim.

User-approved two-stage scope:
Stage 1 builds a simple configurable pilot sweeper, reports and tests. The user can explore settings themselves. Do not freeze production settings or launch targeted experiments as part of this stage; task 53 remains open.
Stage 2 runs separately agreed targeted experiments, selects forcing settings and sufficiently converged ensemble sizes from evidence, records D16 and freezes independent training/final-test ensembles before study runs.

Stage 1 interface: one TOML file and one command, proposed as python scripts/sweep_forcing.py configs/forcing-pilot.toml --output runs/forcing-pilot-01. Configuration contains version, actor checkpoint, les_directory, seed, increasing counts, optional tight_checks, and explicit named candidate blocks containing distribution, modes, sine and cosine scales. Reuse TASK-51 conventions: amplitudes relative to G before mandatory width-weighted zero-integral projection; Gaussian scales are standard deviations, uniform scales are half-ranges. Start with the existing Fourier generator and different mode spectra/amplitudes; leave a focused extension point for other families, not a general plugin framework. No automatic Cartesian grid, actor-search flags or separate plotting configuration. Relative paths resolve against the TOML; output directory must be new. Use one pilot seed across candidates for comparable draws and save actual fields. Generate/solve the maximum count once per candidate and report prefix means at requested counts. tight_checks=N repeats the first N ordinary realizations with documented stricter solver tolerances, identical saved fields/actor/initialization; zero skips checks. Repeats neither replace ordinary results nor add ensemble members.

Actor: select the lowest successful unperturbed selection E_volume among available runs under runs/task-48-retry-enabled, not the lowest group-average score. Verified representative is reduce_velocity_relaxation_factor/task48-retry-enabled-reduce_velocity_relaxation_factor-s3/selection/selection-00006400.pt, E_volume=3.2363303300379686e-05; SHA-256 176d0aede22548c3e14b672f3495f6fdceec2e90ea3273f243685b135ec8fe20 matches its performance.jsonl record. Incomplete training does not invalidate this successful representative checkpoint or close milestone 7. Load physics, mesh, solver controls, feature definitions and saved unforced C=kappa initializer from accompanying records; account explicitly for relocated historical absolute paths, and fail clearly on missing/incompatible inputs. Freeze the actor; no learner updates or parameter perturbations. Perform an unforced reload-and-solve baseline check before forced sweeps. Every solve resets from the same saved C=kappa initializer, never the preceding realization or a forcing-matched baseline.

LES: use CSV instantaneous/time-average velocities in fluctuation_data. User confirms walls y=-1,+1 and centreline y=0. Keep the two halves separate and map to wall distance d/h=1-|y|. Compare (U_instantaneous-U_time_average)/max(U_time_average) per file with generated (a) deviations from the same actor's unforced profile, retaining mean shift, and (b) deviations from the forced ensemble mean. Normalize generated deviations by the fixed maximum unforced actor velocity, never each realization's own deviation amplitude. Report qualitative magnitude, spatial structure/smoothness and variation locations without numerical LES-fit acceptance thresholds. These spatial samples at one timestep do not establish converged LES fluctuation statistics; half-channel centreline symmetry need not match instantaneous LES profiles. LES is supporting comparison data, not a replacement for the physical mean-profile objective.

Reliability: accept a candidate ensemble only when every prescribed realization converges under fixed settings and finite work limits. Retain failed attempts and do not replace, weaken, clip or omit failed fields. Exploratory sweeps may continue to other candidates, but incomplete candidates receive no accepted ensemble mean/score. Internal bounded solver retries are allowed and reported, not automatically classified as failure. Report stress signs including reverse shear, work, convergence, retries, chi/action ranges and saturation. Signed stress support from TASK-52 supersedes the old nonnegative-stress requirement. Tighter-control comparisons estimate solve uncertainty versus observed profile spread; qualify any quantitative separation rule before Stage 2 selection rather than inventing a production threshold now.

Ensemble sizes: inspect prefix-mean stability using width-weighted RMS and maximum profile changes; use an additional independent pilot seed in Stage 2 to assess whether stabilization is repeatable. Exact counts, convergence thresholds, amplitudes, spectra, final-test size/seeds and any feature-scaling change remain evidence-dependent. Initial feature scaling remains unchanged; report measured input ranges and require explicit versioned configuration/schema for changes, never adaptive case-wide preprocessing.

Final-test protection: tune only on pilot/training data. After distribution and sizes are agreed, generate independently seeded fixed held-out fields, save hashes and separate RNG provenance, and seal them from tuning/checkpoint selection. Integrity checks mean hashes, finite arrays/shapes, mesh/physics compatibility, zero integral and provenance, not judging profile agreement or solve outcomes and revising settings from them.

Boundaries: preserve zero discrete integral, existing implicit-only forcing support and numerical contracts. Ensemble training/evaluation lifecycle and replay belong to tasks 54-55; full comparison/study protocol belongs to task 56. Software tests and LES resemblance do not validate the physical model. This update authorizes task specification only: no source edits or solves yet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Stage 1: one TOML plus output-path command runs explicit named forcing candidates using the existing generator conventions; validates paths/settings/counts and refuses output overwrites. No automatic parameter grid or unnecessary configuration framework.
- [x] #2 Stage 1: the recorded representative actor can be reloaded with compatible run settings and its saved C=kappa initializer; checkpoint identity/hash and baseline are retained. The actor stays frozen, and every forced/tight solve resets independently from the same initializer.
- [x] #3 Stage 1: saved fields and reports include individual profiles, complete-ensemble means/spread, prefix-mean RMS/max changes, chi/action ranges and saturation, stress signs, convergence/retries/work/timing and reproducibility information. Optional tight_checks=N repeats only the first N fields under recorded stricter tolerances without replacing ordinary results or changing ensemble membership.
- [x] #4 Stage 1: qualitative LES comparisons retain separate upper/lower halves mapped by d/h=1-|y|, show the agreed normalized LES deviations and both generated-response definitions, and disclose instantaneous-LES versus steady-ensemble and centreline-symmetry limitations. No per-realization amplitude normalization or pointwise LES-fit acceptance requirement is introduced.
- [x] #5 Stage 1: a failed realization is preserved without redraw or field modification; the candidate has no accepted complete mean/score. Other candidates may proceed. All-success acceptance and bounded-work reporting are tested; negative stress is reported, not forbidden or clipped.
- [x] #6 Stage 2 user-approved selection: retained original and independent second-seed Van Driest pilots support accepted qualitative LES variation, all-realization convergence, sampled profile-spread/solve-uncertainty separation and practical prefix-mean stability. D16 records exact construction, training/final-test sizes/seeds and unchanged feature scaling; retrospective decision rules and waived frozen-actor production confirmation are explicit.
- [x] #7 Stage 2: actual 96-member training and independently reserved 96-member final-test fields are saved with hashes and separate RNG provenance. Disclose the final test's pre-existing Van Driest evaluation and user-confirmed independence from selection; closeout checks integrity only and seals fields/reference targets/results from tuning/checkpoint selection. No adaptive case-wide preprocessing is added.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Stage 1: focused automated tests cover strict configuration/path validation, generator integration/reproducibility, artifact identity, actor/settings ownership and independent resets, prefix statistics, tight-check accounting, complete/failure reporting and LES coordinate/normalization formulas.
- [x] #2 Stage 1: document one minimal TOML example and one invocation, amplitude conventions, counts/tight_checks semantics, output layout, representative checkpoint provenance, relocated-record loading and LES/reliability limitations. Example amplitudes remain explicitly illustrative.
- [x] #3 Stage 1: run relevant tests and only bounded smoke checks needed to verify the tool; record commands, outcomes and limitations. Report Stage 1 readiness separately and leave task 53 open; do not launch Stage 2 targeted experiments or freeze production choices without agreement.
- [x] #4 Stage 2: reconcile DECISIONS.md D16, implementation_guide.md and docs/manufactured-forcing.md with selected production settings and signed-stress policy; publish reproducible frozen training/final-test identities and a clear final-test sealing/handoff procedure.
- [x] #5 Before closing task 53, verify both stages against retained evidence and document unresolved limitations; confirm no ensemble-learning/replay expansion, physical-objective substitution or physical-validation claims.
- [x] #6 Stage 2 user-approved retrospective selection: retain user-run settings, all attempts and field hashes; record qualitative comparisons, convergence/work, sampled numerical uncertainty and two-seed prefix stability. Explicitly disclose that decision rules were not preregistered, accept Van Driest-only selection evidence, and disclose independently reserved final-test fields with a pre-existing Van Driest evaluation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect forcing, checkpoint reload, solver and LES interfaces and retained actor records.
2. Implement strict TOML pilot configuration, frozen-actor independent solves, saved fields and complete/failure reporting with optional tight checks.
3. Add LES comparison outputs, focused tests and a minimal documented example.
4. Run relevant tests and bounded smoke checks only; record Stage 1 evidence and leave Stage 2/open task untouched.

User-approved configuration-only follow-up: create configs/task-53/forcing-pilot-initial.toml with the four discussed Gaussian candidates, seed 53, counts [2,4,8], tight_checks=2, and user-selected original_best/s3 selection-00005900.pt actor. Check TOML and relative paths without solves. Do not launch experiments or freeze production settings.

Stage 2 closeout approved by user:
5. Verify training seed532, confirmation seed533 and independently reserved final-test seed3 fields/settings/hashes; do not inspect final-test outcomes.
6. Publish frozen identities and integrity-only verification/handoff, record accepted Van Driest evidence and retrospective decision limitations.
7. Reconcile D16, implementation guide and forcing docs; run focused tests and close only after verification.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Specification updated from user discussion only. Stage 1 interface and two-stage delivery agreed; no source changes, sweeps or task completion authorized by this update. Status remains To Do.

Stage 1 implemented: scripts/sweep_forcing.py and python/channel_rans/forcing_pilot.py provide strict single-TOML named candidates, TASK-51 field artifacts, frozen selection-actor reload, independent saved-C=0.4 resets, unforced baseline verification, complete-only means/spread/prefix statistics, optional first-N tight repeats, individual convergence/work/stress/input/action/timing reports, and separate-half LES comparisons with both agreed response definitions. Minimal illustrative and zero-field smoke TOMLs added; docs/forcing-pilot.md documents interface, output layout, conventions, relocation, limitations and retained verification. Historical absolute paths are not followed: run-owned completion artifacts are checked by committed hashes. Baseline reload allowance is explicitly 1e-7*u_tau, not a physical/LES/production-selection threshold.
Read-only ranking of 802 available successful individual selection artifacts confirms the specified selection-00006400.pt representative has the minimum E_volume and expected SHA-256. No actor search/training/perturbations, adaptive feature scaling, production freeze or held-out generation added.
Final verification (channel-rans-dev Python, OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1): python -m pytest tests/python/test_forcing_pilot.py tests/python/test_forcing.py tests/python/test_forced_solver.py tests/python/test_selection.py tests/python/test_state_features.py -q => 137 passed, one existing CPU-test PyTorch CUDA-driver warning. git diff --check passed. Broader optional command including test_forced_verification.py/test_initial_actor.py returned 136 passed, 21 optional-input skips and one setup failure from missing TASK25_RUN_SOLVER; no TASK-52 refinement campaign was launched.
Bounded software-only smoke: timeout 120 python scripts/sweep_forcing.py configs/forcing-pilot-smoke.toml --output runs/task-53-stage1-smoke-v2 => all three solves converged, complete 1/1 candidate; baseline maximum historical-profile difference 8.881784197001252e-14 m/s; ordinary/tight maximum difference 6.785327855141077e-11 m/s. Ordinary accepted/rejected/nonlinear counts 1205/7/33430; tight 2428/8/70186. Figure inspected. An earlier identical zero-field three-solve smoke is preserved under runs/task-53-stage1-smoke; v2 verifies final-state telemetry and raw-profile archives. No nonzero targeted pilots were run.
Stage 1 ready for user exploration. Task deliberately remains In Progress with Stage 2 criteria/DoD unchecked. Stage 2 needs separately agreed targeted experiments, second pilot seed, production distribution/size decision and independent sealed final-test fields. Finite solver work limits are retained; binding wall-clock enforcement remains unsupported and disclosed. Smoke zero spread is not forcing-selection evidence.

Created user-approved configs/task-53/forcing-pilot-initial.toml with original_best/task48-retry-enabled-original_best-s3/selection/selection-00005900.pt (explicit user override of earlier representative), four agreed Gaussian candidates, seed 53, counts [2,4,8] and two tight repeats per candidate. Relative paths adjusted for nested directory. Python stdlib-only checks passed for TOML, checkpoint/LES path existence, settings, vector lengths and paired coefficient variances; git diff --check passed. No solver imported, checkpoint loaded, fields generated or experiments launched. Actor compatibility/reload baseline remains to be checked by the runner when a launch is separately authorized.

User-approved Stage 2 closeout: bounded velocity inversion epsilon=.10, max_mode4, Van Driest kappa=.4/A_plus26; 96 training fields seed532, independent confirmation seed533, 96 final-test fields seed534. User confirms final test independently reserved and neither outcomes nor seed choice informed settings/size. User accepts Van Driest-only evidence and waives frozen-actor confirmation. Updated description/AC/DoD explicitly disclose retrospective decision rules and pre-existing final-test Van Driest evaluation rather than claiming preregistration or no prior evaluation.
Integrity-only verification loaded design/inverse artifacts without RNG draws or equilibrium solves, checked all content/array/field hashes, finite arrays, (96,64) shapes, common design excluding seed, common mesh/physics/initializer and solver controls, source-manifest linkage, per-field zero integral and no duplicates across 288 fields. Seeds verified 532/533/534. Final-test outcomes/figures/profile archives were never opened. Pilot 96/96 attempt convergence and field/profile identities plus one tight repeat each independently checked. Training/confirmation spread RMS .415765/.403072 m/s; tight max differences 1.52e-10/2.38e-10; late target-relative movements 1.08%/2.07%; signed reverse shear retained. Both pilot comparison figures visually reviewed; smooth broad variation accepted, near-wall LES structure/larger deviations not matched. No numerical LES-fit threshold.
Published docs/task-53-forcing-freeze.md and JSON with all pinned identities, reproducible integrity-only command, exact schema/loader, separate RNG provenance, workflow seal and TASK-54/56 handoff. Final-test sealing is a documented workflow, not filesystem access enforcement; ignored runs arrays must be durably archived. Historical gate labels/settings/attempts and all fields unchanged. Reconciled DECISIONS D16, implementation guide, manufactured-forcing/pilot/velocity-design docs.
Verification: documented integrity command PASS for all 288 distinct fields; JSON/cross-document link checks PASS; git diff --check PASS. Single-threaded channel-rans-dev pytest across forcing pilot/sources/inverse/scoring, forcing, velocity design/forcing/confirmation, forced solver, selection and state features: 310 passed in 34.93s, two warnings (empty DNS validation fixture, CPU PyTorch CUDA-driver availability). Prior Stage 1 137-test/smoke evidence and completed subtasks retained. No new retained sweeps, production solves, learner/replay expansion, physical-objective substitution or physical-validation claims. Remaining limitations: one tight member per pilot, finite two-seed size evidence not exact population convergence, unverified learned-actor reliability/ranges, no binding wall-clock limit.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Selected and froze bounded velocity-inversion forcing (epsilon=.10, max mode4): 96 exact training fields seed532, seed533 independent pilot confirmation, and 96 independently reserved final-test fields seed534. User accepts Van Driest-only selection evidence; retrospective decision rules and prior final-test Van Driest evaluation explicitly disclosed. Verified all 288 fields/hashes/provenance/mesh/physics/zero integrals without inspecting final-test outcomes; both pilots 96/96 convergence. Published pinned JSON identities, evidence/limitations and integrity-only sealing/handoff in docs/task-53-forcing-freeze.md; reconciled D16 and related guides. Regression verification: 310 passed; documented integrity/link checks and git diff --check passed. No production reruns or ensemble learning/replay implementation.
<!-- SECTION:FINAL_SUMMARY:END -->
