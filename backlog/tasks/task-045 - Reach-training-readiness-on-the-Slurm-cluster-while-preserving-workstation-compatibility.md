---
id: TASK-045
title: >-
  Reach training readiness on the Slurm cluster while preserving workstation
  compatibility
status: In Progress
assignee:
  - '@coding-agent'
created_date: '2026-11-03 06:18'
updated_date: '2026-11-03 07:59'
labels: []
dependencies:
  - TASK-044
references:
  - README.md
  - docs/native-gpu.md
  - docs/local-actor.md
  - docs/live-run.md
  - docs/restart.md
type: task
ordinal: 48000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Purpose and change constraints
The repository was moved from the original workstation/A100 environment to the TXE1 Slurm cluster. Complete the remaining compatibility and bounded verification work needed to start a fresh training run here.

**Make the smallest necessary changes. Preserve functionality on the original machine.** Prefer explicit per-machine build/run configuration over replacing existing workstation defaults. Retain original A100/sm_80 and CUDA 12.4 support alongside the deliberately selected cluster target. Do not redesign learning, change CFD/model arithmetic, alter training/scientific parameters, weaken validation or warning checks, or remove the ordinary non-scheduler launch path. Preserve supported OpenSSL 1.1.1/C++14 compatibility. Any performance-sensitive change needs a stated reason and proportionate checks; do not claim old-machine compatibility or unchanged speed without distinguishing tests from expectation.

## Completed in this conversation
- A fresh .venv uses /usr/bin/python3.12; the shell default Python 3.10 is too old. Packages were installed on the login node because compute nodes have no internet. CPU-only PyTorch is sufficient for the learner.
- User downloaded JSON 3.11.3 and fmt 6.2.1 under $HOME/.local/opt/channel-sgs-host and restored the synthetic DSM mesh fixture. The fixture is tracked and /mesh/ is root-scoped in .gitignore.
- TASK-044 fixed caller PyTorch settings leaking from pretraining, launch paths losing their virtual environment through symlink resolution, deprecated incremental OpenSSL SHA calls, a lifecycle-test copy warning, ready-file publication, and the long socket-path test.
- In CPU allocation 6139994, 263 affected Python/workflow tests and 302 host C++ tests passed (565 total). Strict project warnings remain enabled; existing third-party headers are supplied through CPLUS_INCLUDE_PATH. README documents the CPU environment. Logs: /home/gridsan/hcairney/tmp/channel-sgs-task044-9hnnub6x/.
- These were standalone host C++ test builds, NOT a full native CUDA library or CharLES integration build. No full CPU-suite rerun, native GPU checks, GPU/CFD execution, old-machine execution, or performance benchmarking has been completed. No GPU resources remain reserved from this conversation.

## Known remaining blockers and scope
- Slurm advertises Volta GPUs in xeon-g6-volta and debug-gpu; exact device, driver, free memory and allocation visibility still require inspection in an authorized GPU allocation.
- External solver source: /home/gridsan/hcairney/ALD/PyCharLES_SGS_HC_MOD/charles_sources/CharLES_Save_newNudging_BL_TensorSGS/src/BFM_RL_HC_TEST. It already contains local actor/episode/collection/checkpoint hooks; do not blindly reapply historical patches. Its root Makefile.in selects existing CUDA 12.9/OpenMPI 4.1.8 paths and sm_70, and the existing executable contains sm_70 code. This does not qualify that executable for the current local library; use a consistent, inspected build and avoid stale objects.
- No build/native library has been built in this checkout. CUDA/MPI/compiler choices and the JSON/fmt CMake package locations need explicit configuration. The shell nvcc previously resolved to CUDA 12.4 while the solver Makefile selected 12.9. Native strict arithmetic flags must remain intact; CHANNEL_SGS_LOCAL=1 and CS_PHASE2=0 keep this project independent of smarties.
- src/channel_sgs/resume_gpu.py hard-codes /usr/local/cuda-12.4/bin/cuobjdump and accepts only audited sm_80 code, capability >=8.0, and pinned driver/memory assumptions. The cluster inspector exists at /usr/local/pkg/cuda/cuda-12.9/bin/cuobjdump. This policy is also called through run_storage.build_identity during ordinary preparation, not only resume. Extend it narrowly for the reviewed cluster build without disabling original-machine checks, PTX coverage checks, or resource validation.
- Active configs retain old /mnt/cissnei_data1 and /home/hcairney paths, /usr/lib64/openmpi/bin/orterun, and fixed GPU indices 3/4. Historical campaign helpers additionally pin an old GPU UUID and libstdc++ preload; they are not portable launch recipes and need not be rewritten if unused.
- Actual training inputs are separate from test fixtures and mostly Git-ignored: mesh, starting flow restart, actor (e.g. production-actor.json), bin mapping, DNS/prepared reference and CFD settings. Their existence and identities are not yet established here. Choose one concrete case and fresh managed output directory; do not migrate every historical campaign or assume old runs/checkpoints are resumable after a build/source change.
- Learner and single-rank solver must share one compute node. Slurm must reserve the GPU, CPUs, memory and wall time; internal memory budgets and idle checks are not allocations. Respect Slurm GPU visibility and numbering/UUIDs rather than overwriting them with workstation indices or selecting unallocated devices. Keep CPU-only training and the existing same-host communication.

