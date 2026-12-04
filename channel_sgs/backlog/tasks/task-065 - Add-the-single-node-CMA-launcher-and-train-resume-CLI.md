---
id: TASK-065
title: Add the single-node CMA launcher and train-resume CLI
status: Done
assignee:
  - '@pi'
created_date: '2026-11-06 08:46'
updated_date: '2026-11-09 01:08'
labels:
  - cma
dependencies:
  - TASK-062
  - TASK-063
  - TASK-064
references:
  - src/channel_sgs/cli.py
  - src/channel_sgs/precursor.py
  - src/channel_sgs/live_run.py
  - src/channel_sgs/gpu_guard.py
documentation:
  - docs/implement_cma_training.md
  - docs/precursor.md
  - docs/task027-pressure-history-gap.md
type: feature
ordinal: 68000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Assemble the CMA components into usable fresh/resumed campaigns inside one shared single-node Slurm allocation. This task owns the thin launcher, CLI, and end-to-end assembly rather than a second worker-supervisor layer or changes to the RL launcher. Multiple independent environments on one GPU are explicitly in scope, as are multiple GPUs on one node. Keep placement/launch separate from training so future remote launch does not require redesigning CMA; actual multi-node launch/qualification is deferred. The approved guide is authoritative. Expected scope: 2–3 agent sessions using substitute solver processes, not real GPU runs.

For TXE1, the controller may invoke a separate pinned mpirun -np 1 command per worker, following the successful host-only probe and existing precursor convention. This still means independent single-rank environments, not one multi-rank simulation or a second Python worker supervisor. Launch the next worker only after the previous worker's registration has been received and validated. Keep this local launch mechanism separate from training so later Slurm node placement can wrap the same per-worker MPI command; the exact multi-node launch/termination recipe remains deferred and unqualified.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 cma-train CONFIG and cma-resume RUN CONFIG connect validated/resolved configuration, generation controller, records/checkpoints, exchange, and worker startup. Validation precedes launch, and the generation-zero/completed-generation publication barriers are honored.
- [x] #2 One Python controller launches independent single-rank solver processes directly inside the shared allocation. Explicit worker ID -> node -> assigned GPU placement supports distinct devices and repeated device assignments without population rounding or silently launching one multi-rank simulation.
- [x] #3 Each environment has a unique working directory, log, temporary paths, and connection identity. Scheduler device assignments are preserved; numerical device IDs are not assumed to be physical NVIDIA indices.
- [x] #4 Configurable bind/advertised address and port are used for network-capable communication. Project/input/retained-output shared paths are supported without requiring controller access to node-local files; the generation loop contains no localhost, local GPU numbering, or local process-inspection assumptions. Unsupported remote placements fail clearly rather than launching locally.
- [x] #5 Fresh and resumed workers start from configured ordinary mesh/flow restart pairs with a common restart or explicit per-worker overrides. Resume records a new segment, retains previous output, restores optimizer state, discards partial-generation scores, and applies initial warmup to each newly started environment.
- [x] #6 Completion, interruption, child exit, connection loss, invalid results, and checkpoint failure invoke owned-process cleanup and preserve useful completed/partial evidence. Unrelated processes are never terminated; there are no automatic retries, replacement workers, or failure penalties.
- [x] #7 The launcher introduces no idle-GPU checks, memory polling/reservations, resource monitors, watchdog wrappers, hardware auto-selection, MPS management, or performance-based scheduling. Existing RL launcher safeguards remain unchanged.
- [x] #8 Substitute solver process tests cover complete fresh/resumed campaigns, multiple workers on distinct and shared assigned GPUs, uneven populations, process/directory isolation, startup and early-exit failures, cancellation, waiting-worker stop, and cleanup without real GPU use.
- [x] #9 Retained campaign output includes resolved settings, worker logs, candidate snapshots/vectors, assignments, validated summaries/scores, generation statistics, checkpoints, and distinct mean/best-observed exports. Ordinary diagnostics stay optional; full-field dumps and per-candidate flow restarts are not mandatory.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 CLI/launcher end-to-end substitute-process tests and relevant existing CLI/launcher regressions pass with commands/results recorded.
- [x] #2 User documentation includes fresh/resume commands, explicit shared-GPU placement examples, shared-filesystem assumptions, trusted-checkpoint warning, optimizer-only resume limits, and the boundary between supported single-node execution and deferred multi-node support.
- [x] #3 No real solver execution or production experiment configuration is claimed as authorized by this implementation task.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
## Scope and evidence

Implement the single-node CLI/launcher assembly only, using the decisions and investigation recorded above. Dependencies TASK-062/063/064 are complete. Existing probes establish that inherited direct MPI startup failed in job 6195274 and separate pinned mpirun -np 1 jobs worked in job 6195287, including assignment-string inheritance and targeted cancellation. They do not qualify CUDA, actual GPU sharing, CharLES flow or multi-node execution.

This plan supersedes historical notes saying no implementation plan exists. Recording the plan does not execute it.

### 1. Align the approved guide as the first implementation step
- Update docs/implement_cma_training.md before writing launch behavior: direct ownership means one Python controller owning a separate command/process group per independent solver; explicitly allow the TXE1 precursor-style pinned mpirun -np 1 SOLVER command. Prohibit combining environments into one multi-rank simulation or introducing a second Python supervisor.
- Document sequential startup gated on each worker's received and validated CMA registration, not socket connection, log output or fixed sleeps. All workers wait without flow advancement until expected registrations and publication requirements are satisfied.
- Explain the narrow /cti_shm startup-overlap mitigation and its unrelated-job limitation; leave CharLES unchanged. Preserve single-node allocation requirements, no monitoring/retries, optimizer-only resume, separate TASK-066 approval, and deferred multi-node qualification.
- State the future boundary: Slurm node placement/termination can wrap the same per-worker MPI command later; candidate scheduling, scores, TCP exchange and checkpoints remain independent of launch locality. Do not add remote launching now.

### 2. Establish a small assembly boundary and substitute-process fixtures
- Add small readable CMA-specific preparation/assembly and local launch helpers (proposed modules cma_run.py, cma_launch.py and a solver-input helper only if needed for clarity). Reuse cma_config, cma_actor, cma_storage, cma_controller, cma_server and device_returns rather than duplicate them.
- Keep placement, environment construction and owned-process handles separate from generation logic. Do not wrap or refactor the RL/precursor resource supervisors.
- Build executable substitute solver and MPI-launcher fixtures that read generated worker files and implement the real persistent TCP sequence with real candidate snapshots and controlled valid summaries. Provide controlled early exits, delayed/invalid registration, disconnects, invalid results and waiting behavior. Test seams must not introduce a public bypass of allocation validation.
- Add focused tests with each implementation slice, using deterministic readiness/barrier signals rather than timing guesses.

### 3. Finish read-only validation before worker launch
- Extend/reuse prepare_cma_config to validate the supported solver command/input form and actual canonical source-field types, and produce the data needed for native worker/deployment/collector files. Preserve generic snapshot/config foundation contracts where possible; canonical launch checks can be narrower.
- For real launches require an existing single-node Slurm allocation and establish the actual local node from consistent allocation/hostname evidence; allow documented local short/FQDN aliases and reject uncertain or remote placements. Do not require optional Slurm variables that were absent from retained captures.
- Resolve every explicit worker device against inherited scheduler visibility. Define and document numeric visible-ordinal mapping into the inherited list, preserve actual selected UUID/device tokens, permit repeated assignments, and reject missing/out-of-allocation/ambiguous settings. Never infer NVIDIA physical indices, query GPU state, choose hardware automatically or round population size.
- Accept a direct executable or a narrowly supported one-rank MPI command form, including the pinned TXE1 mpirun -np 1 form; reject multi-rank/multi-application, remote-placement or managed-input-bypass arguments. Keep later arguments literal rather than guess path meanings. Validate and hash the actual solver executable as well as its launcher; hashing only command[0]=mpirun is insufficient.
- Resolve configured advertised hostnames to a usable numeric address with a matching listener family; reject wildcard advertised endpoints and ambiguous/incompatible selections. Retain configured and effective endpoints. Map startup/boundary settings to native connect/frame limits in (0,86400]; evaluation timeout remains a separate controller setting.
- Validate all workers, scientific inputs, contracts, remaining step budgets, paths and command arguments before the first Popen. Invalid preparation must launch zero workers.

