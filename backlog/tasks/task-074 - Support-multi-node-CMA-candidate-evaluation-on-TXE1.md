---
id: TASK-074
title: Support multi-node CMA candidate evaluation on TXE1
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-09 07:15'
updated_date: '2026-11-09 23:32'
labels: []
dependencies:
  - TASK-065
  - TASK-066
references:
  - src/channel_sgs/cma_launch.py
  - src/channel_sgs/cma_run.py
  - tests/test_cma_launcher.py
  - docs/task074-two-node-probe.md
  - artifacts/task074-two-node-probe/job.sh
  - artifacts/task074-two-node-probe/probe.py
  - artifacts/task074-two-node-probe/SHA256SUMS
  - docs/task074-remote-mpi-investigation.md
  - docs/task074-sibling-cma-audit.md
  - artifacts/task074-two-node-probe/attempts/job-6206180/findings.md
documentation:
  - docs/implement_cma_training.md
  - docs/cma-preparation.md
  - docs/cma-exchange.md
  - docs/cma-storage.md
  - docs/task066-qualification.md
type: feature
ordinal: 75000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CMA evaluations are small independent single-rank simulations. The user wants to increase concurrent candidate evaluation across multiple compute nodes in the existing TXE1 Slurm environment, while retaining multiple workers per GPU. Single-node launching and short solver qualification are complete in TASK-065 and TASK-066; multi-node launching remains explicitly deferred in the current design.

Agreed scope:
- One controller in one existing multi-node Slurm allocation; independent persistent one-rank solver workers placed through supported Slurm job steps. Do not combine workers into one multi-rank simulation.
- Explicit worker-to-node/device placement, including repeated GPU assignments. Numeric devices refer to the allowed visibility on the assigned node/step, never the controller device list or physical NVIDIA indices.
- Shared paths for checkout, Python environment, solver, inputs and retained campaign evidence; only disposable launch scratch is node-local.
- Preserve globally sequential startup gated by each validated CMA registration, the common startup deadline, deterministic queues, fixed population, scoring, continuous worker flow and checkpoint publication rules.
- Preserve fail-fast campaign shutdown and optimizer-only resume from a committed generation with new ordinary flow restarts and initial warmup. No retries, replacement workers or partial-generation score reuse.
- Keep the existing single-node path working. Confine node placement, device translation, local scratch and remote termination to launch-related code; do not introduce remote process assumptions into scheduling/scoring/storage.

Investigation boundary: exact concurrent Slurm step resource-sharing flags, node/step GPU visibility, controller-step resource occupancy, MPI confinement, remote cancellation and inter-node reachability are not established. Verify these rather than treating illustrative srun commands as a tested recipe. Any allocation-only or host-only probe needs separate explicit approval of resources and commands. Real solver qualification also needs separate explicit approval; task creation authorizes neither jobs nor builds nor solver execution.

Out of scope: distributing a single simulation across ranks/nodes, automatic placement, work stealing, remote services/SSH, file staging, automatic recovery, parallel startup optimization, performance/scientific convergence claims, and changes to RL/precursor behavior. Work in channel_sgs-cma on cma-development; preserve the original checkout and active runs and follow AGENTS.md/build safety requirements.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Fresh and resumed CMA campaigns can run independent persistent one-rank workers on at least two allocated TXE1 nodes through explicitly owned Slurm steps, with exactly one controller.
- [ ] #2 Placement rejects nodes outside the allocation and invalid device assignments; each worker verifies its actual node and allowed node/step-local GPU visibility. Distinct and repeated GPU assignments are supported without physical-index assumptions or controller-list translation.
- [ ] #3 Worker startup retains validated-registration gating and a single campaign startup deadline; no evaluation starts before all required registrations and publication readiness. Candidate population, deterministic queues, scoring and optimizer/checkpoint rules remain unchanged.
- [ ] #4 Shared retained inputs, outputs and logs remain isolated per worker and segment. Short disposable scratch is created and cleaned on the execution node, and actual node/device/step identities and launch diagnostics are retained without controller dependence on remote local files.
- [ ] #5 Completion, worker/step failure, disconnect and interruption use bounded cleanup of owned remote steps and their solver children only; unresolved cleanup prevents success, original failures and partial evidence are retained, and unrelated work is not cancelled.
- [ ] #6 Optimizer-only resume preserves prior evidence, discards partial-generation scores, and supports changed allocated worker placement while applying ordinary restart and initial-warmup rules.
- [ ] #7 Automated substitute-process/Slurm tests cover multi-node placement and per-node visibility, shared GPUs, uneven and idle-worker populations, registration ordering, launch/evaluation failures, interruption, remote cancellation and resume; existing single-node CMA and relevant RL/precursor regressions remain covered.
- [ ] #8 Retained separately approved host-only two-node evidence establishes concurrent step resource sharing, CPU/GPU visibility, independent MPI rank 0/size 1, controller reachability and targeted cancellation. Exact commands, resources, outcomes and limitations are documented; failures stop for review rather than trigger unapproved retries.
- [ ] #9 Separately approved short real-solver two-node qualification demonstrates concurrent independent evaluations, shared-GPU placement, a complete CMA generation, interruption/optimizer resume and clean owned remote shutdown, with retained evidence and no performance or scientific-validity claim.
- [ ] #10 Documentation and a multi-node submit example explain explicit placement, shared-path assumptions, node/step device interpretation, controller reachability, resource-sharing requirements, failure/resume behavior, approval boundaries and remaining limitations; the existing single-node example remains usable.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Production implementation plan — FOR USER REVIEW; not authorization to implement, build or run jobs.