## Boundaries and handoff
This task establishes operational training readiness through bounded checks, not useful-learning, physical-model, long-run or cross-GPU numerical validation. Full production training and million-step precursor runs are excluded. Agree on the chosen case, allocations, time/storage/step budgets and any package installation or external solver edits before acting; prior approval of CPU fixes is not blanket approval for GPU/CFD campaigns. Do not bypass checkpoint/build identity checks to continue old-machine runs. If direct old-machine verification is unavailable, record that limitation and the exact checks its operator should run.

Checkpoint saving and loading remain in scope: address any fixes needed for the cluster while preserving checkpoint/build identity validation. End-to-end verification of resumable training, including interruption and continuation to the original endpoint, is excluded from this task and must be recorded as unverified. Preserve workstation support with available regression checks; direct workstation execution is not required when unavailable, but that limitation and operator verification steps must be documented.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The complete CPU suite is rerun in a CPU allocation using the documented environment; failures are resolved within the minimal compatibility scope or explicitly block readiness, and expected optional skips are explained.
- [ ] #2 An allocated cluster GPU and a consistent supported CUDA/MPI/host-compiler/dependency environment are recorded, including architecture, driver, memory, visibility, and reproducible CMake/package locations; no mixed or assumed toolkit setup remains.
- [ ] #3 The full native CUDA library and local adapter are built for the reviewed cluster target, and the selected CharLES solver is rebuilt/linked against them with matching common libraries and no stale incompatible objects or smarties dependency.
- [ ] #4 Build inspection and device/resource checks accept the verified cluster build and reject incompatible or incomplete builds; existing original-machine sm_80/CUDA 12.4 support and fail-closed checks have regression coverage.
- [ ] #5 One reviewed training case has validated actor, mesh, restart, mapping, reference and CFD input paths/identities, a consistent finite schedule, and fresh managed run identifiers/output paths; the synthetic test fixture is not mistaken for production data.
- [ ] #6 A documented single-node, one-GPU, one-rank scheduler launch runs learner and solver together on the compute node, respects the assigned GPU and site MPI launcher, requests explicit CPU/RAM/time resources, and retains interruption cleanup and logs without breaking non-scheduler launches.
- [ ] #7 Bounded native GPU feature/inference tests pass on the allocated device with unchanged established comparison rules, and incompatible cases stop clearly rather than silently falling back.
- [ ] #8 An explicitly approved short coupled run demonstrates learner startup, collection, replay warmup, real updates, policy replacement and clean completion; resource usage and timing are recorded to inform later job sizing, without a long training or physics claim.
- [ ] #9 Any checkpoint saving/loading fixes needed for cluster compatibility are implemented with focused regression checks, without bypassing checkpoint/build identity validation. End-to-end resumable-training verification is outside this task; its unverified status and any known limitations are documented.
- [ ] #10 The final diff is limited to justified portability/configuration changes, preserves original-machine support, supported dependencies and numerical behavior, and passes available regression checks. Direct original-machine execution is not required when unavailable: document that limitation, exact operator verification steps, and the distinction between tested compatibility and expectation. Operator instructions, evidence paths, unavailable performance checks and remaining production-readiness limits are recorded.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
## Approval-gated implementation plan

