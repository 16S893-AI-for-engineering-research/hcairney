---
id: TASK-064
title: Integrate CMA evaluation into the native solver lifecycle
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-06 08:46'
updated_date: '2026-11-08 19:20'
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
  - native/include/channel_sgs/cma_configuration.hpp
  - native/include/channel_sgs/cma_connection.hpp
  - native/include/channel_sgs/cma_session.hpp
  - native/include/channel_sgs/cma_worker.hpp
  - native/include/channel_sgs/cma_device.hpp
  - native/include/channel_sgs/cma_collection.hpp
documentation:
  - docs/implement_cma_training.md
  - docs/episodes.md
  - docs/device-returns.md
  - docs/dpg-snapshots.md
  - docs/cma-exchange.md
  - docs/cma-native-worker.md
type: feature
ordinal: 67000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Connect the CMA worker exchange to the canonical CharLES lifecycle while preserving continuous flow and existing RL/precursor behavior. This task owns the native endpoint, episode ownership, collection, and canonical solver wiring; the approved guide is authoritative. Stage A points 1–3 are implemented and STOPPED for mandatory user review: conservative timing validation, separate evaluation owner, strict native configuration and actual-setting verification interface, persistent controller session, concrete device-policy installation and all-cell collector/summary integration. Final wider host regression: 707 passed, 28 skipped; the concrete CUDA fixture compiled and linked but was NOT executed. Host fixtures and compilation do not establish device, solver or scientific qualification. Solver CMA mode is still not usable: Stage B owns strict native/C bridge and thin canonical lifecycle/mode hooks, independent actual solver/build-setting suppliers, and final native/canonical build checks, all requiring explicit approval after review. Keep TASK-064 In Progress. Real solver runs require separate explicit approval and remain tracked separately.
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
## Completed foundation
- Isolated cma-development worktree/import/build safety checks.
- Conservative controller RK timing preflight/result validation and host arithmetic fixtures for both supported schemes.
- Separate native evaluation owner core with full snapshot decoding, activation gating, first/ordinary warmup bookkeeping, continuous boundaries and wait/stop/failure checks. Owner-core-slice regression: 523 passed, 27 skipped; this is not solver qualification.

## Stage A — implemented; STOPPED FOR USER REVIEW
1. Native worker configuration: define, document and strictly parse the versioned machine-facing configuration; validate identities, controller address/timeouts, trusted deployment/scoring contracts, fixed DT and evaluation lengths. Reject unknown fields, incompatible modes and disagreements with supplied actual solver settings. Define/test the setting-verification interface, including the supported compiled RK scheme; wiring actual values from the canonical solver belongs to Stage B. TASK-065 still owns configuration generation and launching.
2. Persistent controller connection: implement the native registration/assignment/activation/result/wait/stop/error exchange against the existing Python protocol. Enforce bounded messages, checksums, strict JSON and deadlines; lost communication or protocol errors fail the campaign without retries or penalties and retain useful diagnostics. Add real native-to-Python protocol fixtures.
3. Snapshot installation and collection: connect the owner to existing native device-policy allocation/installation and all-cell collector helpers. Validate and allocate fully before replacement; confirm the exact installed identity before advancement. Reset collection without resetting flow or forcing prepared-calculation refresh; collect accepted post-step velocities only after warmup, reduce the source values and assemble/send exact summaries. Add native installation/collector/session integration fixtures and relevant regressions; distinguish host-only evidence from any opt-in device checks and explicitly report unavailable checks. No canonical solver lifecycle/mode wiring in this stage.

MANDATORY REVIEW GATE: after points 1–3 and their relevant checks/documentation, stop and report implemented behavior, commands/results, limitations and remaining work. Keep TASK-064 In Progress. Do not proceed to Stage B, canonical lifecycle/mode changes or final canonical build checks without explicit user approval. If Stage A cannot be completed in one session, record the unfinished portions and stop; do not bypass the review gate to chase the original session estimate. Ask before proceeding whenever a requirement or material design choice is unclear.

## Stage B — only after explicit review approval
4. Canonical solver integration: add distinct CMA mode selection and thin startup/boundary/install/wait/post-step/result/error/normal-shutdown hooks. Supply and independently verify actual solver settings and compiled RK identity/arithmetic assumptions. Preserve existing numerical advancement and installation ordering, keep RL/precursor behavior unchanged, and do not enter replay/learner paths. Controller stop must prevent another step; premature NSTEPS exhaustion is failure.
5. Final integration and build checks: qualify the combined native/canonical wiring with relevant fixtures and regressions; perform isolated native-library and canonical solver builds on the supported toolchain with explicit development checkout/build paths; document evidence and remaining limitations. Verify acceptance criteria only against actual evidence.

