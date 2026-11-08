---
id: TASK-064
title: Integrate CMA evaluation into the native solver lifecycle
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-06 08:46'
updated_date: '2026-11-08 18:06'
labels:
  - cma
dependencies:
  - TASK-063
references:
  - native/include/channel_sgs/episode.hpp
  - native/include/channel_sgs/boundary.hpp
  - native/src/live.cpp
  - native/adapter/episodes.inc
  - native/adapter/collection.inc
  - charles/src/BFM_RL_HC_TEST/charles_ig.cu
  - native/include/channel_sgs/solver_collection.inc
  - charles/src/BFM_RL_HC_TEST/cti_solver_ig_gpu.cu
  - charles/src/common/cti_solver_rk.hpp
  - src/channel_sgs/cma_exchange.py
documentation:
  - docs/implement_cma_training.md
  - docs/episodes.md
  - docs/device-returns.md
  - docs/dpg-snapshots.md
  - docs/cma-exchange.md
type: feature
ordinal: 67000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Connect the CMA worker exchange to the canonical CharLES lifecycle while preserving continuous flow and existing RL/precursor behavior. This is the main native/solver integration task: the Python protocol contract is supplied by its dependency, while this task owns the native endpoint, episode ownership, collection, and canonical solver wiring. The approved guide is authoritative. Expected scope: 2–3 agent sessions. Host/native fixtures and build checks belong here; actual solver qualification requires separate approval and is tracked separately.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The canonical solver supports a distinct CMA mode implementing the versioned registration/assignment/activation/summary/wait/stop/error exchange without entering the RL replay or learner-update sequence.
- [ ] #2 A complete validated candidate snapshot is installed and its exact identity acknowledged before flow advances. The candidate remains fixed throughout its warmup and collection window, using the existing inference and snapshot validation contracts.
- [ ] #3 Each newly started environment uses separately configured initial warmup for its first actual evaluation on both fresh launch and resume; this replaces rather than adds ordinary warmup. Environments initially idle still receive initial warmup when first assigned; later evaluations use ordinary warmup.
- [ ] #4 Policy changes preserve continuous flow and current solver installation ordering: collection statistics reset, but flow does not reset and no forced RHS/field refresh is introduced.
- [ ] #5 The all-cell collector excludes warmup and imported initial state, time-averages accepted post-step velocities using fixed DT, and returns the documented volume-weighted bin summary with exact identities, sample count, duration, and step/time endpoints. No critic, replay, tracked-cell training rows, or gradient-update dependency is introduced.
- [ ] #6 Workers with no assignment or exhausted queues wait without advancing flow; generation waiting is explicit, and campaign stop releases waiting workers without an extra step.
- [ ] #7 Native protocol violations, invalid snapshots, lost communication, and solver errors follow strict campaign failure semantics rather than retrying or substituting penalties. Available error context reaches the controller or retained worker logs.
- [ ] #8 Host/native fixtures exercise protocol compatibility, activation/installation ordering, first versus ordinary warmup, repeated candidates on continuous flow, collector resets, summary identities, and wait/stop behavior. Existing RL and precursor modes retain their documented contracts.
- [ ] #9 A separate CMA evaluation owner and documented versioned native worker configuration are implemented and tested; TASK-065 owns configuration generation, effective solver inputs and launching. Canonical solver changes remain thin integration hooks, preserving existing numerical advancement and RL/precursor behavior.
- [ ] #10 Controller assignment preflight and result validation use a documented, conservatively evaluated timing bound for the actual supported compiled RK stage arithmetic, with separate collector-duration validation, exact step/sample/boundary identity checks, and rejection when the bound reaches DT/4. Native fixtures qualify both supported schemes and unsafe cases; no per-step solver bound calculation is introduced.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Relevant host/native fixtures and existing lifecycle/collector/protocol regression tests pass; commands and results are recorded.
- [ ] #2 Canonical build checks are performed where the supported toolchain is available, with any unavailable check clearly recorded for solver qualification; native mode/configuration documentation is updated.
- [ ] #3 No real solver runs are performed without separate explicit approval, and source-level test evidence is not represented as solver or scientific qualification.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Verify isolated worktree/import/build paths (completed).
2. Qualify actual RK coefficients and compiler time arithmetic on debug-gpu; implement conservative controller preflight and separate endpoint/duration checks, with test-first host fixtures.
3. Define strict versioned native configuration and separate CMA evaluation owner; implement bounded exchange and validated snapshot installation.
4. Add thin canonical lifecycle hooks for activation, initial/ordinary warmup, post-step collection, wait/stop/error, preserving RL/precursor behavior.
5. Run host regressions and isolated canonical build checks on debug-gpu; document evidence and remaining separately approved qualification.

