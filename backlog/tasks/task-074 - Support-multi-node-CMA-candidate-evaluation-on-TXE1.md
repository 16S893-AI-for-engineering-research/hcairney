---
id: TASK-074
title: Support multi-node CMA candidate evaluation on TXE1
status: In Progress
assignee:
  - '@assistant'
created_date: '2026-11-09 07:15'
updated_date: '2026-11-09 22:48'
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
Investigation/preparation only, authorized in the current conversation:
1. Read local Slurm help/manuals/configuration, current CMA launch boundaries and retained TASK-065 MPI evidence without submitting jobs or executing MPI/CUDA/CharLES.
2. Prepare an isolated two-node GPU-requesting, host-only probe packet with exact resource bounds, candidate step flags, MPI/node/device/TCP checks, targeted remote cancellation, evidence retention and bounded cleanup. Preparation may write probe sources and documentation only; static checks only on the login node.
3. Present findings and packet for explicit allocation/probe-build/execution approval. No submission, compilation, MPI execution, CUDA work or solver execution before approval.
4. After separately approved evidence is available, research and record the production implementation plan for review; do not implement the multi-node launcher in this investigation slice.

User explicitly approved one submission of the unchanged reviewed host-only probe packet. Verify packet hashes, submit the exact approved request once, and confirm scheduler acceptance and current pending/running state before returning. Collect outcomes/accounting after execution; stop on failure without retries or production changes.

Prepare a revised approval packet for xeon-g6-volta only; keep all resource bounds and probe commands otherwise unchanged. Record partition/account limits and cancelled prior job, refresh packet hashes and static checks, then present for separate submission approval. No submission or probe execution authorized by this preparation request.

User authorized investigation and report of the failed remote MPI launch. Inspect retained evidence, installed OpenMPI help/manuals and local library strings/configuration read-only; do not submit jobs, execute MPI, compile or change the probe recipe in this slice. Identify supported explanations and propose a minimal separately approved follow-up.

Before further probe changes, audit sibling PyCharLES_SGS_HC_MOD/rl_sgs CMA multi-node implementation read-only: node/GPU discovery, actual launch path versus examples, controller communication, candidate dispatch, restart and cleanup. Compare with TASK-074 requirements and report reuse opportunities and differences. Do not run its code, submit jobs or change either launcher.

User authorized preparation of a new probe only, with return before launch. Apply the reviewed MPI-child-only node-list correction, validate one-node/one-task step inputs, retain original and effective environment evidence and add MPI allocation diagnostics. Keep resources and all other checks unchanged; refresh documentation, static checks and packet digest. No submission, compilation or runtime probe execution.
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
<!-- SECTION:NOTES:END -->
