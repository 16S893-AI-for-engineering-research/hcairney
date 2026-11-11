---
id: TASK-082
title: Share workstation and TXE1 build profiles and rebuild locally
status: Done
assignee:
  - '@pi'
created_date: '2026-11-11 04:06'
updated_date: '2026-11-11 04:25'
labels: []
dependencies: []
ordinal: 80000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Pulled solver defaults target TXE1 and cannot be used unchanged on the workstation. The user approved shared tracked profiles, an ignored local selection, and compilation/linking here, without solver execution or changes to existing run configurations and historical binaries.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Workstation and TXE1 share tracked build rules with explicit profile selection and clear missing/unknown-profile errors
- [x] #2 Native and solver settings agree; conflicting cached settings and solver profile switches are guarded
- [x] #3 Focused tests cover profile selection, nested Makefiles, and build safeguards; both machines have documented instructions
- [x] #4 Workstation native libraries and in-source solver compile and link, with no changes to old configurations or historical executables and no solver launch
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect build rules and local toolchain; preserve old executable identities.
2. Add test-first shared machine profiles, local selection, and native configuration helper with mismatch checks.
3. Document workstation and TXE1 workflows and run focused regression tests.
4. Compile/link native libraries and in-source solver with explicit checkout/build paths; inspect resulting dependencies and CUDA targets without launching.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented tracked workstation/TXE1 profiles, shared Make settings, ignored charles/Makefile.local selection (workstation here), configure_native.py using that same selection, native cache/profile mismatch checks, per-directory solver toolchain stamps, and safe recursive cleaning. Updated root/source READMEs and docs/build-charles.md for both machines.
Verification: .venv/bin/python -B -m pytest -q tests/test_build_profiles.py tests/test_cuda_profiles.py tests/test_cma_solver_wiring.py -> 28 passed. A separate optional CMA native-configuration test was skipped because Python cma is absent; dependencies were not modified. TXE1 settings were exercised through nested Makefile inspection tests, not compiled on this workstation.
Built fresh build/native-workstation/libchannel_sgs_native.a and libchannel_sgs_adapter.a, then charles/src/BFM_RL_HC_TEST/charles_ig_gpu.exe with explicit CHANNEL_SGS_ROOT/BUILD. Initial build attempts caught and fixed the parent-directory core archive guard and workstation MPI include layout, each with regression tests. One foreground build exceeded its command timeout; the subsequent supervised incremental build completed with exit 0. Final repeat native and solver builds also returned 0.
Build evidence: build/workstation-build-logs/ contains native configure/build logs, solver build logs/status, ldd output, ELF/PTX listings and checksums. All shared libraries resolve; 36 matching sm_80 ELF/PTX units passed workstation CUDA requirements; CMA bridge create/apply/destroy symbols are linked. Native strict arithmetic flags retained. Solver SHA256: 24bf92852172d0de5370ec01f139dc1457c936595b3c63a15f6fba1e38f9fead.
All six historical build/*.exe hashes match the pre-build manifest; existing configs have no diff against the starting commit. Existing build/native libraries were not overwritten. No solver/GPU execution or runtime device query was performed. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added shared, tested workstation/TXE1 build profiles and documented both workflows. Compiled and linked fresh workstation native libraries and the in-source solver successfully; 28 focused tests passed, all dependencies resolved, and 36 matching sm_80 ELF/PTX units were inspected. Historical executables and existing configurations remain unchanged. No solver execution; cluster compilation remains untested here.
<!-- SECTION:FINAL_SUMMARY:END -->