Next focused slice: implement and host-test the separate native CMA evaluation owner before transport/canonical wiring. Reuse the real snapshot decoder; enforce validated prepare -> solver installation/reset confirmation -> exact activation acknowledgement -> warmup/collection -> result acknowledgement. Track first actual assignment, exact continuous boundaries and queue/episode identity; prohibit advancement while waiting/stopped/failed. Configuration, bounded TCP framing, collector wiring and canonical hooks remain subsequent slices.

Owner core is implemented and host-verified (41 focused; 523 passed/27 skipped wider). Next: add the strict versioned native worker configuration and bounded persistent exchange, then integrate the existing owner with safe device installation, collector and canonical lifecycle hooks; retain the pending isolated build checks and separately approved TASK-066 run boundary.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Agreed specification from user discussion

Specification update only: implementation, worktree creation, builds and solver runs have not started. No further user-level design decisions remain; coefficient/build verification and concrete field naming are implementation work. Keep task To Do until implementation starts.

### Ownership and solver integration
- Use a small separate CMA evaluation owner, rather than forcing CMA through the existing policy-list/RL/row lifecycle. Reuse snapshot validation, inference, safe installation and all-cell collection helpers where their contracts fit; avoid unrelated RL refactoring.
- Most new behavior belongs in the native library: worker configuration parsing, persistent protocol, assignment/activation state, first versus ordinary warmup, collector reset, summary assembly, wait/stop/error handling.
- Canonical solver changes are thin integration hooks: select/init CMA mode, enter a boundary before stepping, install/wait/stop, report completed steps and post-step velocities, finish summaries, identify the compiled RK scheme, and perform normal early shutdown. Shared solver_collection.inc wiring may be used alongside canonical CharLES source changes.
- Preserve flow equations, RK coefficients, existing time advancement and policy installation ordering. No flow reset, forced RHS/field refresh, critic, replay, tracked-cell training rows or learner updates. Fully validate/allocate before replacement; exact activation identity must be accepted by the controller before any warmup/collection advancement.
- The CMA owner resets collection and captures actual activation/collection boundaries. Completed summaries go directly to CMA, not through training-row completion. Wait blocks before the next step; stop performs normal cleanup without another step. Hitting NSTEPS before controller-directed campaign completion is a failure, not a partial success. Send errors when communication permits; otherwise retain context in worker logs. No retries or penalties.

### Native worker configuration and task boundary
- TASK-064 defines, documents and parses a small versioned machine-facing worker configuration, with hand-written/test-generated fixtures. It is not a second human experiment configuration.
- Specify campaign/segment/worker identity, controller connection/address and timeout settings, trusted deployment/scoring contracts, fixed DT, and required native mode settings. Reject unknown fields, incompatible mode combinations and disagreements with actual solver state/settings. Avoid unnecessary duplicated settings; independently validate any duplicated values.
- TASK-065 generates this configuration from resolved campaign settings, provides expected registrations, generates effective solver inputs/NSTEPS and launches workers. TASK-064 does not implement the launcher or train/resume CLI.