Evidence and boundaries
- Host-only job 6206180 passed on two xeon-g6-volta nodes: overlapping owned steps, node-local GPU UUID selection including repeated assignments, seven concurrent independent rank-0/size-1 MPI processes, cross-node TCP, targeted remote cancellation with surviving-peer audit, and clean ordinary finalization. Retain its exact packet, accounting and findings alongside failed job 6204654.
- This establishes only the tested host runtime recipe. GPU access/computation/capacity, native CMA registration, CharLES shared memory, real generations, interruption/resume and arbitrary node-failure cleanup remain unqualified.
- Sibling CMA code supports the one-controller/independent-solvers/TCP architecture, but uses direct/SSH launch, automatic GPU discovery and different failure semantics. Do not adopt SSH, retries, missing-score penalties or population rounding.

1. Establish test-first launch boundaries and preserve the local path (AC 1,3,7).
- Re-inspect the current worktree and overlapping changes before implementation; preserve unrelated work and original channel_sgs builds/runs.
- Add failing substitute-process tests before each launch feature. Separate common startup/lifecycle coordination from execution ownership without rewriting scheduling, scoring or native protocol logic.
- Keep LocalWorkers and existing single-node defaults/commands working. Introduce an explicit optional launch mode (local by default; slurm for step-owned placement), narrowly validated in cma_config.py; no arbitrary shell command or user-supplied Slurm-flag injection. Document the final small schema before committing it.
- Primary files: cma_launch.py, cma_run.py, cma_config.py; add readable launch-only modules/worker entrypoint as needed. Do not broaden scheduling/storage abstractions with remote-process assumptions.

2. Resolve allocation placement without controller GPU translation (AC 1,2,4).
- In Slurm mode, expand SLURM_JOB_NODELIST using bounded scontrol calls and canonicalize node identities. Reject outside-allocation, ambiguous, duplicate-identity or invalid device syntax requests before any solver starts; preserve ordered explicit worker placement and allow repeated GPU selections.
- Do not require controller GPU visibility: the tested controller is CPU-only. Numeric devices mean ordinals in each worker step's inherited visibility; literal tokens must belong to that list. Validate allocation membership at preparation, actual node/step/visibility at execution, and ordinal bounds before that worker's solver starts. Do not claim remote GPU visibility can be validated on the controller in advance.
- Use a validated typed GPU count per worker node/step so workers inherit the intended allowed list (qualification baseline: two Volta GPUs per node). Reject unsupported or insufficient requests; do not query physical GPU indices or silently infer resources. Preserve explicit configured resource settings and actual inherited lists in evidence.

3. Implement an execution-node worker entrypoint and manifests (AC 2,4).
- Materialize shared immutable inputs, per-worker/segment output paths and retained logs on shared storage; keep input/executable hashes checked before launch and again at execution where needed. Validate shared checkout/Python/solver/input paths on the execution node, with explicit failure rather than staging/fallback.
- Move disposable short TMPDIR creation, ownership checks and removal into the execution-node entrypoint for Slurm workers. cma_run.write_worker_files must not allocate remote scratch on the controller. Preserve current local scratch behavior.
- Entrypoint records campaign/segment/worker identity, per-launch nonce, numeric job.step identity, node, affinity, inherited GPU list, selected token, commands, hashes, child identities and outcome through atomic shared evidence. Entrypoint readiness is not native CMA registration.

