---
id: TASK-057
title: Keep a canonical local CharLES source tree and document manual builds
status: Done
assignee:
  - '@pi'
created_date: '2026-11-06 01:01'
updated_date: '2026-11-06 01:04'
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
- [x] #1 charles/ contains the selected solver, common code and Makefiles, verified against the recorded 562-file snapshot, excluding four extensionless compiled programs and two empty test outputs; no binaries or settings stamps are copied
- [x] #2 Generated CharLES build files are excluded from Git while source files remain visible
- [x] #3 Documentation gives manual TXE1 allocation, dependency configuration, native build, solver build, rebuild and executable selection instructions, with no build or launch performed
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Copy the exact recorded source-only solver/common/Makefile bundle into charles/ and verify all 562 hashes.
2. Add scoped generated-file exclusions and local-source provenance/build documentation using the existing validated TXE1 recipe.
3. Verify source integrity, Git exclusions and documented paths/commands without compilation, allocation or solver launch; preserve existing configurations and historical outputs.

Inspection found four extensionless ELF/Mach-O programs and two empty test.out files in the historical 562-file bundle. Exclude these six generated files; verify the remaining 556 files exactly, without changing source.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Created charles/ with 556 files hash-matching both the original external tree and recorded TASK-049 snapshot. Omitted four extensionless compiled programs and two empty outputs. Added scoped build-output exclusions, source provenance, docs/build-charles.md and links from README/boundary/TXE1 docs. Checks: all 556 hashes match; exact imported inventory; no ELF/Mach-O/archive signatures, objects, executables, outputs or symlinks; 558 source/docs files visible to Git; 11 generated paths ignored; all seven documented bash blocks pass bash -n; documentation links resolve; git diff --check passes. No allocation, compilation, launch, configuration migration, historical deletion or external modification. Preserved pre-existing README changes and unrelated plotting files.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added one canonical charles/ solver/common source bundle with in-place executable builds and scoped generated-file exclusions. Documented manual TXE1 allocation, dependency configuration, native-library compilation, CharLES linking, incremental/clean rebuilds and new-run executable selection in docs/build-charles.md. Verified all 556 imported files against both original and historical hashes, exact inventory and absence of copied binaries, 11 ignore cases, visibility of all 558 local source/docs files, shell syntax of seven command blocks, links and whitespace. No build or solver/GPU test was performed; external sources, old builds, run configurations and pre-existing user changes are preserved.
<!-- SECTION:FINAL_SUMMARY:END -->