Approval of this plan is not approval to submit allocations, install packages, edit the external solver, or run CFD. Stop at each gate and wait for explicit user approval. Record exact resource requests, time/step/storage limits, commands/configuration and evidence paths before the corresponding work. Keep the task To Do until implementation begins.

### 1. Inspect and propose -> Gate 1
Read the current build, launch and checkpoint paths; inspect available training inputs; identify the smallest likely changes. Do not submit GPU jobs, install packages or edit the external solver.
Present a candidate training case and missing inputs, proposed CPU and short GPU-inspection allocations, initial change scope and evidence locations.
Gate 1: obtain approval for the inspection/test allocations and candidate case before submitting jobs. Fill resource sizes and limits from inspection rather than assuming them.

### 2. Establish the environment -> Gate 2
Within approved allocations, rerun the complete CPU suite and inspect the GPU architecture, driver, visibility and available memory. Establish consistent CUDA/MPI/host-compiler/dependency choices and reproducible package locations. Inspect the solver build and existing integration hooks without modifying them. Investigate failures and identify necessary compatibility fixes.
Present the exact build configuration, proposed repository fixes, any package installations or external solver edits, and bounded build/native-test resource and time budgets.
Gate 2: obtain approval for the concrete implementation/build plan, including installations, external edits and allocations not already authorized.

### 3. Implement and verify portability -> Gate 3
Add focused regression tests and make minimal compatibility changes. Preserve workstation defaults, strict arithmetic, supported dependencies and fail-closed build/device checks. Address checkpoint saving/loading fixes if needed without bypassing identity validation. Add cluster configuration and scheduler launch support while preserving non-scheduler launches.
Cleanly build the native library, local adapter and selected solver with consistent dependencies and no stale incompatible objects. Run approved bounded native GPU tests and affected CPU checks.
Present build/test evidence and the exact proposed coupled-run configuration: validated input paths/identities, finite schedule sufficient to exercise real updates and policy replacement, fresh managed output identifiers, explicit CPU/RAM/GPU/time requests, and hard step/time/storage limits.
Gate 3: obtain explicit approval for that short coupled run. Passing standalone tests does not authorize CFD execution.

### 4. Execute the approved coupled check -> Gate 4
Run only the approved case within its limits. Verify learner startup, collection, replay warmup, real updates, policy replacement and clean completion. Record logs, timing, resource usage and checkpoint-save results. Do not perform end-to-end interruption/resume qualification.
Gate 4: present results for user review. If fixes or another coupled run are needed, propose the changes and obtain approval for a new bounded run before proceeding; do not automatically repeat or extend the campaign.

### 5. Final checks and handoff
Rerun affected checks and review the final diff against the minimal compatibility scope. Record reproducible build/launch instructions, evidence paths, checkpoint save/load test coverage, verified behavior versus expected workstation compatibility, unavailable workstation/performance checks and exact operator verification steps.
Explicitly state that end-to-end resumable training remains unverified and record remaining production-readiness limits. Read the task-finalization guide before checking acceptance criteria or completing the task.

### Stop rules throughout
New package installations, external solver edits, increased allocation/run/storage budgets, or proposed scientific-setting changes require renewed user approval. Scientific-setting changes remain outside the approved compatibility scope unless explicitly agreed. Unexpected failures must not be worked around by weakening validation, comparison rules or checkpoint/build identity checks.

Gate1 approved: use Re550 level1 / STEP2000000 flow and supplied 11-bin mapping, scoring and PI references. Execute only the approved stage2 inspection/test work, then stop at Gate2. Submit equivalent sbatch requests (rather than interactive salloc) with unchanged account/partition/CPU/RAM/GPU/time limits; record scripts, submission IDs, input validation and resource evidence under /home/gridsan/hcairney/tmp/channel-sgs-task045-gate1-9Kzzy2/gate2/. Complete CPU suite once; no automatic retry. GPU inspection only, with preserved assigned visibility and no native GPU kernels/CFD. Enforce aggregate4GiB scratch and64MiB retained evidence bounds. No package installs, production builds or external edits. Keep To Do until implementation as already specified.