4. Launch each worker through the tested Slurm/MPI recipe (AC 1,2,4).
- Use literal argument arrays and bounded Slurm commands: one node/task, explicit --nodelist, --mpi=none, --exact, --overlap, explicit CPUs/memory/typed GRES, --gpu-bind=none and a finite resource wait. Record requested and effective resource-sharing settings; no SSH or alternate launcher fallback.
- Keep one controller, placed by the submit example in a CPU-only overlapping --gres=none step; do not automatically create a second controller. Validate the chosen TCP bind/advertised address for inter-node use rather than allowing an unusable loopback endpoint.
- For multi-node mode, require the supported pinned one-rank MPI command form. Internally generate isolated PLM, explicit verified local host and allocation diagnostics, not arbitrary user MPI options. Preserve public local command validation.
- Validate SLURM_STEP_NODELIST, one-node/one-task counts and SLURM_TASKS_PER_NODE=1. Only in the MPI child copy set SLURM_NODELIST to the verified step node; preserve SLURM_JOB_NODELIST and all original scheduler evidence. Record the effective inputs and selected GPU token. Retain runtime native one-rank checks; do not treat launcher flags as proof of confinement.

5. Integrate registration-gated startup and failure propagation (AC 3,5).
- Retain initial publication readiness, globally sequential launches in configured order, each gated on validated native registration, and one common campaign startup deadline including step resource wait. Bound each launch/wait by remaining time.
- No evaluations before the required registrations/publication readiness. Keep fixed population, deterministic queues, idle/uneven-worker handling, scoring, continuous flow and generation/checkpoint rules unchanged.
- Monitor both step/entrypoint exits and native connection failures throughout startup/evaluation. A failed step, malformed registration, disconnect or interrupt fails the campaign immediately; no retries, replacement workers or partial-generation score reuse.

6. Implement bounded ownership-based remote cleanup (AC 4,5).
- Track the local srun process group and entrypoint-authenticated numeric job.step identity for every launch. Reject stale/replaced reports and foreign job IDs. Record identity before starting MPI; handle entrypoint startup races and interruptions explicitly.
- Prefer existing graceful native shutdown. Execution-node wrappers perform bounded owned MPI/solver-group shutdown, reap children and verify their own recorded process identities are no longer executing before scratch removal and outcome publication.
- Escalate only to owned numeric steps with bounded TERM/KILL and scheduler-state checks; reap local launchers too. Never signal a remote PID from the controller or cancel by job-name/user/allocation pattern. Stop unknown pending launches through their owned srun groups; if remote ownership or termination remains unknown, report unresolved cleanup and fail, not success.
- Require sufficient execution-node outcome and step-terminal evidence; local srun exit alone is not proof of remote shutdown. Missing reports, scheduler query failure, node loss, descendants still executing or forced cleanup must remain visible and prevent a success result. Preserve the primary error and partial evidence. Do not depend on a surviving peer as the sole production cleanup mechanism.

7. Preserve optimizer-only resume and evidence compatibility (AC 6).
- Keep launch/resource/node/device choices as segment execution metadata, not a new scientific compatibility requirement. Review cma_storage.py compatibility hashing so changed placement/launch mode can resume with identical scientific/optimizer contracts; do not relax solver/input/scoring checks accidentally.
- Resume only a committed generation, preserve prior segments and partial evidence, discard incomplete-generation scores, and use new ordinary flow restarts with initial warmup. Revalidate the new allocation and placement; never reuse stale step IDs, scratch or native connections.

8. Complete automated coverage without real allocations (AC 7).
- Fake Slurm commands and substitute processes cover expanded/outside allocation nodes; per-node visibility, ordinal/literal device rejection and repeated assignments; controller without GPUs; child-only node-list correction; command/path/hash validation and execution-node scratch ownership.
- Cover startup registration ordering and common deadline, publication readiness, uneven population and idle workers, step resource timeout, pre/post-identity launch failure, evaluation failure, disconnect, SIGINT/SIGTERM, normal shutdown, targeted cancellation, TERM-to-KILL escalation, stale reports, unavailable accounting and unresolved cleanup.
- Cover fresh and resumed campaigns with changed placement and partial-generation discard. Run existing CMA/local-launch/storage/protocol/native-substitute tests plus relevant RL/precursor regressions. No compiler/solver/CUDA execution under this automated-test approval; any native/solver build follows a separate reviewed safety/toolchain step.