### 4. Generate narrowly managed effective solver inputs and isolated files
- Preserve the human input text unchanged. Parse the supported literal directive structure with case normalization, comments, continuations and NAME=value handling, while retaining ordinary arithmetic DEFINE expressions and physical/numerical settings. Reject includes, conditional/dynamic managed settings and ambiguous substitutions rather than emulate the complete CharLES parser.
- Replace only CMA-owned restart selection, absolute NSTEPS, SGS_MODEL/LOCAL_CMA and required one-rank RUN_SERIAL settings. Retain fixed DT agreement. Reject RL/precursor/training settings, alternative initialization and stopping directives, including actual RUNTIME/SIMTIME. Do not require the human input to predict NSTEPS.
- Resolve supported scientific file references (including forcing-reference profiles) against the original input directory; retain content identities and enforce them on resume. Do not treat changed referenced content as compatible merely because the human input text stayed unchanged. Reject unsupported/ambiguous file-reference forms.
- Preserve permitted ordinary diagnostic directives and worker-relative output names. Check confinement, native path limits, duplicate/colliding names and collisions with generated files; create required directories. Keep full-field dumps and final/per-candidate flow restarts optional, never automatically enabled.
- Create segments/<unique-id>/workers/<worker>/ exclusively, with original/effective input, worker JSON, deployment JSON, prepared collector JSON, required hashes and solver.log. Use the supported batched_dense execution selector for the initial canonical path and document it; do not add experiment defaults.
- Set each child cwd explicitly to its worker directory. Give every worker a unique temporary directory; use short temporary paths where required by MPI socket limits and retain their identities. Keep retained evidence on shared storage; temporary-file access must not become a generation-controller requirement.

### 5. Assemble fresh campaigns and optimizer-only resume
- Add channel-sgs cma-train CONFIG and cma-resume RUN CONFIG to cli.py with lazy CMA imports, existing JSON/text reporting conventions, and clear configuration/failure/interruption exit behavior. Keep unrelated commands usable without optional CMA dependencies.
- Fresh execution requires a non-existing campaign directory; use CampaignStore.create/start_segment and automatically generated safe unique segment IDs. Retain resolved settings and generated inputs before worker startup.
- Resume treats RUN as the existing campaign and requires resolved campaign.directory to match. Obtain the committed generation count before preparing remaining budgets, then verify it agrees with fully validated restored state. Add a narrow read-only storage inspection entry point if needed rather than duplicate checkpoint internals or weaken validation.
- Call trusted storage loading internally without adding a user trust flag; document the executable-checkpoint warning. Retain existing version/integrity/scientific compatibility checks, including the added actual-executable and supported-input dependency identities. If stored evidence is insufficient for required validation, fail clearly rather than silently accept it.
- Restore the optimizer and assignment RNG only, start new workers from common/per-worker ordinary mesh/flow restart pairs, apply initial warmup again, and never merge old partial-generation scores or overwrite earlier evidence. Allow the established runtime changes and budget extension without changing population/distribution.
- Construct CMAController only through the CMAServer owner-thread factory, passing the real summary validator, store publisher/recorder and restored state. Preserve packed candidate/vector/snapshot evidence, assignments, validated summaries/scores, statistics and distinct mean/best-observed exports using existing storage.

### 6. Add explicit publication/registration startup gates
- Add minimal thread-safe server notifications for successful initial controller readiness and each validated expected-worker registration. Set registration notification only after owner-thread validation; do not expose mutable owner state for launch-thread polling. Failure/cancellation must wake startup waits.
- Distinguish listener binding from successful generation-zero publication/controller preparation. Require the appropriate initial committed boundary/readiness before launching workers; on resume use the restored completed boundary without republishing/reapplying it. Preserve the existing completed-generation publication-before-next-ask/assignment barriers.
- Start one owned local command/process group, wait for that worker's validated registration, and only then start the next. Check child exit and server failure while waiting. Use the single configured campaign startup deadline for the complete sequence; do not reset it per worker, add fixed sleeps or silently extend it.
- Continue servicing earlier waiting connections. Do not release assignments until all expected workers are registered. Once started, workers persist across candidates/generations; no replacement or per-generation launches.

### 7. Unify completion, failure and interruption cleanup
- Keep basic owned-child exit checks in the normal launcher loop, not a resource monitor or watchdog service. Unexpected exit (including code zero before intended campaign stop), server failure, invalid result, disconnection, timeout, storage failure and user interruption all stop the campaign.
- Use one bounded cleanup path: protocol stop, bounded graceful exit wait, terminate remaining owned launcher groups, bounded wait, then force-stop remaining owned groups. Reap handles, close logs and clean only exclusively owned temporary paths. Never signal all users of a GPU or inspect/kill unrelated jobs.
- Respect server owner_done: bounded socket close does not prove synchronous publication has ended. Do not dispose of resources still used by the storage owner or report successful completion while storage outcome remains unresolved. Test blocked/failing publication without introducing an unbounded shutdown wait.
- Retain useful completed and partial records/logs, plus a segment outcome record identifying completion/failure/interruption and reason. Do not mask the original failure with a secondary cleanup/reporting error. No automatic retries, penalties or replacement workers.

### 8. Verify end-to-end behavior without GPUs or real solvers
- New focused tests (proposed test_cma_run.py/test_cma_launcher.py and input-generation tests) cover actual CLI dispatch, lazy imports, valid generation-zero/multi-generation campaigns, fresh/resume segments, restart overrides, changed worker count/placement, initial versus ordinary warmup, total-target budget extension, partial-generation discard and committed-boundary recovery.
- Exercise one worker, distinct/shared assigned GPUs, uneven population and more workers than candidates. Verify every worker process/directory/log/tmp/identity is distinct; idle/waiting workers do not advance or receive incorrect warmup.
- Prove startup ordering by withholding or invalidating a registration and checking that later workers never start; test initial publication failure/blocked startup, exit before registration and deadline expiry. Merely connecting must not satisfy the gate.
- Test generated files/hashes/step limits, supported relative scientific inputs/outputs, modified referenced content, actual solver identity changes behind an unchanged MPI launcher, unsafe paths, conflicting/conditional settings, invalid endpoints/timeouts, nonlocal placement and out-of-allocation devices. Assert zero worker launches for validation failures.
- Exercise real subprocess/TCP completion, early exit during evaluation, disconnect, malformed/nonfinite/misassigned results, waiting-worker stop, cancellation during startup/evaluation/publication, checkpoint failure, bounded terminate/kill fallback, and cleanup of substitute launcher/child trees without affecting sentinel processes. Preserve evidence after failure.
- Reuse existing CMA controller/storage/protocol tests for seeded queues, exact vectors, duplicate results and atomic recovery; extend only where assembly introduces a new boundary. Use substitute MPI-launcher processes for routine tests; no real GPU/CharLES dependency or repeat allocation probe is required.

### 9. Run regressions, finish user documentation and record evidence
- Run the focused new tests plus relevant existing cma_config/actor/controller/storage/exchange/TCP/protocol/integration/timing tests and affected CLI, live-run, precursor and gpu-guard regressions. Include existing host-native CMA/input wiring tests where supported; keep actual device/solver execution opt-ins disabled. Run a broader CPU regression if the available CPU test allocation permits.
- Follow README CPU-test environment guidance and worktree safety. Use the shared original .venv read-only only after verifying imports select this worktree; do not alter dependencies/installations. Do not compile solver/native libraries for this task unless a separately justified need is reviewed. CPU tests may use an ordinary CPU-only Slurm allocation under project guidance; no further GPU probe or solver allocation is implied.
- Record exact commands, environment, passed/failed/skipped counts and retained logs. Identify pre-existing unrelated failures honestly; do not alter active-run inputs/outputs to make tests pass. Existing probe evidence remains retained and is not relabeled as solver qualification.
- Update examples/cma-run.toml, relevant CMA configuration/exchange/storage docs, README and user launch instructions as needed. Include fresh/resume commands, a minimal single-node submit-script example, distinct/shared-GPU placement and numeric-token rules, managed-input/path rules, startup deadline sequencing, optional diagnostics, shared-filesystem assumptions, trusted checkpoint warning, optimizer-only limits and deferred multi-node boundary.
- Before checking acceptance criteria or finalizing TASK-065, read the finalization guide and map each criterion/Definition of Done item to objective evidence. No real CharLES run, production experiment choice, performance claim, CUDA sharing qualification or multi-node implementation is authorized by this plan.