## Boundaries applying to both stages
- Use channel_sgs-cma on cma-development and its own writable build paths; leave the original checkout and active precursors untouched. Shared .venv stays read-only with verified worktree imports. Read docs/build-charles.md before builds.
- No real solver runs without separate explicit approval. Actual solver qualification is TASK-066; launcher/train-resume work is TASK-065. Neither is brought into scope by this split.
- The two-stage split is a work/review boundary, not a guarantee that Stage A fits a single session. Native fixtures do not establish real-flow or scientific qualification.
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

User-requested review boundary: the next fresh session should implement the first three numbered remaining-work items (1 native worker configuration, 2 persistent controller connection, 3 snapshot installation and collection), run relevant checks and document evidence, then STOP for user review. This explicitly includes native installation/collector wiring in Stage A; canonical solver integration (point 4) and final canonical build checks (point 5) remain Stage B and require explicit approval after review. The current implementation plan replaces the older sequential/append-only plan so the stopping point is unambiguous. No implementation, builds or runs were performed for this planning update.

Stage A continuation started. Existing three-point Stage A plan remains authoritative. First slice: strict native worker configuration with independent actual-setting verification, then persistent protocol and installation/collector wiring if completed in this session. Mandatory review gate retained; no Stage B or solver runs authorized.

Stage A partial continuation: implemented points 1–2; point 3 is NOT complete and Stage B was not started. Task remains In Progress, with no acceptance criteria or DoD items newly checked.

Added cma_configuration.hpp and shared cma_json.hpp: closed version-1 machine worker schema; bounded strict JSON; campaign/segment/worker IDs; numeric IPv4/IPv6 controller endpoint and bounded positive timeouts; complete validated deployment/scoring contracts; fixed DT and first/ordinary/collection step lengths. SolverSettings has fail-closed defaults and requires independent actual mode, timestep, restart position, deployment/scoring and supported compiled RK/arithmetic facts before registration or connection. Actual coefficient bits must match the independently expected rk3/stb53 constants. Canonical suppliers of these actual values remain Stage B. TASK-065 still owns configuration generation/launching.

Added cma_connection.hpp and cma_session.hpp: persistent nonblocking TCP framing compatible with Python v1, pre-allocation ceilings, SHA256, strict JSON, monotonic non-extending transfer deadlines, and explicit idle waiting. Session connects the real separate owner to registration/assignment/activation/result/receipt/wait/stop/error flow. Only exact installation identity plus accepted activation opens advancement; stop is checked before the next begin; failures permanently close the gate, retain escaped diagnostics and attempt bounded error delivery without retries/penalties. External device/solver errors must call session.fail. Controller stop reason is logged and retained; callers must distinguish failed stop from success. Native-to-Python fixtures use the real Python wire/controller and snapshot decoder across candidates/generations, terminal faults, waits and stop phases.

IMPORTANT unfinished Stage A point 3: Session currently accepts caller-provided actual installation confirmations and bin summaries. It does NOT allocate/replace a device policy, reset/sample a real collector, reduce all-cell sources or assemble validated collector summaries. These responsibilities must still be connected to existing native policy/collector helpers, with installation/collector/session fixtures, before Stage A is complete. Existing host session tests use synthetic time endpoints and independent Python bin summaries; they are not device installation/collector evidence. Do not bypass point 3 or proceed to canonical hooks/build checks.

