---
id: TASK-065
title: Add the single-node CMA launcher and train-resume CLI
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-06 08:46'
updated_date: '2026-11-08 22:53'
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
- [ ] #1 cma-train CONFIG and cma-resume RUN CONFIG connect validated/resolved configuration, generation controller, records/checkpoints, exchange, and worker startup. Validation precedes launch, and the generation-zero/completed-generation publication barriers are honored.
- [ ] #2 One Python controller launches independent single-rank solver processes directly inside the shared allocation. Explicit worker ID -> node -> assigned GPU placement supports distinct devices and repeated device assignments without population rounding or silently launching one multi-rank simulation.
- [ ] #3 Each environment has a unique working directory, log, temporary paths, and connection identity. Scheduler device assignments are preserved; numerical device IDs are not assumed to be physical NVIDIA indices.
- [ ] #4 Configurable bind/advertised address and port are used for network-capable communication. Project/input/retained-output shared paths are supported without requiring controller access to node-local files; the generation loop contains no localhost, local GPU numbering, or local process-inspection assumptions. Unsupported remote placements fail clearly rather than launching locally.
- [ ] #5 Fresh and resumed workers start from configured ordinary mesh/flow restart pairs with a common restart or explicit per-worker overrides. Resume records a new segment, retains previous output, restores optimizer state, discards partial-generation scores, and applies initial warmup to each newly started environment.
- [ ] #6 Completion, interruption, child exit, connection loss, invalid results, and checkpoint failure invoke owned-process cleanup and preserve useful completed/partial evidence. Unrelated processes are never terminated; there are no automatic retries, replacement workers, or failure penalties.
- [ ] #7 The launcher introduces no idle-GPU checks, memory polling/reservations, resource monitors, watchdog wrappers, hardware auto-selection, MPS management, or performance-based scheduling. Existing RL launcher safeguards remain unchanged.
- [ ] #8 Substitute solver process tests cover complete fresh/resumed campaigns, multiple workers on distinct and shared assigned GPUs, uneven populations, process/directory isolation, startup and early-exit failures, cancellation, waiting-worker stop, and cleanup without real GPU use.
- [ ] #9 Retained campaign output includes resolved settings, worker logs, candidate snapshots/vectors, assignments, validated summaries/scores, generation statistics, checkpoints, and distinct mean/best-observed exports. Ordinary diagnostics stay optional; full-field dumps and per-candidate flow restarts are not mandatory.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 CLI/launcher end-to-end substitute-process tests and relevant existing CLI/launcher regressions pass with commands/results recorded.
- [ ] #2 User documentation includes fresh/resume commands, explicit shared-GPU placement examples, shared-filesystem assumptions, trusted-checkpoint warning, optimizer-only resume limits, and the boundary between supported single-node execution and deferred multi-node support.
- [ ] #3 No real solver execution or production experiment configuration is claimed as authorized by this implementation task.
<!-- DOD:END -->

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
<!-- SECTION:NOTES:END -->
