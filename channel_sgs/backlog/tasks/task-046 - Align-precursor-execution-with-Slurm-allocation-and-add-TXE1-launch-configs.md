---
id: TASK-046
title: Align precursor execution with Slurm allocation and add TXE1 launch configs
status: Done
assignee:
  - '@pi'
created_date: '2026-11-03 19:50'
updated_date: '2026-11-03 20:07'
labels: []
dependencies: []
ordinal: 49000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Precursor execution still accepts workstation GPU indices inside Slurm and existing level2 DSM precursor settings contain workstation paths. User approved shared allocation checks, a precursor wrapper, and a new minimally changed TXE1 config copy. Only CPU-only tests (debug-gpu, no GPU, 1 node/task, 4 CPUs, 16 GiB, 15 minutes) and a separate GPU preflight (one Volta, at most five minutes) are approved; no CFD, integration run, or prepared-run consumption. Copied level2 mapping/reference artifacts were validated by the user. Production partition/time remain unselected and must be explicit at submission.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Precursor uses the shared single-GPU Slurm UUID policy, rejecting manual selections and invalid allocations while preserving workstation behavior and existing capability/memory/idle guards.
- [x] #2 Precursor Slurm wrapper validates allocation before consuming a prepared root, runs only precursor-run, records resource/allocation evidence, and cleans up owned processes and scratch without automatic retry.
- [x] #3 Fresh TXE1 config directory changes only run identity/output, cluster MPI/solver and human-input paths, and removes manual GPU selection; scientific settings and original directory stay unchanged.
- [x] #4 CPU-only regressions and approved allocated GPU preflight pass with retained evidence; no solver launch or prepared-root consumption occurs during task validation.
- [x] #5 Documentation explains preparation/submission, explicit production resource selection, one-shot semantics, and verification limits.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a failing CPU fixture reproducing precursor acceptance of a manual GPU inside Slurm, then use the shared allocation helper and cover workstation/invalid allocation/resource guards.
2. Add a precursor-only wrapper with explicit submission resource choices, early allocation/config checks, scoped observations, bounded execution and owned scratch/process cleanup; exercise it with CPU stubs.
3. Copy only the requested precursor directory to a TXE1 variant, changing only identity and machine paths/GPU selection; test exact preservation of other settings.
4. Run focused regressions and CPU-only suite within one approved 15-minute allocation (debug-gpu, no GPU, one node/task, four CPUs, 16 GiB).
5. Run only device/allocation/build preflight in a separate one-Volta allocation of at most five minutes, without preparing or consuming a run. Record evidence and documentation; no CFD.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
CPU allocation 6144931 (debug-gpu, no GPU, 4 CPUs/16 GiB/15 minutes). Baseline allocation/monitor tests passed. New CPU fixtures reproduced seven expected precursor policy failures; changed precursor preflight to call shared allocated_gpu_selection before any device query. Red/green logs retained under artifacts/task046/.

Focused CPU regression passed (allocation policy, precursor preparation/monitoring, wrapper stubs, exact config preservation, process supervisor and resume GPU policy). New wrapper has no production partition/time default; checks sufficient remaining allocation time before one-shot invocation and records UUID-scoped GPU/storage/cgroup observations. Full ordinary CPU suite started in the same allocation. No real preparation or solver launch performed.

Allocated GPU preflight 6144950 passed on d-7-5-2: V100 CC7.0, driver580.178.04, same UUID retained; Slurm job/step resource ID 1 differed from NVIDIA index 0 and was correctly accepted. Actual manual index was rejected. Configured root and started marker remained absent. Device/build/source hashes and allocation evidence in artifacts/task046/gpu-preflight.json; scratch archived and removed; job released. Initial broader CPU invocation omitted documented header includes/unset profile/local TMPDIR, causing setup errors; stopped step 6144931.4 and retained incomplete log. Corrected full suite running in same bounded CPU allocation, with documented native headers and short local scratch/failed-only retention. No assertions, thresholds or scientific settings changed.

Final verification: corrected complete CPU suite 2225 passed, 205 expected device skips, zero failures in 531.72s; focused suite 183 passed. CPU allocation stayed within approved 15m and no GPU TRES; explicitly released at ~14m45s after scratch absence check. GPU preflight allocation 6144950 completed in 2s and released. No allocations remain. Read-only actual cluster input/endpoint check passed (source STEP2000000 -> endpoint3000000), root remained absent. Original config directory unchanged from HEAD; shell syntax and whitespace checks passed. Final hashes/accounting/cleanup logs retained under artifacts/task046/. docs/task046-slurm-precursor.md records verification, the interrupted incorrect-environment attempt, intentional allocation cancellation, quota reading and limitations. No CharLES/precursor CFD, actual preparation or root consumption. No integration check or production launch approved/performed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Aligned precursor GPU selection with live training through the shared Slurm UUID policy; added a prepared-root TXE1 wrapper with early checks, observations and owned cleanup, a minimally changed separate level2 DSM cluster config, and submission/evidence documentation. Verified using 2225 passing CPU tests (205 expected device skips), 183 focused passes, actual allocated V100/build preflight including differing scheduler/NVIDIA indices and manual-selection rejection, and read-only input/endpoint checks. Both approved allocations released; no precursor CFD or prepared-root consumption. Initial misconfigured CPU invocation was stopped and transparently retained before the corrected complete pass. Production partition/time/memory and actual preparation/launch remain separate approvals.
<!-- SECTION:FINAL_SUMMARY:END -->