Gate2 proposal of record: see /home/gridsan/hcairney/tmp/channel-sgs-task045-gate1-9Kzzy2/gate2/gate2.md for exact build commands, evidence and conditional sequence. User approval is still required. First correct the assistant test wrapper to short node-local scratch and recheck failed groups/file-size-limit behavior without changing assertions. If unresolved, stop. Proposed next resources are CPU8CPUs/32G/2h and standaloneGPU4CPUs/16G/oneVolta/20min, with16GiB scratch+512MiB logs. No installs or original external source edits proposed: use upstream JSON build-tree export and a source-only isolated solver copy. Preserve original CUDA12.4/sm80 defaults, strict arithmetic and build/checkpoint validation; add only opt-in cluster policy and scheduler ownership checks. No CFD until a separate Gate3 approval.

Gate2 APPROVED by user. Execute failed-group recheck first with direct pytest and a short node-local TMPDIR (no custom Python test runner). Proceed only if those failures clear. Use salloc --no-shell with the approved CPU resources and direct srun steps so test/build commands are independently reproducible. Retain the110min deadline and release early; no budget extension/replacement. Implement in small regression-first slices: explicit named CUDA profile/build identity, then Slurm UUID ownership, then opt-in build/launch documentation. Clean native/adapter and isolated solver/common builds follow. Run bounded native GPU checks only after successful build; final complete CPU suite and evidence precede Gate3 handoff.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Gate 1 reached: read-only inspection of build, launch/checkpoint paths, available production inputs, tool paths and scheduler limits. Evidence/approval proposal: /home/gridsan/hcairney/tmp/channel-sgs-task045-gate1-9Kzzy2/gate1.md. No jobs submitted, packages installed, source/configuration/external solver edits, native builds or GPU/CFD execution. Keep To Do per the existing gated plan until implementation begins.
Candidate (not selected): Re550 level1, artifacts/production-actor.json, mesh/level1/restart.mles, initial_condition/level1_dsm/result.02000000.sles (header STEP2000000/TIME148.9814086105636); actor metadata pi5/5-8-8-1/ReLU, eta critic. Full identities/geometry/actor validity and flow suitability remain pending. Current live draft instead expects an unavailable STEP3000000 precursor and million-step schedule, so it must not be launched. Mapping, prepared reference and PI-controller reference are missing at configured paths; ask user for intended files/bin choice rather than substituting the available 11-bin configuration. Raw Re550 DNS profile exists.
Gate 1 proposed allocations, awaiting approval: debug-cpu/default_group, 1 node/1 task/4 CPUs/8G/60min/no GPU for complete CPU suite with README environment and optional external-header host writer tests; debug-gpu/default_group, 1 node/1 task/2 CPUs/8G/one gpu:volta/10min for device/visibility/toolchain inspection only. Aggregate ceiling 4GiB scratch plus64MiB retained logs/reports; zero CFD steps, no builds/native kernels, no fallback/retry/extension without approval. Exact request commands, checks and evidence ownership are in gate1.md.
Likely smallest change areas: explicit cluster build/dependency configuration; narrow CUDA inspection/device policy preserving original sm_80/CUDA12.4 checks and PTX coverage; Slurm-assigned device visibility handling preserving ordinary launches; focused checkpoint/save/load regression review. Cluster candidate CUDA12.9.41, GCC13.3, CMake3.28.3, site OpenMPI4.1.8 are present on login node only. MPI links UCX from a CUDA12.6-tagged path and JSON has source CMake templates but no generated package config: investigate rather than claiming consistent dependencies or installing. No workstation/performance/readiness claim; end-to-end interruption/resume remains outside scope and unverified here.