9. Update documentation and submit examples (AC 8,10).
- Publish the verified host-only recipe, exact evidence and limitations; explain Slurm placement versus independent MPI runtime versus controller TCP. Keep historical packet hashes/evidence intact rather than rewriting the executed packet.
- Add examples/cma-multi-node.slurm and matching explicit-placement configuration using xeon-g6-volta, typed GPUs on both nodes, shared paths, CPU-only controller, repeated local assignments and finite time limits. Explain the debug-gpu one-node account limit, association usage/parent limits and checking eligibility rather than equating queue acceptance with run eligibility.
- Document node/device interpretation, CPU/GPU resource sharing, expected command/environment adaptation, startup/failure/cleanup/resume behavior and troubleshooting. Keep examples/cma-single-node.slurm usable. Do not imply GPU-sharing capacity or performance was measured by the host probe.

10. Separate approval gate for real solver qualification (AC 1,5,6,9).
- After code/tests review, prepare exact short-run commands, fresh evidence directories, input/binary hashes, resources, budgets and cleanup expectations for explicit approval. Before any build read docs/build-charles.md, inspect configuration/symlinks, and set CHANNEL_SGS_ROOT/CHANNEL_SGS_BUILD to this development checkout and its own native build directory; do not alter shared dependencies or original executables.
- Seek separate approval for any build and for each bounded solver qualification packet. Qualification must demonstrate two-node independent real evaluations, multiple workers sharing a GPU, a complete fixed-population generation, clean normal shutdown, deliberate interruption/remote shutdown and optimizer-only resume with changed placement as appropriate.
- Inspect exact job/step accounting and retained worker/native evidence; stop at the first failure for review without automatic retries or a fallback recipe. Make no performance or scientific-validity claim. Only after objective evidence review consider acceptance-criteria updates/task completion using the finalization workflow.

Review gate: This plan replaces the investigation-only plan, whose history remains in implementation notes. Await user review/approval before implementation. Current authorization is recording this plan only; no code changes, builds, submissions or real solver runs are included.

User-reviewed execution stages and testing clarification (supersedes the earlier pending-review gate; detailed technical steps above remain applicable)

The user accepted the configuration proposal responsibility, cleanup semantics, supported-versus-qualified distinction and four-stage delivery. Record-only action in this conversation; do not start implementation or submit jobs. A future agent should work only on the explicitly requested stage, inspect current changes, and stop at its handoff boundary. Stage numbers below are the user-facing execution units, not the ten detailed technical step numbers above.

Stage 1 — Configuration and placement (detailed steps 1–2; configuration portions of 9).
- Propose and document the small run-configuration schema for local/slurm launch mode, explicit ordered worker node/device placement and validated CPU/memory/typed GPU resources. Preserve local defaults and public command validation.
- Implement test-first allocation/node validation and placement resolution, keeping device ordinal resolution local to the eventual execution step. Separate execution metadata from scientific compatibility requirements.
- Handoff: document schema, supported limits, changed files, test evidence and remaining work. Review before Stage 2; no real launch/build implied.

Stage 2 — Worker launching, ownership and cleanup (detailed steps 3–4 and 6; launch-monitoring portions of 5).
- Implement shared evidence, execution-node path/hash/visibility checks and disposable scratch, the tested Slurm/MPI recipe, authenticated step ownership, bounded monitoring and targeted cleanup. Add substitute-process/fake-Slurm tests before features.
- Cleanup reporting distinguishes normal completion; original failure with confirmed cleanup; completed training with abnormal shutdown; and unresolved termination. Normal shutdown may use expected internal signals. Forced escalation after normal shutdown fails is abnormal and prevents overall success, but never invalidates an already committed checkpoint. Intentional interruption is not normal campaign completion. Preserve primary errors and report cleanup independently.
- Handoff: document ownership/race handling, normal versus forced shutdown rules, commands/evidence and remaining integration. Review before Stage 3.

