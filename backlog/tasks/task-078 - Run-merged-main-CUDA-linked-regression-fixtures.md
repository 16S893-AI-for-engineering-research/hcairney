---
id: TASK-078
title: Run merged-main CUDA-linked regression fixtures
status: Done
assignee:
  - '@pi'
created_date: '2026-11-09 09:20'
updated_date: '2026-11-09 09:26'
labels: []
dependencies: []
ordinal: 77000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
User explicitly requests the 224 CUDA-linked fixture tests skipped during TASK-075 CPU validation. Use original merged checkout and pinned TXE1 toolchain; preserve sibling worktree, shared .venv, canonical artifacts and historical runs. No real CharLES execution, training, config changes or pushes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Fixture binaries built and hashed using original native build and pinned toolchain without changing canonical executable or libraries
- [x] #2 Exact 224 previously skipped cases executed in a one-V100 GPU allocation with explicit executable settings and aggregate results
- [x] #3 Results, skips or failures, cleanup and remaining real-solver approval boundary recorded
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect docs, job/build state and recorded skipped node IDs. 2. Build five fixture executables in CPU-only debug-gpu allocation; verify original artifact hashes. 3. Request separate one-Volta GPU batch allocation; preserve Slurm GPU selection; execute exact 224 IDs with maxfail=0 and passing-temp cleanup. 4. Archive evidence and owned scratch, report results; no automatic fixes or reruns.

5. First GPU run passed 220 but 4 cases discovered opt-in channel_sgs_adapter_test missing. Build this sixth supported fixture in another CPU-only allocation and run only those four skipped IDs in a separate GPU allocation; no code changes or assertion changes.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
CPU fixture build job 6198215 succeeded with pinned toolchain and unchanged canonical artifact hashes. GPU job 6198216 executed exact224: 220 passed, 4 skips in 38.16s, no failures. Four skips need channel_sgs_adapter_test sibling executable (tests/test_native_local.py). Completing build/configuration and running these4 only under existing user authorization.

Completed all224 unique requested cases. CPU build6198215 built five documented fixtures, GPU6198216: 220 passed/4 skipped in38.16s. Four cases needed supported sixth target channel_sgs_adapter_test; CPU build6198221 built it, separate one-Volta GPU6198222 ran only4 cases: 4 passed in0.67s. No failures or remaining fixture skips. Slurm GPU selection retained; Tesla V100-PCIE-32GB, driver580.178.04. Original executable/native archive hashes unchanged throughout, .venv and sibling untouched. Scratch archived/verified/removed and jobs released. Combined per-test summary:3402 passes/4 real-solver skips/1 user exclusion across separate runs. No real solver, training, pushes or config changes. Evidence: /home/gridsan/hcairney/ALD/channel_sgs-rebuild-backups/20261109T080842Z-2e30099/gpu-fixtures/REPORT.md; ../coverage-with-gpu.json.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
All224 previously skipped CUDA-linked regression cases passed on allocated V100 GPUs, with no remaining skips/failures. Built six supported fixture executables using pinned original-checkout toolchain without changing canonical solver/native archive hashes. Logs, exact node IDs, hashes, quota cleanup and aggregate per-test provenance retained outside checkout. Real CharLES execution/training remain approval-gated; no historical/config/shared-environment changes.
<!-- SECTION:FINAL_SUMMARY:END -->