## Five-stage session roadmap (user-approved)

Use these stage numbers when starting a session, for example: "Implement TASK-065 Stage 2." This roadmap groups the detailed plan sections 1–9 above; it does not replace their requirements or broaden scope. The working estimate is five focused agent sessions (plausible range four to six), superseding the earlier 2–3-session estimate in the description. A stage is a handoff boundary, not a guarantee that it fits one session.

### Stage 1 — Design alignment, validation, and effective inputs
- Cover detailed plan sections 1, the preparation/fixture foundations of 2, and sections 3–4.
- First align the authoritative guide with the approved one-rank MPI launch and registration-gated startup decisions.
- Implement readable preparation/input helpers, allocation/node/device/command/endpoint validation, scientific dependency identities, managed solver inputs, and isolated generated files.
- Establish substitute solver/MPI fixtures and focused tests. Invalid preparation must launch zero workers.
- Handoff: record implemented interfaces, supported input/command forms, tests and results, and any remaining preparation gaps.

### Stage 2 — Worker launch, startup gates, and cleanup
- Cover detailed plan section 6, the launch/placement parts of 2, and the core cleanup path in 7.
- Implement owned per-worker command/process groups, explicit placement and scheduler device preservation, separate directories/logs/temporary paths, and sequential startup gated on validated registration.
- Honor initial publication readiness, the single campaign startup deadline, and waiting-worker behavior.
- Add bounded protocol-stop/terminate/kill cleanup with focused subprocess tests, including owned child trees and unrelated-process protection.
- Handoff: record launcher/server interfaces, cleanup guarantees, test evidence, and any unresolved failure paths.

### Stage 3 — Fresh/resumed campaign assembly and CLI
- Cover detailed plan section 5 and complete the normal-path assembly using the foundations from Stages 1–2.
- Add lazy CLI dispatch, fresh campaign creation, trusted optimizer-only resume, unique segments, committed-boundary budget preparation, real summary validation, storage recording, and segment outcome reporting.
- Demonstrate complete fresh and resumed campaigns through actual CLI/substitute-process/TCP tests, including shared/distinct devices, uneven populations, and worker isolation.
- Handoff: record working commands, retained evidence layout, resume behavior, and test results.

### Stage 4 — Failure and recovery verification
- Complete detailed plan sections 7–8 and close integration gaps exposed by end-to-end tests.
- Exercise startup ordering and deadline failures, child exits, disconnects, invalid results, interruption, waiting-worker stop, checkpoint failure, and cancellation during publication.
- Verify partial-generation discard, committed-boundary recovery, bounded cleanup, retained evidence, and preservation of the original failure.
- Handoff: record the failure/recovery coverage, exact test results, fixes, and remaining regression/documentation work.

### Stage 5 — Regressions, documentation, and acceptance evidence
- Cover detailed plan section 9.
- Run focused and relevant existing CPU regressions; fix in-scope integration issues and record exact commands, environment, results, skips, and retained logs.
- Finish fresh/resume instructions, submit-script and shared-GPU examples, supported input/path/device rules, shared-filesystem assumptions, checkpoint trust warning, optimizer-only limits, and the single-node boundary.
- Read the finalization guide before checking acceptance criteria or Definition of Done; map each item to objective evidence and finalize only when supported.

### Session handoff and scope rules
- At each stage end, append concise progress notes identifying completed work, exact test commands/results, blockers, and the next stage or unfinished portion. Do not claim a stage complete without its evidence.
- Start later sessions by reading the task, the requested stage, and previous handoff notes; inspect current code rather than assuming the earlier proposed interfaces were implemented unchanged.
- Investigation and host-only launch probes are already complete; do not repeat them as routine stage work.
- Use substitute processes only for implementation verification. No real solver runs, new GPU probes, production experiment choices, or multi-node implementation are authorized. TASK-066 remains separate.

### Stage 2 execution plan
1. Add immutable/thread-safe initial-readiness and per-worker validated-registration notifications to CMAServer, sharing its original startup deadline and waking waits on failure/cancellation. Preserve all-worker assignment and owner_done barriers.
2. Add a small local owned-worker launcher using Stage 1 manifests, actual inherited allocation revalidation, explicit cwd/log/TMPDIR/device environments and independent process groups. Start sequentially only after readiness and validated registration; check all owned children during startup/evaluation.
3. Use one bounded protocol-stop/grace/terminate/kill/reap cleanup path, retaining logs and protecting storage resources while owner_done is unresolved. Expose cleanup outcome for Stage 3 assembly without adding CLI/store assembly yet.
4. Add deterministic CPU subprocess/TCP tests for readiness, registration ordering, waiting workers, deadlines, early exits, cancellation, blocked/failing publication and owned-tree cleanup with an unrelated sentinel. Run focused tests and relevant CMA regressions in a CPU-only Slurm allocation, retain exact commands/results and append a Stage 2 handoff.

### Stage 3 execution plan
1. Add read-only committed-boundary inspection and keep large collector assembly payloads out of retained checkpoint preparation. Preserve full trusted resume validation.
2. Assemble fresh/resumed stores, unique segments, owner-thread controllers, real summary checks, generated workers and bounded launch cleanup. Record completion/failure/interruption outcomes without masking original errors or releasing unresolved owner resources.
3. Add lazy cma-train/cma-resume CLI dispatch and focused actual CLI/subprocess/TCP tests for fresh/resume, budget extension, changed placement/count/restarts, warmup and evidence.
4. Run focused CPU tests and relevant regressions in a CPU-only allocation, retain commands/logs, document interfaces and append a Stage 3 handoff. Leave full failure permutations and final acceptance to Stages 4–5.

### Stage 4 execution plan
1. Extend actual campaign/CLI failure tests for registration ordering/deadlines, early/evaluation exits, disconnects, invalid results, interruption and waiting-worker stop, reusing owned-tree cleanup coverage.
2. Exercise partial-generation failure after a committed boundary and verify resumed candidate vectors, full reevaluation, initial warmup and immutable earlier evidence against an uninterrupted reference. Inject real checkpoint filesystem failures and cancellation during later publication, checking bounded return and deferred owner cleanup.
3. Test secondary cleanup/outcome faults preserve the original failure; fix only integration gaps demonstrated by tests.
4. Run focused and relevant CPU regressions in a CPU-only Slurm allocation with read-only shared Python environment and development imports; retain exact commands/logs/results and append Stage 4 handoff. Leave full documentation and overall acceptance to Stage 5.

### Stage 5 execution plan
1. Review current documentation, examples and CPU/host-native test requirements; correct stale foundation-only wording and add an explicitly non-production single-node submit template with shared/distinct visible-device placement and resume instructions.
2. Run the full CPU suite in a CPU-only Slurm allocation with supported host C++ headers, opt-in solver/CUDA execution disabled, read-only shared Python environment and verified development imports. Retain scripts, commands, logs, skips and accounting; investigate any failures before changing scope.
3. Read the finalization guide, map every acceptance/DoD item to retained test/documentation evidence, and finalize TASK-065 only where supported. Preserve TASK-066 as the separately approved real-run boundary.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Agreed clarifications from user discussion

These decisions clarify the existing approved scope; they are not an implementation plan. This update records the discussion only. Investigation, planning, and implementation follow separately.

### Allocation, placement, and future multi-node support
- Production execution requires an existing single-node Slurm allocation. Launch one independent single-rank solver process per worker directly on that node; reject placements on other nodes before launching anything. Substitute-process tests need no real GPU use.
- A submit script requests resources and invokes the CMA command. Future multi-node resource requests alone will not distribute child processes: a later launcher will need Slurm-supported job steps (for example, srun) to start/stop workers on their assigned nodes. This is not SSH or a new supervisor service, and multi-node implementation/qualification remains deferred.
- Keep worker ID -> node -> assigned device placement and process launch/termination separate from candidate scheduling, scoring, and optimizer state. Later Slurm job-step launch should not require redesigning the generation controller.
- Preserve scheduler device restrictions. Device-token translation belongs to the launcher, including any later remote job-step environment; do not assume numeric tokens are physical NVIDIA indices or mean the same thing in every process environment.