Stage 3 — Full integration, tests and documentation (detailed steps 5, 7–9 and remaining automated coverage).
- Complete registration-gated sequential startup/common deadline, fail-fast evaluation monitoring and optimizer-only resume with changed placement. Preserve scheduler/scoring/population/checkpoint contracts.
- Complete failure/interruption/cleanup/resume coverage, local CMA and relevant RL/precursor regressions, multi-node configuration and submit example, and operational documentation.
- Distinguish implemented/automatically tested configurations from the exact hardware/resource combinations qualified by real solver evidence; do not imply general GPU-sharing capacity or performance qualification.
- Handoff: implementation/test review, exact limitations and proposed Stage 4 approval packet. No build or solver qualification without separate approval.

Stage 4 — Separately approved real-solver qualification (detailed step 10).
- Prepare exact resources, commands, hashes, budgets, evidence locations and cleanup expectations. Obtain separate approval for any build and each bounded qualification packet.
- Use xeon-g6-volta for true two-node qualification: real independent evaluations, repeated GPU assignment, complete generation, normal shutdown, deliberate interruption and optimizer-only resume with changed placement as appropriate. Stop at first failure for review; no automatic retries. Follow worktree build safety. Review objective evidence before task finalization.

Testing policy for all stages:
- Run routine automated substitute-process/fake-Slurm tests in a CPU-only, single-node debug-gpu allocation, using the documented project test environment; do not request GPUs for these tests. This matches existing CMA test practice and keeps compute-node/toolchain conditions consistent. Fake multi-node tests do not establish real cross-node behavior.
- Separately approved real single-node Slurm/MPI/GPU/solver checks may also use debug-gpu with the exact resources appropriate to the check. Keep these distinct from simulated Slurm tests.
- Reserve xeon-g6-volta for separately approved actual two-node checks/qualification. Live user associations inspected during review: debug-gpu GrpNodes=1 and GrpTRES=node=1; xeon-g6-volta GrpNodes=4 and GrpTRES=node=4. One GPU on each of two debug-gpu nodes still violates the node limit; splitting jobs does not bypass the aggregate association limit. Recheck limits before preparing future packets.
- Test location is agreed, not blanket job authorization. Obtain explicit bounded resource/command approval before allocation-only/host probes, test job submissions, builds or solver execution, as required by the task boundaries. No new jobs were authorized or submitted by this plan update.

Standing development-test authorization (latest user clarification; overrides the per-submission approval requirement above only within this scope):
- Agents may submit bounded single-node debug-gpu development test jobs without asking for separate approval when those jobs do not involve the real solver. This includes routine automated substitute-process/fake-Slurm tests in the documented project environment; request no GPUs unless the non-solver check actually needs them.
- Record exact commands, resource/time limits, job IDs and outcomes. Respect the one-node association limit, worktree isolation and shared-environment read-only rules. Do not interpret this as permission for unbounded retries or unrelated workloads.
- This does not authorize real-solver execution or real-solver qualification; those require separate explicit approval. Existing separate build approval/safety requirements remain in force. Actual two-node probes outside debug-gpu also retain their separate approval boundary.
- The agent may proceed with a specifically requested implementation stage and its eligible debug-gpu tests without another test-submission approval gate.

Stage 1 execution (current request): retain the reviewed stages; add a strict flat [launch] table (mode defaults to local; slurm requires cpus_per_task, memory_mib, gpu_type and gpus_per_step). Keep ordered [[workers]] node/device fields. Test configuration and bounded scontrol allocation expansion/canonical node matching before implementation; defer GPU-token resolution to the execution step. Exclude launch settings from scientific compatibility, preserve local behavior and reject Slurm execution/materialization until Stage 2. Document schema and handoff; run baseline/red and green CPU-only debug-gpu jobs with retained commands/results, no builds or solver execution.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User clarified that the probe must explicitly request GPUs on both nodes because TXE1 also has CPU-only nodes. Current authorization is read-only inspection plus preparation of a two-node approval packet, not job submission. Initial inspection found Slurm 25.11.6 and debug-gpu exposing two Volta GPUs per node. Existing unrelated staged/worktree changes are present and will be left untouched. Login-node /tmp is full; avoid local scratch/builds there. This does not establish compute-node scratch availability.