User approved Gate1 CPU and GPU-inspection allocations exactly as proposed, accepted Re550 level1 with the available STEP2000000 starting flow, and agreed this task should use a very short smoke. User supplied intended inputs: artifacts/level1-power-law-bins-11.json, artifacts/reference.json, reference/Re550/profiles/Re550_pi_controller_ref.txt. This explicitly selects the supplied 11-bin mapping, not the previously missing filename. Preliminary read-only inspection confirms all three files exist; mapping and scoring reference declare identical mesh_identity sha256:31da0b67a6cb23e687a739619326be109ccf91f8b231cdff5ff2d0d368fd7e34 and population_count133120. Mapping declares11 bins. This is internal metadata agreement, NOT validation against the actual mesh or input integrity. PI reference begins with a wall-normal-coordinate/streamwise-velocity two-column table. Full input/units/identity validation remains pending in the approved CPU environment.
Approval permits the bounded environment/test inspection leading to Gate2, not package installations, external edits, production builds or CFD. Exact short-smoke schedule, finite resource/storage limits and launch still require Gate3 review; no coupled run has been authorized. No allocations submitted in this acknowledgement.

Beginning approved Gate2 environment/test inspection; no production implementation is authorized yet. sbatch uses the same resources as approved salloc proposals and releases allocations automatically at script completion.

Approved stage2 jobs submitted with unchanged resource limits: CPU6140715 (debug-cpu,4CPUs,8G,60min) is running full pytest once plus read-only input/tool validation; GPU6140717 (debug-gpu,2CPUs,8G,oneVolta,10min) completed in3s on d-7-5-1 and released. GPU assigned UUID GPU-af0a01fe-fd4e-0ebe-1d1e-22a5448c6189, physical index0, PCI86:00.0, TeslaV100-PCIE-32GB, capability7.0, driver580.178.04, total32768MiB/free32495MiB, reported used0MiB/utilization0%, no listed compute processes. Slurm supplied CUDA_VISIBLE_DEVICES as that UUID; preserved unchanged. No kernels or CFD.
Inspection evidence under gate2/: inherited solver ldd lacks libcudart.so.12; explicit CUDA12.9/MPI4.1.8/UCX/PMIx environment resolves dependencies. Site UCX CUDA plugin links driver libcuda.so.1/libnvidia-ml, not a separate12.6 cudart. Inherited ucx_info -v failed with undefined symbol ucs_cpu_vendor_name (mixed library resolution); explicit-environment version check is queued within the already-approved CPU job. Existing solver contains33sm70 ELF units and33matchingPTX units, but remains stale/unqualified for this checkout. No installations, source changes or external edits.