### Human solver input and worker isolation
- Preserve the original human solver input unchanged. Generate an effective copy by replacing only explicitly CMA-owned fields: resolved worker mesh/flow restart selection, managed NSTEPS, and required CMA/local-actor directives. Retain permitted physical/numerical settings and optional ordinary diagnostics; reject conflicting modes, initialization, and stopping directives rather than silently reinterpret them.
- Place the effective input in the worker directory and explicitly launch with that directory as cwd. Relative diagnostic outputs may resolve to subdirectories within that worker directory. Create required supported output directories; reject or explicitly handle absolute/escaping output paths so workers cannot overwrite one another.
- Keep path handling narrow: resolve supported input-file references, and reject unsupported includes or ambiguous references rather than build a general solver-input rewriting system. Exact supported directives require investigation.

### Communication
- Keep configurable bind address, advertised address, and port. Human configuration may supply a hostname or numeric IP; resolve and validate before worker launch, write a numeric IP into native worker configuration, and retain the configured hostname and selected endpoint. Reject wildcard advertised addresses and incompatible or ambiguous address selections. Do not bake loopback assumptions into training.
- Map existing startup/boundary settings to native connection/frame limits and validate native limits before launching. No additional user decision or new timeout setting is currently required.

### Shutdown and campaign conventions
- Use one bounded cleanup path for completion, failure, and interruption: protocol stop, bounded exit wait, termination of owned children, bounded wait, then forced termination of remaining owned children. Never terminate unrelated processes; retain logs and partial evidence.
- Automatically generate readable unique segment IDs and create directories exclusively. Fresh campaign output must not already exist.
- For cma-resume RUN CONFIG, RUN identifies the existing campaign and the resolved campaign.directory in CONFIG must match it. Read the committed generation count before preparing remaining worker step budgets.
- Do not require an explicit checkpoint trust flag. Clearly document that resume loads executable serialization and only trusted campaigns may be resumed; the CLI supplies the storage API trust acknowledgement internally.
- Keep separate worker directories under segments/<segment>/workers/<worker>/, containing effective input, worker configuration, logs, temporary paths, and required generated native inputs. Retain a small segment outcome record distinguishing completion, failure, and interruption with its reason.

### Next steps: investigation before the implementation plan
- No further user decisions are currently needed. First perform a focused read-only investigation of existing Slurm scripts/retained allocation environments, CUDA_VISIBLE_DEVICES/device-token handling, local-node identification, and exact solver-input/path rules. This is not a broad scheduler audit.
- Use findings to write the detailed implementation plan in this task; do not write that plan around unverified scheduler assumptions. If existing evidence is insufficient, describe the smallest allocation-only check and seek approval before running it.
- Investigation and implementation are not performed by this notes update. No real solver execution or production experiment settings are authorized; TASK-066 remains the separately approved real-run qualification boundary.

## Focused investigation findings (before implementation planning)

Read-only inspection completed on cma-development. Sources included development code/configuration/docs and existing evidence read from the original checkout; no original files were changed. No jobs, solvers, CUDA queries/contexts, builds, or tests were run. No implementation plan has been added.

### Established scheduler/device facts
- Existing scripts/slurm-live-minimal-txe1.sh and scripts/txe1-environment.sh preserve scheduler CUDA_VISIBLE_DEVICES and start one Python host task using srun --mpi=none. Historical live/precursor solver commands then use pinned OpenMPI mpirun -np 1. These are evidence for current RL/precursor operation, not an approved CMA launch recipe.
- Original-checkout artifacts/task046/gpu-raw-assignment.json and gpu-allocation.txt record job 6144950 on d-7-5-2 with SLURM_JOB_GPUS=1, a full GPU UUID in CUDA_VISIBLE_DEVICES, and exactly one node/task. docs/task046-slurm-precursor.md records that this UUID had NVIDIA index 0. Other retained raw assignment files show the same UUID-style visibility and optional/absent SLURM_STEP_GPUS. Numeric scheduler resource IDs therefore cannot establish physical device indices.
- src/channel_sgs/gpu_guard.py is deliberately unsuitable for CMA reuse: it requires one GPU, rejects list/numeric visibility, queries nvidia-smi, and includes resource/idle policies. Keep it and existing RL behavior unchanged. CMA needs allocation-metadata/device-list handling without those checks.
- Retained evidence inspected here covers one GPU, not multi-GPU visibility or concurrent direct solver children. Explicit UUID membership in inherited visibility is unambiguous; numeric configuration labels need a documented/tested mapping to inherited visibility, not blind replacement of CUDA_VISIBLE_DEVICES with a physical index. No hardware auto-selection or physical-index query is warranted.
- Retained node identity fields include SLURM_JOB_NUM_NODES, SLURM_NNODES, SLURM_JOB_NODELIST, SLURM_NODELIST and SLURM_TOPOLOGY_ADDR. Do not require SLURMD_NODENAME: it is absent from the complete task046 environment capture. Compare one-node allocation identity with the actual local host, rejecting uncertain/remote placements. Future job-step device/node translation belongs entirely to launching.

### Newly identified launch/isolation risks
- docs/direct-channel-force-validation.md, section Build and first approved attempt, records job 6178302 failing in MPI_Init under direct Slurm MPI startup because Slurm PMIx v5 differs from pinned OpenMPI ext3x support. The subsequent approved srun --mpi=none ... mpirun -np 1 EXECUTABLE launch reached flow steps. This does not prove that directly executed singleton solvers fail; it does mean direct independent MPI startup under the intended controller environment is not yet established.
- charles/src/common/core/cti_init_core.cpp calls MPI initialization before parsing the solver input. RUN_SERIAL is only the explicit one-rank run opt-in, not a way to avoid MPI initialization. Inherited PMI/PMIx/OpenMPI launcher variables must not accidentally join independent workers to the controller task environment. Do not silently change the approved direct-process CMA design to mpirun wrappers.
- Concrete source-level isolation problem: charles/src/common/cti_mpi.cpp defines SHM_NAME as /cti_shm and unconditionally unlinks/creates/uses/unlinks it during initMpi, even for one-rank jobs (lines 503-617). Concurrent independent jobs in the same shared-memory namespace can remove one another's startup object or hit the error path. Separate cwd/TMPDIR values do not isolate POSIX shm names. Later CTI_Mmap paths bypass shared memory for a one-rank communicator, but that does not remove the startup race. This is a static risk finding, not an observed concurrent runtime failure.
- Resolving that shared-memory race may require a small native single-rank startup correction or a separately tracked prerequisite; that scope needs agreement before changes outside the thin Python launcher. No workaround, startup serialization, global cleanup, or native change was implemented.

### Solver-input and output findings
- Canonical main reads charles_ig.in from cwd by default. The real parser also accepts -i and --DIRECTIVE command-line injection (charles/src/common/core/cti_param_core.cpp:68-178); launch argument validation must prevent bypassing the generated managed input.
- Native input parsing supports DEFINE substitutions, case normalization, NAME=value syntax, continuations, INCLUDE, IFDEF/FOR and runtime WHEN blocks. Existing configurations use arithmetic DEFINE expressions, NAME=... and continued CONDITIONAL_PROBE directives. A narrow CMA parser must preserve ordinary physics expressions while rejecting hidden/conditional managed-directive injection, not merely scan uppercase whitespace-split lines.
- NSTEPS is an absolute endpoint. Actual additional solver stops include RUNTIME and SIMTIME (cti_solver_charlesCommon.cpp:1331-1360, 2163-2190); checking only STOP_TIME/NSTIME/NTIME is insufficient. RUN_SERIAL must be present/managed to avoid the solver's one-rank check-only exit.
- WRITE_FORCE and CONDITIONAL_PROBE use cwd-relative NAME paths and create their parent directories. Relative paths such as forces/force_all and cprobes_ig/uvwp can be retained per worker. Validate confinement, native filename limits and generated-file collisions; do not force the precursor launcher's output rewrites or final restart writer onto CMA.
- Solver input can contain additional scientific file dependencies, e.g. CHANNEL_FORCE_DIRECT.REFERENCE_FILE and CHANNEL_FORCE_PI.REFERENCE_FILE. Resolve supported relative input paths against the human input directory, not the new worker cwd; reject unsupported/ambiguous path forms. Existing CMA preparation hashes the human input text but not those extra referenced file contents, so supported dependencies also need retained identities/resume compatibility coverage.
- Current precursor templates include COLLECTION_DIAGNOSTIC/INSTANTANEOUS_DIAGNOSTIC, and RL templates include managed INCLUDE files; they are not directly reusable CMA input templates. Native CMA explicitly rejects those diagnostics and RL/precursor modes. Ordinary force/profile/error outputs remain optional.