### Agreed timing-bound replacement
- The current docs/cma-exchange.md assumption of one time += DT per completed solver step does not match the canonical solver. Preserve time += RK_WGT_SUM[irk] * dt at each stage. TASK-064 explicitly includes the focused Python validator, protocol documentation and fixture changes needed to replace that assumption; do not silently loosen an epsilon or alter solver arithmetic.
- Source references: cti_solver_ig_gpu.cu stage-time update; cti_solver_charlesCommon.hpp selects the default five-stage scheme or EXPLICIT_RK3; common/cti_solver_rk.hpp defines coefficients. Three-stage increments are [1, -0.5, 0.5] * DT. Negative stage increments are intentional; do not require stage time to increase monotonically.
- For n completed steps starting at recorded binary64 t0 with fixed DT=d, let s be the stage count and a_j the actual stored binary64 stage coefficients. Define exact mathematical S=sum(a_j), A=sum(abs(a_j)), u=2^-53 and gamma(k)=k*u/(1-k*u).
- Under qualified round-to-nearest binary64 arithmetic with no overflow/unsupported underflow, use the conservative solver endpoint bound B_solver=gamma(2*s*n)*(abs(t0)+n*d*A)+n*d*abs(S-1). Against the ordinary binary64 comparison endpoint fl(t0+fl(n*d)), add B_comparison=gamma(2)*(abs(t0)+n*d). Accept only if the absolute endpoint difference is <= B_solver+B_comparison, evaluated conservatively with upward-rounded bounds/comparison arithmetic. Handle n=0 as exact boundary equality if applicable.
- Confirm the actual compiled coefficients and arithmetic/compiler behavior before adopting this formula. Cover permitted contraction or other transformations, or reject unsupported builds; no unrestricted reassociation/fast-math assumptions. Scheme/coefficient identity must agree with independently expected supported values, not arbitrary worker-supplied coefficients. Document and test the final derivation and outward-rounded implementation; any material departure from the agreed contract requires discussion.
- Check activation -> collection start and collection start -> end separately. Validate the reported collection-start timestamp before using it as the next interval origin. Keep exact activation/previous-boundary timestamps and exact step/sample counts. Collector duration retains a separately derived single-DT-addition bound from zero; it must not receive the larger RK allowance.
- Reject bounds >= DT/4, invalid/nonfinite arithmetic and time/DT combinations that cannot advance reliably; never increase tolerances to accept an unsafe case. Completed-step advancement is required even though individual stage increments can be negative.
- Calculate supported scheme constants once. On the controller, preflight each assignment using its known position, DT and window lengths before releasing it; use conservative planning bounds where an eventual boundary is not yet known. On result arrival, calculate/reuse bounds with actual validated interval origins and check duration. The solver records boundaries/counters and does not calculate bounds per step or stage. Bound evaluation is fixed-size arithmetic, not replaying n solver steps, and adds no GPU work, field transfer or synchronization specifically for timing validation.
- Native fixtures execute the actual time-update arithmetic for both schemes over awkward DT values, long windows and large restart times, including reject cases, missing/extra steps and collector duration. Tests qualify implementation arithmetic, not real-flow or scientific behavior; actual solver qualification remains TASK-066 with separate approval.

### Active precursor protection / deferred workspace setup
- Existing precursor runs must remain untouched: do not overwrite their executables, native libraries, inputs, restarts or outputs. Preserve the current in-source solver build behavior.
- Agreed development approach is a separate Git worktree/branch with its own solver objects/executable and native build, checking local configuration and absolute paths so builds cannot target the original checkout. Worktree creation/setup is deferred until after this specification update.
- The existing .venv may be shared read-only; verify imports select the new worktree (for example with PYTHONPATH pointing at its src). Do not install/upgrade/remove dependencies or redirect editable installs in the shared environment while runs are active. Use a separate environment if dependency changes are needed.

Permanent workspace/build guidance added to AGENTS.md and docs/build-charles.md: use cma-development in channel_sgs-cma for remaining CMA work; pass CHANNEL_SGS_ROOT as that checkout and CHANNEL_SGS_BUILD as its own native build directory. These are explicit Makefile inputs, not runtime settings; .channel_sgs_settings only records prior inputs. Keep in-source solver output but isolate all writable build paths, inspect ignored configuration/absolute paths/symlinks, and use the original .venv read-only with verified worktree imports. The numbered build recipe defaults to the original checkout and must be adjusted throughout. At this documentation update the worktree exists, but these new documentation/task changes are in the original checkout and must be carried into the CMA branch before development. No builds, environment changes or solver runs were performed.

Safety checks: confirmed clean cma-development branch in /home/gridsan/hcairney/ALD/channel_sgs-cma. No symlinks, CMakeCache.txt or .channel_sgs_settings present. Shared ../channel_sgs/.venv read with PYTHONDONTWRITEBYTECODE=1 and PYTHONPATH=$PWD/src; channel_sgs and cma_exchange imports resolve to this worktree. No dependency/environment modifications. Build commands will explicitly select this checkout and build/native-cma; real solver execution remains prohibited.