Read-only inspection and probe preparation complete; awaiting user approval before any submission/build/execution. Review packet: docs/task074-two-node-probe.md. Sources: artifacts/task074-two-node-probe/{job.sh,probe.py,probe.c}; raw scheduler/manual/config evidence and static checks are in review/. Candidate recipe uses one CPU-only controller step (--gres=none), overlapping explicitly node-placed worker steps seeing both allocated local GPUs, and pinned mpirun with isolated PLM plus explicit local host for independent rank-0/size-1 jobs. Installed library exports the isolated component, but runtime support is unverified. Six normal probes (ordinals 0,1,0 on each node) plus one extra remote cancellation target test concurrent lifetimes, node-local UUID selection, cross-node TCP, and targeted Slurm cancellation verified by a surviving same-node peer inspecting PID/start ticks and scratch removal. Proposed one-shot request: default_group/debug-gpu, exactly two nodes, 2 Volta GPUs/4 CPUs/8 GiB per node (4 GPUs/8 CPUs/16 GiB total), five minutes, no requeue. No GPU computation or queries, solver/native build, dependencies or production launcher changes. Python AST parsing, bash -n, packet whitespace checks and SHA256SUMS verification passed; probe sources were not executed and no MPI compilation occurred. Reviewed SHA256SUMS digest: 6fff730030133a9e326c240b70537e15d9156581980f990555c12c9d8a05e4f4. Failure stops for review; no alternate recipe or resubmission authorized. No acceptance criteria checked and no production implementation plan added.

User approved verification and launch of the exact packet with SHA256SUMS digest 6fff730030133a9e326c240b70537e15d9156581980f990555c12c9d8a05e4f4, and requested confirmation of successful submission and resource wait. Verified cma-development worktree, matching digest and all five sha256sum entries OK. Existing unrelated worktree changes untouched.

Submitted approved unchanged packet once: Slurm job 6204402 at 2026-11-09T16:24:32. squeue and scontrol confirm PENDING, Reason=AssocGrpNodeLimit, StartTime=Unknown. Accepted request: debug-gpu/default_group, exactly 2 nodes, 8 CPUs/16G/4 Volta GPUs total, five minutes, no requeue. Thus queued successfully but blocked by association group node limit; no resources allocated or probe execution yet. Output path: artifacts/task074-two-node-probe/slurm-6204402.out; eventual evidence: artifacts/task074-two-node-probe/attempts/job-6204402/. No resubmission or changes made.

Correction to prior queue interpretation: debug-gpu user association has GrpNodes=1/GrpTRES=node=1, so approved two-node job 6204402 could not start under current limits, not merely wait for existing jobs. User cancelled it; sacct confirms CANCELLED by 64164, Start=None. User authorized preparation only of an equivalent xeon-g6-volta packet. Changed job.sh partition and docs, preserving probe.py/probe.c/environment hashes and all other resource bounds. Live xeon-g6-volta partition UP, MaxNodes=UNLIMITED, ExclusiveUser=YES; user association allows four nodes total. Parent/account limits and current usage may still delay scheduling. Snapshots and static checks retained in artifacts/task074-two-node-probe/review/xeon-g6-volta-revision/. bash -n, Python AST parse, diff whitespace check and all five checksum entries pass. Revised SHA256SUMS digest: 8dd12bea4fcdf249f225e2d83d02f56d088455cf024c1e01be7746de9bfc5d47. Awaiting separate approval to submit revised packet; no new submission, compilation or probe execution performed.

User explicitly approved one submission of the revised xeon-g6-volta packet with digest 8dd12bea4fcdf249f225e2d83d02f56d088455cf024c1e01be7746de9bfc5d47 and requested scheduler-state confirmation before returning. Digest and all five file checksums reverified immediately before submission.

Submitted revised approved packet once as Slurm job 6204654 at 2026-11-09T16:31:55. scontrol confirms xeon-g6-volta/default_group, exactly two nodes, four Volta GPUs/eight CPUs/16G total, five minutes, no requeue. Two squeue checks confirm PENDING; Reason=None (scheduler has not reported a specific waiting reason), StartTime=Unknown, AllocTRES=(null). No resources allocated or probe execution yet. Output: artifacts/task074-two-node-probe/slurm-6204654.out; eventual evidence directory: artifacts/task074-two-node-probe/attempts/job-6204654/. No retries submitted.

