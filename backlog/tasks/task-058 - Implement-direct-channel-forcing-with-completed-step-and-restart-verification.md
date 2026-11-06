---
id: TASK-058
title: Implement direct channel forcing with completed-step and restart verification
status: To Do
assignee: []
created_date: '2026-11-06 05:08'
labels: []
dependencies: []
references:
  - docs/implement_direct_channel_force.md
  - docs/build-charles.md
  - charles/src/BFM_RL_HC_TEST/channel_force_pi.cu
  - charles/src/BFM_RL_HC_TEST/cti_solver_ig_gpu.cu
  - charles/src/BFM_RL_HC_TEST/dsm_field_output.inc
  - src/channel_sgs/field_dump.py
type: feature
ordinal: 61000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The agreed design in docs/implement_direct_channel_force.md adds an alternative to PI control: enforce the volume-weighted streamwise velocity over a chosen slab after each completed timestep, while applying one uniform velocity increment throughout the channel. This provides an exact discrete mean constraint rather than a PI relaxation towards the target. The baseline ADD_CHANNEL_FORCE remains part of the normal RK advance; the new impulse is separate and must not enter any RK-stage or speculative next-step RHS twice.

Implement in the canonical charles/src/BFM_RL_HC_TEST tree, with project-side tests and checking tools. Initial support is ideal-gas CUDA, one MPI rank and one GPU, for DSM and explicitly built LOCAL_ACTOR. Fresh initialization and ordinary flow restart are required; unsupported configurations must fail clearly. PI and forcing-disabled behavior must remain unchanged, including PI CPU measurements and restart history.

The design document is the detailed contract for inputs, equations, unsupported modes, snapshot/trace observations and evidence. The implementation plan below was researched at the user's explicit request while creating this future task; recheck source locations before implementation. This is planning only: leave To Do and unassigned. No implementation, build, allocation or solver launch is authorized by task creation. Exact verification option names and synchronization details are implementation choices, not unresolved product decisions.

Related completed work: TASK-006.01 supplied CSFD exports; TASK-057 established the canonical local source/build workflow. These are context, not unfinished dependencies. Full-flow trajectory agreement across restart, multi-rank/CPU direct forcing and stage-integrated forcing are outside scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 CHANNEL_FORCE_DIRECT accepts the valueless enable flag and required WALL_NORMAL_AXIS, CENTER, positive WIDTH and REFERENCE_FILE fields, with optional nonnegative integer LOG_INTERVAL defaulting to zero. Missing baseline/fields, unknown or orphan child fields, non-finite/invalid values, legacy FORCING and simultaneous PI/direct activation fail clearly; TAU_P/TAU_I are not accepted direct fields.
- [ ] #2 Enabled direct forcing rejects CPU/non-CUDA, multiple MPI ranks, unsupported SGS models, moving mesh/interfaces, within-run load balancing/repartitioning, spray and coupled solid heat transfer before flow advance. Runtime requests cannot silently change mesh ownership. Existing model/build requirements remain enforced; restrictions do not affect PI or forcing-disabled runs.
- [ ] #3 Profile parsing and shared slab measurement retain PI semantics: first two columns, at least two finite strictly increasing coordinate rows, linear interpolation without extrapolation, inclusive slab boundaries, owned cells only, positive finite selected volumes, nonempty selection and coverage of all selected coordinates. PI CPU/GPU paths, global reductions, inputs and controller/restart behavior remain unchanged.
- [ ] #4 After every completed RK step, DSM and LOCAL_ACTOR each receive exactly one all-owned-cell increment delta_u = reference_mean - predicted_volume_weighted_slab_mean. Density and transverse velocity remain unchanged; rhoE gains rho*(old_ux*delta_u + 0.5*delta_u^2), preserving internal energy/pressure and velocity differences to stated numerical tolerances. Nonzero baseline acceleration is retained; the direct impulse is neither clipped nor added to channel_force_vec/RK RHS.
- [ ] #5 Fresh and restarted runs rebuild slab/reference data from the current mesh and inputs without cached prior-run indices or direct controller history. Neither initial nor loaded restart fields are corrected; the first and each later completed timestep are corrected once. Corrected primary arrays feed neighboring-cell exchange, primitive/derived fields, SGS evaluation, caches, diagnostics, output, checkpoints and completed-step callbacks before use.
- [ ] #6 Non-finite measurements/corrections and nonpositive/non-finite timesteps fail explicitly. Initialization reports slab/reference details. Requested logs report step/time, predicted/reference means, delta_u, baseline/direct acceleration and their sum explicitly as effective timestep-averaged acceleration; interval zero disables periodic logging.
- [ ] #7 Existing CSFD output supports full-stored-precision rhoE without changing its binary format or ordinary checkpoint behavior. Explicit verification opt-in adds primary-only before_correction, after_correction and restart_loaded snapshots plus completed_step metadata, shared mesh mapping, distinct non-overwriting paths, step/time and run-local correction sequence numbers. Timestep snapshots record the timestep actually used; restart_loaded does not claim a completed-step timestep. Intermediate captures never demand stale gradients/model fields.
- [ ] #8 Verification records every correction invocation, including zero corrections, and distinguishes initialization/restart RHS preparation from completed-step next-RHS preparation. Trace checks plus an ordering guard detect missing/duplicate correction calls, including a duplicate whose delta_u is zero. Source/array freshness is audited independently of trace order. Extra snapshots/traces are disabled during ordinary runs; readers accept new valid records while retaining old-output compatibility and malformed-output rejection.
- [ ] #9 tests/test_channel_force_direct.py compiles/runs a standalone C++ fixture exercising actual production profile/selection/calculation/correction routines without Charles or GPU dependencies. Tests cover inclusive bounds, interpolation, invalid profiles/inputs, nonuniform density/volume, varying timestep, exact slab targeting, uniform inside/outside increments, conserved internal energy, momentum/energy changes and zero discrepancy, with explicit precision/scale-appropriate tolerances. PI and disabled behavior have regression coverage.
- [ ] #10 Opt-in real-solver tests and reusable checker verify completed-step and restart behavior for both DSM and LOCAL_ACTOR on one CUDA GPU/rank, including nonzero baseline and evolving density. Independent field checks validate slab means, full-channel increments, energy/momentum, corrected output/checkpoints, untouched restart loads and next-RHS ordering/refresh. Unsupported configurations are explicitly tested for rejection. Restart acceptance compares each run with its own predicted fields, not identical uninterrupted/restarted turbulent trajectories.
- [ ] #11 pyproject.toml registers charles_solver; tests/conftest.py supplies --run-charles and skips solver tests before preparation unless opted in. Collection never launches Charles; ordinary pytest never does so even with resources configured. With opt-in, missing required resources/configuration, solver errors and failed checks fail rather than skip. Fixtures use isolated directories and explicitly configured executable, launcher, mesh/restart and LOCAL_ACTOR resources, preserving shared inputs and never submitting/requesting allocations.
- [ ] #12 docs/direct-channel-force-validation.md records commands, builds/resources, tolerances and actual versus pending results. Completion requires standalone tests and real-solver completed-step/restart evidence for DSM and LOCAL_ACTOR, not equations-only tests. Documentation explains impulse interpretation, potentially large corrections, removed slab-mean fluctuations and integration limitations, and separately assesses timestep sensitivity without treating exact mean enforcement as physical accuracy or assuming original RK order.
<!-- AC:END -->
