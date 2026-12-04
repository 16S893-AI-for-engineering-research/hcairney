---
id: TASK-89
title: Add optional fixed Van Driest velocity initialization to RL training
status: Done
assignee:
  - '@pi'
created_date: '2026-10-21 20:06'
updated_date: '2026-10-21 20:43'
labels: []
dependencies: []
references:
  - python/channel_rans/training_config.py
  - python/channel_rans/initialization.py
  - scripts/baselines.py
  - python/channel_rans/scripted.py
  - python/channel_rans/run_scripted.py
  - python/channel_rans/state_protocol.py
  - python/channel_rans/train.py
  - python/channel_rans/checkpoint.py
  - python/channel_rans/selection.py
  - python/channel_rans/update_diagnostics.py
  - docs/task-22/physical/re550_van_driest_main/solver
documentation:
  - docs/task-22-baselines.md
  - docs/training-toml.md
  - DECISIONS.md
type: feature
ordinal: 87000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
RL training currently starts every solve from the saved unforced constant C=0.4 equilibrium. The user approved adding an optional start from the velocity obtained by solving with the sampled Van Driest coefficient profile, while retaining the current default. This enables controlled comparisons of solver work and training behavior without chaining solutions between evaluations.

Agreed scope: the existing re550-n64-a2-v1 training case; kappa=0.4, A_plus=26, outer_model=none; a saved, independently converged unforced velocity profile, not a new solve at training startup. The retained source is docs/task-22/physical/re550_van_driest_main/solver, with the tighter-control comparison documented in docs/task-22-baselines.md. The proposed user-facing choice is [initialization] mode="constant"|"van_driest", with omission preserving constant initialization.

Van Driest determines only the initial cell-average velocity. Learned coefficients, coefficient bounds, rewards, target data, nonlinear controls and convergence requirements remain unchanged. This intentionally extends the current documented fixed C=kappa initialization contract; historical evidence and existing package meanings must remain unchanged. Arbitrary imported profiles, other meshes/cases, configurable Van Driest parameters, previous-solve warm starts, and a large training comparison study are outside scope. Passing software tests must not be presented as proof of improved learning, general convergence, or physical accuracy.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Training TOML accepts [initialization] mode="constant" or mode="van_driest"; invalid modes and unknown keys are rejected. Omitting the table preserves existing constant-start behavior, resolved identities and legacy JSON/scripted behavior.
- [x] #2 The Van Driest choice uses a separately identified saved package of cell-average velocities from the retained unforced kappa=0.4, A_plus=26, outer_model=none steady solve. Existing constant packages and historical evidence are not overwritten or reinterpreted.
- [x] #3 Initialization validation rejects altered packages, invalid or nonfinite velocity data, incompatible physics or actual faces, and source evidence that does not satisfy the declared sustained steady-convergence checks. Existing constant-package rejection checks remain effective.
- [x] #4 All training solves, bounded convergence-failure resamples, unperturbed performance/selection checks, and enabled paired update-diagnostic solves start from a fresh owned copy of the selected saved velocity, never from a preceding solve result.
- [x] #5 The selected start works for both coordinate-only and state-only actors. State-only initial observations are reconstructed from the selected velocity, and the learned actor still supplies coefficients during the solve.
- [x] #6 Resolved configuration, inspection output, saved evaluation evidence and state-feedback protocol metadata consistently identify the selected initialization and its package/content identity; no Van Driest run is mislabeled as a C=kappa start.
- [x] #7 Checkpoint/replay compatibility includes the selected initialization identity. Same-choice resume is supported, changing the choice is rejected, and existing compatible default-start resumes remain supported.
- [x] #8 Dry-run and inspection remain solve-free and create no run output or initialization package. Training startup does not generate or recompute a missing package; missing or inconsistent retained inputs produce a clear error.
- [x] #9 Automated regression tests cover unchanged defaults, both choices, invalid inputs, fresh-copy isolation, actual velocities delivered to solver entry points, state observations, truthful metadata, and compatible/incompatible resume.
- [x] #10 A bounded real-solver smoke check demonstrates that the Van Driest option reaches the training and performance-check solve paths without changing solver controls or acceptance requirements; results and any limitations are recorded without claiming broad convergence or learning benefits.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Update docs/training-toml.md with the option, default, supported case/parameters, saved-input requirements and an example; record the approved extension to the fixed-start contract in DECISIONS.md and relevant implementation guidance.
- [x] #2 Record the new package source, content identities and convergence/tightening evidence; verify retained historical inputs remain unchanged.
- [x] #3 Record commands and results for focused tests, relevant existing regression tests and the bounded smoke check, including any tests not run and why.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add regression tests for unchanged defaults and the opt-in saved Van Driest start.
2. Publish a separate versioned package from retained TASK-22 Van Driest evidence; validate its identity, source convergence, physics and actual mesh without changing historical packages.
3. Resolve the TOML option into the shared collection path and truthful state protocol metadata, preserving default identities and checkpoint compatibility.
4. Test real solver entry velocities, fresh copies, state observations, selection/diagnostics/resampling, validation errors and resume.
5. Run focused and existing regression tests plus a bounded real-solver smoke; document evidence, limitations and the approved contract extension.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implementation uses the existing shared collection path: no new solver-start branches in selection, retries or diagnostics. Added a separately versioned/pinned Van Driest package and state protocol identity; default experiment/checkpoint identities remain unchanged. Historical scripts/baselines.py and TASK-22 inputs are untouched. Focused tests: 47 passed (51.65s). Existing TOML/state/diagnostic/checkpoint/training/evidence/failure/baseline regressions: 271 passed plus 8 subtests (455.54s). Earlier combined test invocations hit outer 120s/300s command limits; the complete 900s-budget rerun passed. Bounded real solver smoke: one training + two performance solves for each actor mode, all six converged with unchanged controls, 14 accepted/0 rejected steps and three sustained intervals each; no learning updates before warmup. Summary retained at docs/task-89/smoke.json.

Additional shared-path regressions passed: 274 tests (162.27s), including scripted success/failure, records, replay, selection, state scaling and new initialization tests. Final strengthened focused rerun: 47 passed (37.76s), including unchanged learned C=.4 for the initial selection solve in both actor modes and rejection of a valid ordered but altered actual-face array. Historical verifier passes; 65 retained files are byte-identical to HEAD. Updated docs/training-toml.md, DECISIONS.md, implementation_guide.md and docs/task-89-initialization.md with option, default, package/source identities, retained convergence/tightening evidence, all commands/results and limits. Full Python/C++ suites and long RL campaigns were not run; no C++ changes or broad learning/convergence claims. Existing unrelated configs/task-48-retry-enabled/ remains untouched.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented optional saved Van Driest velocity initialization for the reviewed Re550 training case, preserving default/legacy starts and identities. Separate pinned package uses unchanged retained TASK-22 evidence; all collection paths keep fresh copies, state observations and truthful metadata. Existing checkpoint/replay compatibility supports same-choice resume and rejects changed starts. Verified with 47 focused tests, 271 existing regressions plus 8 subtests, and a 274-test shared-path regression run (overlapping focused coverage); six bounded real training/performance solves converged with unchanged controls and acceptance. Historical evidence verifier passes and 65 retained files match HEAD. Commands, package identities and limitations are in docs/task-89-initialization.md; bounded results are in docs/task-89/smoke.json. No learning benefit, general convergence or physical-accuracy claim.
<!-- SECTION:FINAL_SUMMARY:END -->