Gate2 reached and stopped for approval. Both approved allocations are released; no package installs, production builds, external source edits, CFD, test weakening or retries occurred. Gate2 evidence and exact proposed build/changes/budgets: /home/gridsan/hcairney/tmp/channel-sgs-task045-gate1-9Kzzy2/gate2/gate2.md.
CPU6140715 completed its one full-suite attempt:2093passed,71failed,205skipped in1528.09s; job27m05s/exit1, step MaxRSS1243720KiB. Failure audit:50direct AF_UNIX path errors,14native output-path errors (including masked negative-test assertions),5restart-controller downstream failures whose saved baseline logs show the same socket error, and2diagnostic forced-write-failure checks whose one-byte RLIMIT_FSIZE did not prevent writes on shared scratch (files4121/3443bytes). The long shared TMPDIR was an assistant wrapper mistake, not justification to relax repository limits. For the two write-error checks, filesystem behavior is suspected but remains unverified; no source defect/fix is assumed. Proposed short node-local TMPDIR correction and failed-group/file-size sanity checks require approval before retry; stop if they remain unresolved. Full CPU readiness remains blocked. All205skips are expected unconfigured native GPU/device binaries:112native_gpu+22native_local+27collector+23collection_bridge+21rows_bridge. No missing numerical packages/compiler/external-host-writer skips.
Read-only input checks PASSED: actual level1 mesh SHA31da0b67... matches supplied11-bin mapping and scoring reference,133120cells, all bins nonempty; scoring source matches migrated raw DNS bytes/arrays; selected production actor passes artifact/weight/contract/provenance loader checks (pi5/5-8-8-1/ReLU, eta critic); flowSTEP2000000/TIME148.9814086105636; PI reference257finite/increasing rows over[-1,1]covers actual mesh y. Full per-file SHA256/size records: inputs.log. This does not qualify physical settings/actor fit quality or replace future actual case admission/preparation. pip check passed; project Python3.12, torch2.15.0+cpu,numpy2.5.4. Supervisor peak observed scratch185154036bytes/evidence5430433bytes stayed below4GiB/64MiB caps.
GPU6140717 inspected V10032GB/CC7.0/driver580.178.04 and preserved scheduler-provided UUID; no kernels. Consistent proposed tools: explicit CUDA12.9.41/nvcc+cuobjdump,systemGCC13.3/CMake3.28.3/OpenSSL3.0.13,siteOpenMPI4.1.8 with UCX1.18.1 built using12.6headers. Explicit runtime paths resolve UCX undefined-symbol and missing-cudart inherited-shell problems; explicit ucx_info and mpicxx checks passed. UCT/UCM CUDA plugins depend on driver APIs; unused perftest helper uses libcudart.so.12, with no absolute12.6runtime in inspected ELF dependencies. Actual MPI/GPU execution remains untested. Existing33sm70+matchingPTX executable remains stale/unqualified for this checkout.
Gate2 proposal (NOT APPROVED): first correct test scratch/recheck failures; then focused regression-first named opt-in txe1_cuda129_sm70 profile preserving default CUDA12.4/sm80/PTX/device checks, pin profile/inspector identity in build/checkpoint associations, validate Slurm one-GPU UUID ownership without overwriting visibility, add explicit cluster build/launch configuration and focused checkpoint save/load coverage. No arithmetic/scientific change, identity bypass or old-run migration. No package install needed: configure existing JSON3.11.3 build-tree package without cmake --install. Propose fresh source-only solver copy, excluding old objects/archives/executables, and rebuild native/adapter plus common/core/common GPU libraries and charles_ig_gpu under explicit matching settings; original external tree untouched. Stop if external edits are needed.
New budget approval requested: CPU debug-cpu/default_group1node/1task/8CPUs/32G/2h (max4compiler jobs,110min work deadline; failed-group checks then builds/focused checks/one complete post-change CPU suite); GPU debug-gpu/default_group1node/1task/4CPUs/16G/oneVolta/20min (15min native-test work deadline,existing comparison rules,2GiB total device-use cap including context). Aggregate new16GiB build/copy/test scratch +512MiB retained logs/reports, including short local /tmp scratch; no automatic retry/extension. Zero CFD steps. Exact CMake/make commands and native test selection are in gate2.md. After approved implementation/build/native checks, stop at Gate3 for exact short coupled-run approval. End-to-end interrupted/resumed training and direct workstation/performance verification remain unverified.

User explicitly approved the FULL Gate2 proposal. Begin the conditional stage3 implementation/build work: first ordinary pytest failure-group recheck using short node-local scratch, with all assertions unchanged. If unresolved failures persist, stop before production implementation. CPU budget1node/1task/8CPUs/32G/2h with110min work deadline; native GPU budget1node/1task/4CPUs/16G/oneVolta/20min with15min work deadline and2GiB total device-use cap. Aggregate16GiB scratch/build/copy and512MiB logs. No installs, edits to original external source or CFD; source-only solver copy permitted. Stop at Gate3 before any coupled run. Evidence root: /home/gridsan/hcairney/tmp/channel-sgs-task045-gate1-9Kzzy2/gate3/.

Approved CPU allocation6140910 granted on d-5-1-1 (8CPUs/32G/2h). Site salloc help omits --no-shell, so salloc owns a bounded6600s sleeping command; tests/builds use direct srun steps, and the allocation will be released early. Failure recheck is ordinary pytest with71retained node IDs and short node-local TMPDIR=/tmp/sgs45-6140910; file-size-limit sanity check precedes it. No production source edits before this baseline clears.

All71previously failed tests passed unchanged in211.73s on short local scratch; local RLIMIT_FSIZE sanity check passed. Conditional baseline gate cleared. Started approved clean JSON build-tree/native/adapter build followed by source-only isolated solver/common build in allocation6140910. No original external source edits or arithmetic changes. Commands are direct CMake/make in gate3/build.sh; build output gate3/build.log.
<!-- SECTION:NOTES:END -->