Timing slice implemented (task remains In Progress; no acceptance criteria claimed complete). Added src/channel_sgs/cma_timing.py with exact-rational conservative RK bound evaluation, one outward conversion, exact endpoint-difference comparison, fixed-size preflight for separate warmup/collection intervals and separate zero-origin collector-duration bound. Canonical coefficients are independently stored as binary64 hex values for stb53/rk3. EvaluationChecks now requires independently expected rk_scheme in registration, preflights before active assignment release, validates collection start before using it as the end interval origin, and retains exact counts/boundaries. Added native/tests/cma_timing.cpp using the actual canonical RK header/time expression, with binary64/rounding/evaluation-method checks and rejection of unrestricted host fast math. This is a host-only arithmetic fixture, not the solver.

Test evidence on debug-gpu d-7-5-2, CPU-only allocations: 6192768 baseline 18 passed and intentional red 9 missing-module failures; 6192769 pinned CUDA12.9 nvcc/GCC fixture and disassembly (mulsd/addsd); 6192777 focused final 101 passed in 15.86s; 6192786 wider CMA/returns/reporting/live/native lifecycle regressions 482 passed, 27 skipped in 156.88s. Skips are opt-in device collector fixtures. An earlier wider command timed out at the harness output-forwarding layer; its Slurm test step completed exit0 but count evidence was lost; its idle allocation 6192773 was explicitly released, and the wider suite rerun with node-direct logging. Reproduction commands and limitations are in docs/cma-exchange.md; local logs under build/task064/. No GPU request, real solver execution, original-checkout build, dependency change, or active precursor modification.

Remaining work: strict versioned native worker configuration; separate CMA evaluation owner and bounded framing/session implementation; fully validated snapshot install plus activation acceptance; thin canonical mode, warmup/post-step collector/wait/stop/error hooks; actual compiled scheme/coefficient/runtime-setting verification; isolated native/canonical build checks. No native integration or canonical-executable qualification is claimed yet. TASK-065 launcher remains out of scope. No design clarification was needed for the timing slice.

Native owner core slice implemented; task remains In Progress with no acceptance criteria claimed complete. Added native/include/channel_sgs/cma_evaluation.hpp (cma::Evaluation), a separate CPU-only owner using the real snapshot decoder, closed assignment/identity checks, exact generation/queue/episode ordering, initial-versus-ordinary warmup, validated prepare -> actual boundary/hash installation confirmation -> exact activation acknowledgement gating, consecutive completed-step bookkeeping, post-step collection eligibility and exact summary boundaries, result acknowledgement/wait/stop, and permanent failure/NSTEPS-exhaustion semantics. No rows/replay/learner or per-step timing-bound dependency. Solver/device installation and collector reset/sampling are explicit caller responsibilities, not implemented or qualified by this core. Native result boundaries are cross-checked with the independent Python exchange validator. docs/cma-exchange.md documents the interface, evidence and limitations.

Tests on debug-gpu d-7-5-1, CPU-only: 6193719 intentional missing-header red; 6193737 23 passed/1 failed exposed floating-point identity counter acceptance (fixed for both receipt types); 6193753 3 failed exposed absent actual installation boundary/hash confirmation (fixed); 6193754 final owner fixtures 41 passed in 14.72s; 6193758 final wider suite 523 passed/27 skipped in 173.19s, including both pinned-nvcc timing schemes. Skips are opt-in device collector executable tests. Earlier wider run 6193743 (before final installation-confirmation change) 510 passed/37 skipped without the ten opt-in pinned timing fixtures; superseded by final run. Logs under build/task064/owner-*.log; reproduction uses the documented wider timing command, whose CMA glob now includes owner fixtures. Shared .venv stayed read-only and imports were verified to this worktree. Initial srun forwarding failures ran no tests; explicitly released the remaining idle allocation 6193702 and used batch jobs with direct logs. No GPU requests, real solver runs, native-library/canonical-executable rebuilds, original-checkout artifacts or active precursor modifications.

Remaining: strict versioned native worker configuration and actual solver-setting verification; bounded framing/TCP session with communication/error handling; fully allocated device installation/collector reset and sample wiring; thin canonical mode/boundary/wait/stop hooks; isolated native/canonical builds. No design clarification was needed for this owner-core slice; TASK-065 launcher remains out of scope.
<!-- SECTION:NOTES:END -->