Reviewed completed approved job 6204654. Retained sacct.txt in attempt directory: batch FAILED 1:0 after 12 seconds on d-10-2-1 and d-12-14-1; all launched steps terminal and squeue empty. Tiny MPI build succeeded (empty build.log, binary retained). First-node workers a0/a1/a2 reached independent rank=0,size=1,sum=17 with device ordinal pattern 0,1,0 and distinct short scratch; controller registrations retained. Remote Slurm worker b0 reached d-12-14-1 and inherited two local GPU UUIDs, but its mpirun exited before MPI readiness: "All nodes which are allocated for this job are already filled." No remote MPI readiness or cross-node TCP registration, full seven-worker overlap, targeted remote cancellation audit or normal MPI finalization established. Suspect MPI interpretation of inherited allocation/slot metadata despite isolated PLM/local --host; exact cause not yet established, and message does not establish GPU exhaustion. Controller stopped at first failure and cleaned up: result.json passed=false, cleanup_errors=[], all four worker outcomes report scratch_removed=true; first-node Signal 15 exits are failure cleanup, not independent initiating errors. Scheduler terminal state and wrapper cleanup do not substitute for the unreached remote descendant audit. No CUDA/solver work or retries. Stop for review per approval boundary; further recipe changes/execution need review and separate approval.

Read-only remote MPI investigation complete; report: docs/task074-remote-mpi-investigation.md, raw installed-library disassembly/string tables/manual excerpts and worker summary under review/remote-mpi-failure/. Strong explanation: all wrappers inherit SLURM_NODELIST with both allocation nodes but SLURM_TASKS_PER_NODE=1. Installed Slurm RAS allocator reads that pair by default independently of isolated PLM; its parser zero-initializes one slot count per hostname, fills the first count from 1 and leaves the second zero at end of string. This explains first-host success and second-host failure under explicit --host. Not runtime-confirmed because allocation tracing was not enabled. Recommend review of narrow MPI-child-only SLURM_NODELIST adaptation to validated one-node step, preserving original environment and allocation identity, validating task count and retaining allocation-display diagnostics. No oversubscription, full-allocation exposure, environment stripping or fallback recommended. No MPI execution, build, submission, packet edit or production code change performed; existing five packet checksum entries still pass. A revised packet and separate execution approval are required for follow-up.

Audited sibling rl_sgs current persistent CMA implementation read-only at user request; report docs/task074-sibling-cma-audit.md, source hashes retained under review/sibling-cma-audit/ (sibling has no discoverable Git repo). Actual multi-node path: auto-discovered allocation nodes/hardware GPU counts, one Python controller with per-worker threads/listeners and queues, direct head-node solver startup, SSH wrapper startup on remote nodes, TCP weights/results, no inter-node MPI communicator and no nested srun/mpirun. charles_launcher is bypassed in TCP mode; old scripts/configs mentioning srun are misleading, while communication_protocol.md documents actual SSH path. One worker per detected GPU, numeric GPU IDs, fixed stagger, per-worker startup timeouts, rounded CMA population, automatic restarts/retry and missing-score penalties differ from TASK-074 contract. Exception-path killing of local SSH handle and timed thread joins do not establish bounded remote descendant cleanup. Reuse architectural precedent (one optimizer/independent solvers/TCP/shared paths), not launch qualification. SSH remains explicitly out of scope absent approved scope change; direct MPI startup also remains unqualified for our environment given TASK-065 evidence. No historical campaign provenance inferred, source imported/executed, SSH/GPU command run, job submitted or launcher/probe changed.

Prepared corrected probe at user request, returning before launch. probe.py now validates exact single-node step identity and one-node/one-task counts, changes only MPI child SLURM_NODELIST to verified SLURM_STEP_NODELIST, retains original wrapper metadata and allocation-wide SLURM_JOB_NODELIST, records effective allocation inputs/explicit override in launch.json, and adds --display-allocation to mpirun. C probe, job.sh, pinned environment, resources, deadlines, GPU selection, TCP and cancellation/cleanup checks unchanged. docs/task074-two-node-probe.md updated with actual approval/run history and precise corrected recipe. Static checks only: AST parsing (no import/execution), bash -n, source whitespace, documentation diff check and all checksum entries PASS; retained review/mpi-step-node-revision/static-checks.txt. New SHA256SUMS digest c1b5b5fec5b8370ad2a6d5d1f64447b09c61e3927edb3b778fb9b39ecd8291a1. Prior attempt evidence untouched. No submission, compilation, MPI execution, network probe or solver work. Corrected packet awaits separate launch approval.

User explicitly approved one submission of corrected packet digest c1b5b5fec5b8370ad2a6d5d1f64447b09c61e3927edb3b778fb9b39ecd8291a1; requested return after submission if awaiting resources. Digest and all five checksums verified immediately before submission. No alternate recipe or automatic retry authorized.