### Existing integration interfaces and small compatibility gaps
- cma_config.prepare_cma_config already checks actor, restart pairs, mapping/reference, literal fixed DT, hashes and restart-aware step budgets, without launching. It retains scoring contracts but not the full prepared collector payload; device_returns.prepare_collection provides the latter for generated native input.
- Native LOCAL_CMA requires worker JSON/hash, independent deployment JSON, prepared collector JSON/hash, and execution selector. Canonical source types are float32 gradient/rho/mu_lam (and filtered_gradient for pi10), float64 cell_volume; the all-float64 illustrative example is not a launchable canonical configuration and should fail before worker launch.
- Native controller addresses must be numeric IPv4/IPv6; native connect/frame limits are in (0,86400] seconds. Human schema currently accepts hostnames and positive timeouts without that ceiling. Launcher preparation must bridge these constraints and choose matching listener/advertised address families.
- CMAServer already provides TCP transport, owner-thread controller construction, stop/failure events, fail(), and bounded close(). Its start() starts the owner asynchronously; it does not itself report completed initial checkpoint publication. Retain the existing publication barrier rather than mistake listener readiness for a committed generation-zero boundary. owner_done also matters because bounded close can return while synchronous storage work remains active.
- CampaignStore already supports exclusive segments, trusted optimizer restoration and partial-evidence retention. Resume preparation must use the committed completed-generation count before calculating remaining budgets. No exact flow recovery or partial-score reuse is needed.

### Remaining evidence gaps / approval boundary
- No broad scheduler audit is necessary. The main operational gaps are the actual multi-GPU visibility list and independent MPI child startup in the exact intended host environment. A minimal follow-up, if approved, would capture batch/host/child allocation metadata in one short single-node two-GPU allocation, with no solver or CUDA work, and run a tiny host-only MPI rank/size probe in concurrent owned children. That requires separately approved resources; it was not submitted. An MPI-only allocation check would not by itself exercise the CharLES-specific /cti_shm race.
- A minimal host-only reproduction of the CharLES shared-memory startup sequence can test the identified race separately without a real solver; any actual correction or build must follow worktree/build safety and agreed task scope.
- These findings are reported for review before writing the implementation plan. No new production settings, retry behavior, multi-node implementation, or real solver authorization is implied.

## Agreed startup decision after investigation review

This decision supersedes the earlier suggestion that TASK-065 needs a native shared-memory startup correction or a separate prerequisite for that correction. Leave CharLES source unchanged for this issue.

- Launch workers sequentially at the start of each fresh campaign or resumed segment. After launching a worker, explicitly wait until the controller has received and validated that specific worker's registration before starting the next worker. Merely accepting a socket, receiving unvalidated registration bytes, sleeping for a fixed interval, or seeing a log message is not sufficient.
- Validated CMA registration occurs after CharLES MPI/shared-memory initialization, so it provides the startup completion milestone. Add a small thread-safe Python-side notification/access point for accepted per-worker registration; keep MPI/node/process assumptions out of the generation controller.
- Earlier workers wait without advancing flow. Release evaluations only after all expected workers have registered and the existing publication requirements are satisfied. Account for the full sequential startup in the configured campaign startup deadline; do not silently extend deadlines or introduce a delay-based workaround.
- Worker exit, invalid registration, or startup deadline expiry fails the campaign and invokes bounded owned-process cleanup. No retries or replacement workers.
- Workers remain alive across candidates/generations. This sequential launch cost occurs once per segment, not once per candidate or generation.

### Clarified shared-memory limitation
- /cti_shm is temporary MPI startup scratch, not intentionally shared flow/policy/collector state. In charles/src/common/cti_mpi.cpp it is removed and closed before startup completes.
- Rechecked every CTI_Mmap/CTI_Mmap_rw overload in charles/src/common/Mmap_Munmap.hpp: for a one-rank node-local communicator they use private new[] allocations instead of /cti_shm. Thus independent single-rank workers do not continually contend for that named object after initialization. Multi-rank helpers can reuse the name, but multi-rank workers are outside this task's scope.
- Previous successful concurrent single-rank runs are consistent with a brief startup-overlap risk, not evidence of a general inability to run alongside one another. No concurrent failure or failure frequency has been measured.
- Registration-gated startup avoids this overlap among workers owned by this campaign. An unrelated CharLES startup in the same shared-memory namespace could still overlap; document this narrow existing limitation rather than claim universal isolation. No exclusive-node requirement, global shared-memory cleanup, or native modification is introduced.

### Hold point before allocation check
- The user approved the startup decision above and requested that it be recorded, then reported back before performing the proposed allocation check. No allocation check, probe build/execution, solver run, or implementation is authorized by this notes update.
- The proposed check remains a short single-node, two-GPU allocation (suggested bounds discussed: four CPUs, 8 GiB RAM, five minutes), recording batch/host/child assignment metadata and using host-only independent MPI rank/size probes, with no CUDA calls or CharLES execution. Do not submit or perform it until the user explicitly releases this hold point.
- No implementation plan has been added.

## Allocation-check authorization and bounded checklist

The user has explicitly released the allocation-check hold point. Perform one single-node allocation in default_group/debug-gpu with two Volta GPUs, four CPUs, 8 GiB RAM, five-minute ceiling and no requeue. Capture batch/host/child allocation and MPI metadata; compile only a tiny host-only probe against pinned OpenMPI; directly launch three independent probe processes with distinct cwd/TMPDIR and device tokens [first, second, first]. Verify each has MPI rank 0/size 1 and independent reduction/finalization, with a bounded readiness/release phase to establish overlapping lifetimes. Disable MPI GPU support and use host TCP/self transports; do not call CUDA or run CharLES. Preserve exact scripts, hashes, logs and outcomes in the development checkout. No automatic retries or mpirun fallback; stop and report failures. This is an investigation checklist, not the deferred TASK-065 implementation plan.

## Approved allocation check: job 6195274

The user explicitly authorized this check after approving sequential validated-registration worker startup. One submission ran in default_group/debug-gpu on d-7-1-2: one node/task, four CPUs, 8 GiB RAM, two Volta GPUs, five-minute ceiling, no requeue. Accounting reports FAILED, exit 1:0, elapsed 00:00:01; allocation released. No retry or mpirun fallback was attempted.

- GPU metadata established: batch and srun --mpi=none Python host both inherited the same two-entry CUDA_VISIBLE_DEVICES UUID list, with SLURM_JOB_GPUS=0,1 and SLURM_GPUS_ON_NODE=2. The host step additionally supplied SLURM_STEP_GPUS=0,1. Local hostname d-7-1-2 and FQDN d-7-1-2.supercloud.mit.edu agreed with the allocated node. No physical NVIDIA indices were queried or inferred.
- Three independent host-only MPI probe children were started directly with device strings [first UUID, second UUID, first UUID], distinct process sessions/cwd, and short per-worker TMPDIR paths. This tested supplied process environments, not actual GPU access or shared-GPU computation.
- The pinned OpenMPI 4.1.8 probe compiled successfully. MPI CUDA support was disabled and ob1/self,tcp transports selected; no CUDA calls, GPU queries, CharLES execution, native-library/solver builds, shared-environment changes or original-checkout writes occurred.
- Direct MPI startup FAILED: worker 0 exited code 1 in MPI_Init with OPAL ERROR Unreachable in ext3x_client.c:111 and the diagnostic that the application appeared directly launched by srun but OpenMPI lacked the required Slurm PMI support. No probe reached initialized/readiness state. The host stopped its other two owned probe process groups (exit -15); no retries, replacements or environment-filtering experiments were performed.
- This rules out direct child startup with this unfiltered inherited host-step environment as a working recipe. It does not rule out explicitly isolated singleton MPI startup or establish behavior outside this host environment. The probe did not contain CharLES /cti_shm code: the failure is separate from the startup race and does not change the no-CharLES-change, registration-gated sequential launch decision.
- Exact scripts, source/executable hashes, batch/host/child environments, logs, accounting, result and detailed findings are retained under artifacts/task065-allocation-20261108/ in the development checkout (findings.md). All four recorded source/executable hash checks passed. Evidence was about 113 KiB before the findings report.
- Stop point: report the failure before another allocation or fallback. A further approved host-only check could test explicit singleton MPI environment isolation, or a separately reviewed design decision could allow one-rank MPI launchers per worker. Neither is authorized/executed by this result. No implementation plan has been added; TASK-065 remains In Progress.

