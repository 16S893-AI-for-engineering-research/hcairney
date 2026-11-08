---
id: TASK-065
title: Add the single-node CMA launcher and train-resume CLI
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-06 08:46'
updated_date: '2026-11-08 22:25'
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
<!-- SECTION:NOTES:END -->