Evidence on debug-gpu d-7-5-1, CPU-only allocations: intentional missing-header red jobs 6193811/6193817/6193819; initial configuration+owner job 6193815: 118 passed. Connection job 6193818: 40 passed/1 failed exposed invalid-UTF-8 diagnostic serialization in the fixture; corrected fixture escaping and ensured production session sanitizes diagnostics. Job 6193820: 42 passed. Session fault job 6193823: 13 passed. Final focused job 6193850: 192 passed in 65.16s. Final wider job 6193851: 674 passed/27 skipped in 222.92s, including both pinned-nvcc RK timing schemes. All skips are unavailable opt-in device collector executable checks. Earlier wider 6193848 (662 passed/27 skipped) is superseded. Exact commands, schema/interface details, limitations and job evidence are in docs/cma-native-worker.md, linked from docs/cma-exchange.md; logs under build/task064/*-*.log with matching .err.

Safety: cma-development worktree; inspected symlinks/local build configuration; shared .venv read-only with worktree imports verified; host fixtures compiled into node-local scratch. No GPU request/execution, real solver run, native-library/canonical-executable rebuild, canonical lifecycle/mode edit, dependency change or original-checkout/active-precursor modification. No material clarification was needed for implemented points 1–2. Stopping with Stage A unfinished as permitted by its session boundary; next continuation must finish point 3 and then stop for the mandatory Stage A review. Stage B still requires explicit approval.

Stage A point 3 continuation: retain the existing approved plan and review gate. Implement a native worker joining Session to concrete Evaluator/Collector ownership, with complete candidate allocation before replacement and stream retirement before destruction; independently check single-rank all-cell setup against prepared scoring inputs, assemble summaries from collected sources, and route external failures through Session. Add host orchestration/source-validation fixtures plus an opt-in concrete device fixture; run CPU-only regressions and compile device-facing fixture where the supported toolchain is available. No canonical lifecycle edits, final canonical builds or real solver runs.

Stage A point 3 implementation is in place: CollectionPlan independently validates complete single-rank ownership/actual geometry and frozen static source sums; Worker joins the real Session to a concrete Device using existing Evaluator/Collector, with full candidate allocation before replacement, stream retirement, collector-only reset, accepted post-warmup sampling, real source-summary construction, exact activation/result gating and terminal device-error delivery. No canonical hooks or Stage B work. Focused job 6193910: 95 passed/1 unavailable device execution check. Concrete fixture final compile/link job 6193923: success with pinned CUDA 12.9.41, strict flags, sm_70; NOT executed. Wider job 6193922: 706 passed/1 failed/28 skipped, an unchanged live cleanup test raced /proc disappearance after successful process cleanup. Leaving that unrelated test unchanged and rerunning its file plus the full wider command before the Stage A handoff. Earlier wider 6193901 was 707 passed/28 skipped. Details/logs in docs/cma-native-worker.md and build/task064.

Stage A COMPLETE at its implementation/review boundary; STOPPED FOR USER REVIEW. Points 1–3 are implemented, including concrete device-policy allocation/replacement and all-cell collection orchestration (not merely caller-supplied installation hashes/bin summaries). Native code lives in cma_collection.hpp, cma_worker.hpp, cma_device.hpp and src/cma_device.cpp; existing Evaluator and Collector are reused, with BinSources moved to a CUDA-free shared header. Complete candidate allocation/upload precedes replacement; old stream work retires before destruction; collector-only reset completes before exact activation acknowledgement; accepted post-warmup fields alone are sampled; validated complete-population sources produce real duration/count/hash summaries. The approved one-rank-per-environment restriction is enforced; local owned sources are global, with no averaging of rank errors. Inference/device/collector failures close the session gate and report bounded diagnostics without retry/penalty. No flow reset or activation-time field/RHS refresh.

Final evidence: job 6193910 focused collection/worker/session/owner checks 95 passed/1 skipped (77.31s); job 6193923 compiled and linked the concrete device fixture with pinned CUDA 12.9.41, GCC, sm_70 and strict arithmetic flags, NOT executed; job 6193949 final wider regressions 707 passed/28 skipped (262.56s), including both pinned-nvcc RK timing schemes. The skips are 27 existing collector device execution checks and 1 new concrete CMA device execution check. Host device-boundary stand-ins establish ordering/error handling, not CUDA arithmetic or installation. Earlier run 6193922 had 706 passed/1 failed/28 skipped due to the unchanged live cleanup test racing disappearance of /proc/<pid>/stat between checking and reading. Left that unrelated test unchanged; its file rerun 6193950 passed all 10 tests, followed by the successful full rerun. Two earlier focused runs exposed scheduling sensitivity in existing 0.1s stop/wait fixtures; test-only handoff budget is now 1s and explicit idle wait 1.2s, retaining the wait-beyond-timeout assertion. No production deadline or numerical tolerance changed. Initial red/fixture/compile failures, exact commands, limitations and all job evidence are documented in docs/cma-native-worker.md; logs under build/task064/collection-*.{log,err} and device-compile*.{log,err}.

Safety/review gate: cma-development worktree, local/symlink configuration inspected, read-only shared .venv with development imports verified, host builds in node-local scratch and isolated device fixture output under this worktree. No GPU requested or executed, no real solver run, no final native-library/canonical build, no canonical lifecycle/mode/solver_collection hook edit, no dependency change, no original-checkout or active precursor modification. No acceptance criteria/DoD newly checked; task remains In Progress. Stage B, TASK-065 launching and TASK-066 solver qualification were not started. Stage B requires explicit user approval; actual solver runs require separate approval. No unresolved Stage A design clarification remains.
<!-- SECTION:NOTES:END -->