## Approved per-worker mpirun probe follow-up

The user explicitly authorized a bounded host-only follow-up after pointing to the existing precursor mpirun -np 1 command. One new allocation will use the same bounds as job 6195274: default_group/debug-gpu, one node, two Volta GPUs, four CPUs, 8 GiB RAM, five-minute ceiling, no requeue. Start separate pinned OpenMPI mpirun -np 1 invocations from the Python host, with scheduler UUID assignments [first, second, first], separate cwd/TMPDIR and sequential validated probe readiness. Keep all three alive together; verify actual rank/size/reduction/device strings. Start one additional owned cancellation probe, stop only its launcher group, verify its rank exits while the other three stay alive, then release/finalize the other three normally. These are synthetic probe readiness checks, not CMA registration or solver qualification. Disable MPI CUDA support and use host-only transports. Preserve earlier failed evidence; no solver/native builds, CUDA work, environment stripping, automatic retries, or implementation plan. Report results before implementation.

## Per-worker mpirun probe result: job 6195287

PASSED. One approved follow-up allocation ran on d-7-5-1 in default_group/debug-gpu with one node/task, four CPUs, 8 GiB RAM, two Volta GPUs, five-minute ceiling and no requeue. Accounting: COMPLETED, exit 0:0, elapsed 00:00:04; allocation released. No automatic retry or alternate launch experiment.

- Python host ran under srun --mpi=none. Each worker was a separate Popen invocation of /usr/local/pkg/openmpi/4.1.8/bin/mpirun -np 1 PROBE, with its own cwd, short node-local TMPDIR, process session and assigned scheduler-visible UUID. Slurm/MPI variables were not stripped.
- Started three normal jobs sequentially, explicitly validating each synthetic readiness record before launching the next. All three were simultaneously initialized/alive with rank 0, size 1 and independent reduction result 17. Inside-rank records confirmed local hostname, separate TMPDIR and device strings [first UUID, second UUID, first UUID]. Batch/host preserved the same two-UUID scheduler visibility list. This verifies environment inheritance, not actual GPU access/sharing.
- While those three waited, started a fourth cancellation probe. SIGTERM to only that owned launcher process group stopped its MPI rank; launcher exit 1 was expected for cancellation. The other three jobs stayed alive and subsequently all confirmed MPI_Finalize, launcher exit zero and no still-executing rank. No forced-kill fallback was needed for the targeted cancellation.
- This provides positive evidence for independent precursor-style single-rank MPI launches in a shared allocation. The earlier direct-child failure was on d-7-1-2, while this success was on d-7-5-1, so do not call it a controlled same-node A/B comparison or universal MPI qualification.
- No CharLES execution/source changes, solver/native-library builds, CUDA calls, GPU queries, dependency changes or original-checkout writes occurred. MPI CUDA support was disabled and host-only transports selected. Probe readiness is not CMA registration; /cti_shm was not exercised. The agreed actual-worker validated-registration launch gate remains unchanged.
- Detailed report and exact commands/source/hashes/metadata/logs/results/accounting: artifacts/task065-mpirun-20261108/findings.md and neighboring evidence. All four source/executable hashes verified; evidence was about 161 KiB before the report. Earlier failed evidence was preserved unchanged.
- Report back before implementation. The result supports one pinned mpirun -np 1 per independent worker, not one multi-rank simulation or a second Python worker supervisor. Clarify this in the authoritative design/task wording before implementing. No detailed implementation plan has been added; TASK-065 remains In Progress.

## Agreed launch interpretation and future multi-node compatibility

Following the successful per-worker MPI probe and user review, record the following interpretation for TASK-065. This supersedes earlier notes treating all mpirun wrappers as outside the direct-launch scope; it does not authorize a worker supervisor or multi-rank environment.

- The single-node controller directly owns one command/process group per worker. On TXE1 that command may be the pinned /usr/local/pkg/openmpi/4.1.8/bin/mpirun -np 1 SOLVER, as in the existing precursor configuration. Every invocation represents a separate single-rank solver with its own flow, cwd, temporary paths, log, assigned device and connection identity. Never combine the workers into one mpirun -np WORKER_COUNT simulation. Preserve bounded cleanup of the owned launcher and its solver child.
- Keep the explicit sequential startup gate: launch a worker, wait for its received and validated CMA registration, then launch the next worker. Earlier workers wait without advancing flow until all expected registrations and publication requirements are satisfied. Do not substitute fixed sleeps or probe-only readiness for actual validated CMA registration. Leave CharLES source unchanged for /cti_shm.
- The successful evidence is job 6195287 on d-7-5-1: three concurrent independent rank-0/size-1 jobs, distinct and repeated GPU UUID environment assignments, separate TMPDIR, normal MPI finalization, and targeted launcher cancellation that stopped its rank while other jobs survived. See artifacts/task065-mpirun-20261108/findings.md. This is host-only single-node launch evidence, not CUDA/GPU-sharing/flow qualification.
- Future multi-node operation can preserve one controller and one mpirun -np 1 per independent worker. The additional launch layer must arrange execution on each explicit assigned node using cluster-supported Slurm job steps, preserve that step's GPU restrictions, and stop owned remote work through its Slurm step. A multi-node resource request alone does not place ordinary child processes. Do not assume the local MPI command automatically stays on an intended remote node without placement validation.
- Confine local/remote process startup, node/device translation and termination to launch/placement code. Candidate scheduling, TCP exchange, scoring, optimizer state and checkpoint logic should not depend on local process inspection, local GPU numbering or controller reads of node-local files. Retain shared project/input/output paths and configurable reachable controller addresses.
- Exact Slurm job-step flags, concurrent step resource sharing, MPI node confinement, GPU assignment inheritance, remote cancellation and inter-node controller reachability remain later implementation/qualification work. The generic Slurm-step -> one-rank-MPI-command arrangement is a compatible extension boundary, not a tested multi-node recipe. No SSH workaround, remote launch service, multi-node code or new allocation is included now.
- A future multi-node implementation can initially retain global sequential registration-gated startup. Parallel startup across different nodes with sequencing within each node is only a possible later improvement, not a TASK-065 requirement or a decision to implement now.
- Reflect this agreed single-rank MPI launch interpretation in docs/implement_cma_training.md before implementation, resolving its direct-launch wording without broadening operational scope. This request updates the task only: no implementation plan, production setting, solver run or further probe is added. TASK-065 remains In Progress.

Stage 1 started: implementing the approved preparation/input scope only on cma-development. First aligned docs/implement_cma_training.md with separate one-rank MPI commands, validated-registration startup, publication/deadline requirements, /cti_shm limitation and deferred Slurm placement. No solver/native build or GPU execution authorized.

## Stage 1 handoff — complete for documented supported forms

Aligned docs/implement_cma_training.md before launch preparation changes. Added cma_launch.py (read-only allocation/local-node/visible-ordinal device/command/endpoint checks), cma_solver_input.py (literal input handling, managed fields, confined optional outputs, forcing-profile dependencies), and cma_run.py. Interfaces: prepare_cma_run(CONFIG, completed_generations=0) returns canonical prepared data; worker_file_payloads(prepared, segment_id, segment_directory) validates/renders all files in memory; write_worker_files(...) exclusively materializes workers under an already-owned store segment and returns cwd/placement/command/owned-short-tmp manifests. Neither preparation nor materialization launches workers. Generic cma_config retains snapshot precision flexibility, now returns full collectors/input preparation; canonical run preparation enforces float32 fields/float64 volumes and batched_dense. Human bytes including CRLF are preserved. Actual solver behind mpirun and referenced scientific content now participate in retained identities/resume science checks. Supported forms and limits: docs/cma-preparation.md.

Executable substitutes tests/fixtures/cma_solver.py and tests/fixtures/mpirun read generated inputs and exercise real persistent TCP, snapshots, valid summaries, invalid registration/results; early-exit, FIFO registration gate and disconnect controls are ready for Stage 2. Initial fixture integration exposed two failures from pending WAIT frames; fixed fixture receive handling, then all final checks passed.

