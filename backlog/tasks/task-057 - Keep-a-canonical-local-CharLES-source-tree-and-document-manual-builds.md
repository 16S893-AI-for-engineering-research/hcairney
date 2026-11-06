---
id: TASK-057
title: Keep a canonical local CharLES source tree and document manual builds
status: In Progress
assignee:
  - '@pi'
created_date: '2026-11-06 01:01'
updated_date: '2026-11-06 01:01'
labels: []
dependencies: []
ordinal: 60000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user wants one in-repository CharLES source tree with its executable built beside the source, rather than copying source for each build. Rebuilds may invalidate old-run restart checks; those checks should remain. Copy source only, preserve external sources and historical builds, and provide manual TXE1 compilation instructions without compiling or launching anything or migrating existing run configurations.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 charles/ contains the selected solver, common code and Makefiles, verified identical to the recorded 562-file source snapshot with no copied binaries or settings stamps
- [ ] #2 Generated CharLES build files are excluded from Git while source files remain visible
- [ ] #3 Documentation gives manual TXE1 allocation, dependency configuration, native build, solver build, rebuild and executable selection instructions, with no build or launch performed
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the exact recorded source-only solver/common/Makefile bundle into charles/ and verify all 562 hashes.
2. Add scoped generated-file exclusions and local-source provenance/build documentation using the existing validated TXE1 recipe.
3. Verify source integrity, Git exclusions and documented paths/commands without compilation, allocation or solver launch; preserve existing configurations and historical outputs.
<!-- SECTION:PLAN:END -->