Submitted corrected approved packet once as Slurm job 6206180 at 2026-11-09T17:27:53. squeue/scontrol confirm PENDING on xeon-g6-volta, Reason=None, StartTime=Unknown, no allocated resources. Accepted exactly two nodes/four Volta GPUs/eight CPUs/16G total, five minutes, no requeue. Returning while queued as requested; no probe execution observed. Output artifacts/task074-two-node-probe/slurm-6206180.out; eventual evidence attempts/job-6206180/.

Reviewed corrected approved job 6206180: host-only probe PASSED. Batch COMPLETED 0:0 after 16 seconds on d-7-6-2,d-12-8-1; accounting retained in attempt/sacct.txt and findings.md. Executed digest matches c1b5b5fec5b8370ad2a6d5d1f64447b09c61e3927edb3b778fb9b39ecd8291a1. Seven independent rank0/size1/sum17 probes registered and alive simultaneously, ordinary node-local ordinals 0,1,0 per node plus extra remote target. Each MPI allocation display shows one intended host with one slot, validating corrected child-only node list while wrapper/allocation identity remains preserved. Cross-node TCP worked. Targeted scancel TERM 6206180.7 stopped remote wrapper/launcher/rank per surviving same-node peer PID/start-tick audit and removed scratch; six peers survived, finalized normally and exited zero. Target FAILED 1:0 is expected deliberate cancellation, not a failed check. All seven scratch directories reported removed, cleanup_errors empty, all steps terminal in subsequent sacct, squeue empty. Initial final-step snapshot batch/extern RUNNING was inside exit handler; later accounting confirms completed. Evidence does not test GPU computation/access enforcement/capacity, native registration, CharLES, real generation or resume; no performance/scientific claim. No new job or production implementation performed. Next: reviewed production implementation plan, not more speculative launcher changes or unapproved real runs. No acceptance criteria checked in this review.

Recorded production implementation plan for user review after passing host-only probe 6206180. Plan preserves explicit Slurm ownership, per-step GPU translation, child-only MPI node-list correction, registration-gated startup, fail-fast cleanup and optimizer-only resume. Includes test-first phases, documentation/example updates and separate build/real-solver approval gates. No implementation, build or submission performed; awaiting plan approval.

User review accepted assistant-proposed run-configuration specifics, clarified abnormal-shutdown reporting and agreed four separately addressable stages. Added stage scope/handoffs to the plan, preserving the detailed technical plan. Confirmed existing docs/cma-exchange.md records CPU-only debug-gpu automated tests; routine tests should follow that project environment rather than run on the login node. Read-only live association inspection confirms debug-gpu one-node aggregate limit and xeon-g6-volta four-node limit. No implementation, build, test execution or submission performed.

User granted standing authorization for debug-gpu development test submissions that do not involve the solver. Updated the plan to remove per-submission approval within that scope while retaining bounded resources/evidence, separate build requirements, and explicit approval for real-solver qualification. No jobs submitted or implementation performed in this update.

Stage 1 started on cma-development with a clean initial worktree. Proposed schema documented in docs/task074-stage1.md: optional flat [launch], local default, Slurm requires cpus_per_task/memory_mib/gpu_type/gpus_per_step, existing ordered worker tables retained. Test-first evidence: CPU-only debug-gpu job 6207131 (1 node, 1 task, 4 CPUs, 16 GiB, --gres=none, 10 minutes, no requeue), command sbatch --output=artifacts/task074-stage1/red-%j.out artifacts/task074-stage1/test-job.sh red. Baseline reached 62 passes then blocked in cl_sync_io_wait; bounded diagnostic ps step confirmed filesystem wait. Ran new tests in a bounded overlapping 1-CPU/2-GiB/2-minute CPU-only step inside that same allocation: 37 expected failures for missing launch schema/module and compatibility behavior, retained red-focused-6207131.out. Cancelled the stalled baseline allocation after five minutes before production edits, rather than treating it as a passing baseline. No solver/native/CUDA build or execution. Production changes now add read-only allocation expansion, unresolved remote devices, compatibility exclusion and explicit Stage-1 execution guards. Green regression job 6207240 submitted with the same bounded allocation resources; exact script and output retained under artifacts/task074-stage1/.
<!-- SECTION:NOTES:END -->