Final verification command: sbatch artifacts/task065-stage1/cpu-tests.sh tests/test_cma_run.py tests/test_cma_solver_input.py tests/test_cma_launch.py tests/test_cma_config.py tests/test_cma_integration.py tests/test_cma_storage.py tests/test_cma_actor.py tests/test_cma_controller.py tests/test_cma_exchange.py tests/test_cma_tcp.py tests/test_cma_protocol.py tests/test_cma_timing.py. CPU-only job 6195375: 292 passed, 10 skipped in 24.92 s, exit 0. Skips are opt-in CUDA timing-compiler fixtures. git diff --check passed. Shared ../channel_sgs/.venv used read-only, Python 3.12.3 with PYTHONPATH selecting this development checkout; two CPUs/4 GiB/no GPU resource requests. Full commands, intermediate results (including the two corrected fixture failures), logs and allocation accounting: artifacts/task065-stage1/findings.md and adjacent files. No solver/native-library build, real MPI/GPU/CharLES execution, production choices, dependency changes or original-checkout writes.

Next: Stage 2 owns actual process groups/environments, initial-publication readiness and validated per-worker registration notifications/gates, the single startup deadline and bounded cleanup. Stage 3 owns store/CLI assembly; avoid repeatedly embedding full prepared collector assembly payloads in compact checkpoints while retaining generated collector JSON/hashes. No preparation blocker or unresolved user decision identified. TASK-065 remains In Progress; no overall acceptance/DoD items checked and no later stage implemented.

## Stage 2 handoff — implemented and CPU-verified

Added CMAServer.wait_initial_ready(timeout), wait_worker_registered(worker, timeout), shared startup_deadline and bounded close(timeout=...). Notifications report owner-thread publication/preparation and validated registration only; failure wakes waits. Added LocalWorkers(server, manifests).run(cancel=event), with actual inherited allocation/device, generated-input and executable-hash preflight before any Popen; explicit cwd/log/TMPDIR/selected scheduler CUDA token; separate owned sessions/groups; sequential validated-registration startup and child-exit checks. write_worker_files manifests now include command_sha256. No generation logic, RL/precursor supervisor, CLI or store ownership was moved into launching.

One bounded protocol-stop/grace/TERM/KILL/reap/log-close path handles completion/failure/cancellation/KeyboardInterrupt, including a surviving solver after its launcher exits. Cleanup preserves original failures, verifies temporary path filesystem identity and never signals unrelated sessions; deferred cleanup does not re-signal completed groups. cleanup_report exposes owner_done/errors. If synchronous publication is unresolved, no success is reported and temporary/store resources must remain alive until server.owner_done; cleanup() can then release deferred paths. Detached descendants deliberately escaping an owned process group remain outside this local group mechanism. docs/cma-preparation.md documents interfaces/limits.

Tests added: tests/test_cma_startup.py and tests/test_cma_launcher.py; executable substitutes extended with evaluation gates, code-zero evaluation exit, stubborn child trees and launcher-leader exit controls. Real subprocess/TCP tests cover one/shared/distinct devices, uneven and idle-worker populations, registration ordering, invalid/withheld registration, single startup deadline, exits/disconnects/invalid results, publication failure, blocked-publication bounded cancellation/deferred cleanup, evaluation cancellation, KeyboardInterrupt, zero-launch preflight failures, secondary cleanup errors, force-kill tree cleanup and unrelated sentinel protection.

Final exact command: sbatch --wait artifacts/task065-stage2/cpu-tests.sh tests/test_cma_startup.py tests/test_cma_launcher.py tests/test_cma_run.py tests/test_cma_launch.py tests/test_cma_solver_input.py tests/test_cma_config.py tests/test_cma_actor.py tests/test_cma_controller.py tests/test_cma_storage.py tests/test_cma_exchange.py tests/test_cma_tcp.py tests/test_cma_protocol.py tests/test_cma_integration.py tests/test_cma_timing.py tests/test_live_run.py tests/test_precursor.py tests/test_gpu_guard.py. CPU-only job 6195561: 462 passed, 10 skipped in 43.69 s, exit 0; skips are existing opt-in CUDA timing compiler fixtures. git diff --check passed. Python 3.12.3/shared ../channel_sgs/.venv read-only, PYTHONPATH verified development imports, two CPUs/4 GiB/no GPU request. Exact commands, expected initial red tests, intermediate green checks, full logs and accounting retained in artifacts/task065-stage2/findings.md and adjacent files. No real MPI/GPU/CharLES execution, solver/native-library builds, dependency changes, original-checkout writes or new allocation probes.

Next: Stage 3 fresh/resume campaign and lazy CLI assembly, real storage publisher/recorder, trusted optimizer-only restoration and segment outcomes. Preserve owner_done storage ownership and regenerate manifests per segment. Stage 4 still owns complete CLI failure/recovery permutations and later-publication cancellation; Stage 5 broad regressions/docs/acceptance evidence. No Stage 2 blocker or unresolved user decision identified. TASK-065 remains In Progress; no overall acceptance/DoD criteria checked.

## Stage 3 handoff — fresh/resumed campaigns and CLI implemented

Added lazy cma-train CONFIG / cma-resume RUN CONFIG dispatch to cma_run.launch_cma(config_path, run=None, cancel=None). Fresh output must not exist; resume RUN must match resolved campaign.directory. Unique UTC/random segments retain all prior evidence. CampaignStore.committed_generations reads the manifest without unpickling for remaining-budget preparation; trusted resume still verifies the full checkpoint/evidence/science/optimizer and assembly checks the restored count. CLI acknowledges pickle trust internally, documented without a new flag. Owner-thread controller construction uses real summary validation and the store publisher/recorder. Full collector arrays remain in generated worker collector.json, not repeated in checkpoint preparation.

Workers are materialized before listener start using the configured port; initial publication and sequential validated registrations share the server startup deadline. Resume restores optimizer/assignment RNG only, uses ordinary common/per-worker restart pairs anew, reapplies initial warmup, and treats generations as the total target. outcome.json retains completed/failed/interrupted, reason, observed committed count, owner_done and cleanup errors; runtime failures return 1, prelaunch validation 2, SIGINT/SIGTERM 130/143. Bounded unresolved publication never reports success; deferred cleanup retains owner resources until owner_done without an unbounded foreground wait. Listener-bind failure closes its socket and releases temporary resources. Outcome records describe the state observed at return; process exit can leave unresolved temporary paths for later inspection.

New tests/test_cma_campaign.py exercises actual CLI dispatch and separate CLI Python processes, real owned substitute processes/TCP/storage, fresh/multi-generation/budget-extension and generation-zero resume, changed worker/device/restart settings, initial/ordinary warmup, one/shared/distinct devices, uneven/idle workers, process/cwd/tmp isolation, retained records/exports, compact checkpoints, prior-segment immutability, lazy imports, incompatible/exhausted resume, basic failure evidence, bind failure, SIGTERM and blocked initial publication with bounded cancellation/deferred cleanup. README and docs/cma-preparation.md / cma-storage.md describe working commands, evidence layout and trusted optimizer-only limits.

Final exact command: sbatch --wait artifacts/task065-stage3/cpu-tests.sh tests/test_cma_campaign.py tests/test_cma_startup.py tests/test_cma_launcher.py tests/test_cma_run.py tests/test_cma_launch.py tests/test_cma_solver_input.py tests/test_cma_config.py tests/test_cma_actor.py tests/test_cma_controller.py tests/test_cma_storage.py tests/test_cma_exchange.py tests/test_cma_tcp.py tests/test_cma_protocol.py tests/test_cma_integration.py tests/test_cma_timing.py tests/test_live_run.py tests/test_precursor.py tests/test_gpu_guard.py tests/test_mesh_cli.py tests/test_reference_cli.py tests/test_tracking_cli.py. CPU-only job 6195657: 562 passed, 10 skipped in 77.22 s, exit 0. Skips are existing optional CUDA timing compiler fixtures. git diff --check passed. Python 3.12.3/shared ../channel_sgs/.venv read-only, development imports verified, two CPUs/4 GiB/no GPU request. Exact commands, red/baseline and intermediate results, corrected fixture-only failures, final logs and accounting: artifacts/task065-stage3/findings.md and adjacent files. No real MPI/GPU/CharLES execution, solver/native builds, dependency changes, original-checkout writes or allocation probes.

