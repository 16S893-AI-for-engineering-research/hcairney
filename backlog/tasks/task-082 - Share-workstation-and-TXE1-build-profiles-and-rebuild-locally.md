---
id: TASK-082
title: Share workstation and TXE1 build profiles and rebuild locally
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-11 04:06'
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
- [ ] #1 Workstation and TXE1 share tracked build rules with explicit profile selection and clear missing/unknown-profile errors
- [ ] #2 Native and solver settings agree; conflicting cached settings and solver profile switches are guarded
- [ ] #3 Focused tests cover profile selection, nested Makefiles, and build safeguards; both machines have documented instructions
- [ ] #4 Workstation native libraries and in-source solver compile and link, with no changes to old configurations or historical executables and no solver launch
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect build rules and local toolchain; preserve old executable identities.
2. Add test-first shared machine profiles, local selection, and native configuration helper with mismatch checks.
3. Document workstation and TXE1 workflows and run focused regression tests.
4. Compile/link native libraries and in-source solver with explicit checkout/build paths; inspect resulting dependencies and CUDA targets without launching.
<!-- SECTION:PLAN:END -->