Stage 3 complete; no blocker or unresolved user decision identified. Stage 4 remains full CLI failure/recovery permutations (especially later publication cancellation, partial-generation recovery and secondary cleanup/reporting faults). Stage 5 remains broader regressions, full submit/shared-GPU examples and acceptance evidence. Finalization guide read for this handoff; TASK-065 remains In Progress with no overall acceptance/DoD items checked.

## Stage 4 handoff — failure/recovery verification complete

Added tests/test_cma_recovery.py (25 cases) with actual campaign assembly, owned substitute workers/TCP and real storage: startup registration ordering/deadline, cancellation between validated registrations while the earlier worker stays at its restart step, pre-registration/evaluation exits, disconnects, invalid/misassigned/malformed/nonfinite results, initial checkpoint failure, waiting-worker normal/failure protocol stop, checkpoint bundle/manifest replacement failures at generations 1 and 2, partial-generation discard and committed-boundary recovery. Partial recovery reevaluates all five candidates, resets worker episodes/initial warmup, matches regenerated vector bytes and uninterrupted mean/best exports, and preserves earlier segment bytes. Actual separate CLI processes now test both SIGINT 130 and SIGTERM 143. Existing kill-fallback/owned-tree/unrelated-sentinel coverage remains green.

Later-publication cancellation tests verify bounded foreground failure, stopped workers, retained owner resources/deferred temporary cleanup, no next-generation issue, and recovery whether publication subsequently commits or fails. Outcome remains an observation at return; unresolved storage may still append/commit afterward. Secondary cleanup/outcome faults (including both together) exposed and reproduced an integration bug: unexpected cleanup exceptions replaced the original worker error. Added LocalWorkers.cleanup_safely(primary=None), used by launcher, assembly fallback and deferred cleanup, to record secondary errors and preserve the original exception; cleanup faults after normal completion still prevent success. Documented the boundary in docs/cma-preparation.md.

Final exact command: sbatch --wait artifacts/task065-stage4/cpu-tests.sh tests/test_cma_recovery.py tests/test_cma_campaign.py tests/test_cma_startup.py tests/test_cma_launcher.py tests/test_cma_run.py tests/test_cma_launch.py tests/test_cma_solver_input.py tests/test_cma_config.py tests/test_cma_actor.py tests/test_cma_controller.py tests/test_cma_storage.py tests/test_cma_exchange.py tests/test_cma_tcp.py tests/test_cma_protocol.py tests/test_cma_integration.py tests/test_cma_timing.py tests/test_live_run.py tests/test_precursor.py tests/test_gpu_guard.py tests/test_mesh_cli.py tests/test_reference_cli.py tests/test_tracking_cli.py. CPU-only job 6195831: 588 passed, 10 skipped in 113.43 s, exit 0. Skips are existing optional CUDA timing compiler fixtures. git diff --check passed. Python 3.12.3/shared ../channel_sgs/.venv read-only, development imports printed/verified, two CPUs/4 GiB/no GPU requests. Baseline 6195712: 44 passed; focused green 6195781: 69 passed. Exact commands, expected red tests, corrected fixture/test expectations, full logs and accounting: artifacts/task065-stage4/findings.md and neighboring files. No real MPI/GPU/CharLES execution, solver/native builds, dependency changes, original-checkout writes or allocation probes.

Stage 4 complete; no blocker or unresolved user decision. Finalization guide read for handoff. Stage 5 remains broader CPU/host-native regressions where supported, submit/shared-GPU examples, remaining user documentation and acceptance evidence. TASK-065 remains In Progress with no overall acceptance/DoD items checked; TASK-066 real solver/device qualification remains separate.

Stage 5 progress: added non-production single-node submit template, shared/distinct visible-device examples, canonical source-field example and updated current CLI/resume/network documentation. Template/config smoke check job 6195874 passed (37 tests). Example-dependent fixture paths/type mutation corrected after an expected failing run. Concurrent broad/relevant CPU jobs on the same host exposed that campaign tests reused the example fixed TCP port (20 address-in-use failures in job 6195907); isolated campaign rerun 6195912 passed 19 tests. Updated only the test fixture to choose a kernel-selected free local port and launched the final relevant suite. No production listener behavior or solver/RL/native implementation changed. Broad-suite production-input absolute-path mismatch reproduced separately (6195886); leaving active-run inputs untouched as required. Full final results/acceptance review still pending.

## Stage 5 handoff — documentation, regressions and acceptance complete

Completed README/configuration/exchange/campaign instructions, canonical source-field and in-source solver command examples, shared/distinct visible-ordinal placement, and examples/cma-single-node.slurm. The template starts one Python host using srun --mpi=none, preserves scheduler visibility, supports fresh/resume and requires explicit shared paths plus separately approved resource/experiment settings. Three substitute-srun smoke tests cover both commands, quoted paths, inherited visibility and missing settings. Trusted executable-checkpoint warning, optimizer-only resume/new restarts/initial warmup, shared-filesystem assumptions, optional outputs, sequential startup deadline and single-node/deferred multi-node limits are explicit.

Corrected example-dependent fixture substitutions. Concurrent CPU suites exposed a test-only fixed TCP port collision; campaign fixtures now select a free local port and bind-failure injection reads the actual TOML port. Recorded failing runs (6195878, 6195907, 6195915), isolated campaign confirmation (6195912: 19 passed), and final bind checks (6195940: 2 passed). No launcher/controller/native/RL implementation change was necessary.

Final exact relevant command: sbatch artifacts/task065-stage5/cpu-tests.sh tests/test_cma*.py tests/test_live_run.py tests/test_precursor.py tests/test_gpu_guard.py tests/test_mesh_cli.py tests/test_reference_cli.py tests/test_tracking_cli.py. CPU-only job 6195941: 816 passed, 29 skipped in 218.26 s, exit 0. Includes supported host-native CMA/input wiring tests. Skips: 16 unconfigured native C-bridge executable cases, 3 device/GPU executable cases, 10 opt-in CUDA timing compiler cases. Template/config smoke job 6195874: 37 passed. bash -n and git diff --check passed. Python 3.12.3/read-only shared ../channel_sgs/.venv, development import verified, /usr/bin/g++ and existing JSON/fmt headers, two CPUs/4 GiB/no GPU request.

Broader command: sbatch artifacts/task065-stage5/cpu-tests.sh. Job 6195885: 3067 passed, 243 skipped, 11 failed in 830.83 s. Two CMA failures were the concurrent fixed-port collision, corrected and covered by the final green suite. Nine unrelated failures remain: one production draft absolute INCLUDE points to the original checkout, four probe-profile tests lack the local Re550 reference file, and four TASK-049 tests lack local actor/critic/run evidence or use an original-path RL INCLUDE. Unchanged tracked failing paths verified against pre-Stage-1 bb9244f; draft-path failure reproduced in isolated job 6195886. No production inputs were rewritten, data fabricated or unrelated assertions weakened. The full repository suite is NOT claimed all green.

Exact scripts/commands, all red/green logs, import/toolchain environment, broad failure summary, CPU-only accounting and criterion-by-criterion acceptance/DoD map: artifacts/task065-stage5/findings.md and adjacent files. All nine AC and three DoD items verified from final relevant tests plus documented boundaries. Finalization guide read before checking them. TASK-065 complete; no in-scope blocker or unresolved user decision. No real solver/MPI/GPU execution, new GPU probe, solver/native-library build, dependency change, original-checkout write or production setting authorization. TASK-066 remains separate and unstarted.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the single-node CMA train/resume CLI and owned independent one-rank worker launcher across Stages 1–5, including validated-registration startup, publication barriers, scheduler-token placement, isolated effective inputs, optimizer-only trusted resume and bounded evidence-preserving cleanup. Finished submit/shared-GPU examples and user documentation. Final CPU/host-native relevant job 6195941: 816 passed, 29 optional skips; syntax/whitespace checks pass. Broader job 6195885: 3067 passed, 243 skipped, 11 failed (two test-port collisions subsequently corrected/green; nine unrelated local-data/original-path failures documented, not altered). Acceptance/DoD evidence and exact commands/logs/accounting: artifacts/task065-stage5/findings.md. No real solver/device qualification or production experiment authorization; TASK-066 remains separate.
<!-- SECTION:FINAL_SUMMARY:END -->
