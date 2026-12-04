---
id: TASK-044
title: Restore CPU test portability on the Slurm cluster
status: Done
assignee:
  - '@codex'
created_date: '2026-11-03 05:24'
updated_date: '2026-11-03 05:35'
labels: []
dependencies: []
type: bug
ordinal: 47000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The new checkout uses Python 3.12, GCC 13 and OpenSSL 3. Targeted CPU runs exposed strict-build failures, pretraining settings leaking into later tests, virtual-environment interpreter paths being dereferenced during launch, and socket/ready-file test portability issues. User approved narrowly scoped fixes and CPU regression runs only; no installations or GPU/CFD changes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Affected C++ tests compile with strict warnings and retain existing hashes and transport behavior.
- [x] #2 Pretraining restores caller PyTorch settings after success and failure.
- [x] #3 Live and precursor launches retain virtual-environment interpreter paths while executable identity checks remain intact.
- [x] #4 Socket and ready-file tests do not depend on long pytest paths or partially published files.
- [x] #5 Affected CPU tests are rerun in a scheduler allocation and results and remaining limits are recorded.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add focused regressions for caller PyTorch settings and symlinked Python launch paths; reproduce failures in a CPU allocation.
2. Restore settings with exception-safe cleanup, preserve launch symlinks, and update native streaming hashes to OpenSSL EVP without changing wire formats.
3. Fix the lifecycle loop, publish test ready files atomically, and use short-lived socket directories independent of pytest paths.
4. Treat existing third-party headers as system includes without installing or relaxing project warnings.
5. Rerun affected CPU groups, retain logs, and report limits; leave CUDA/CFD and scientific settings unchanged.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added regressions first: six caller-state cases and six interpreter-path cases reproduced the settings/path defects. Corrected an initial test entry-point import and reran the live-path regression to confirm the intended failure.
Implemented exception-safe PyTorch restoration; preserved launch symlinks with resolved-binary hashing unchanged; replaced incremental SHA256 calls with checked EVP calls, retaining 4096-byte chunk reads and frame layout; fixed the lifecycle reference, test ready-file publication, and independent short socket path.
No packages installed. CPU allocation 6139994 used system GCC 13 and existing JSON/fmt headers through CPLUS_INCLUDE_PATH (not CPATH), with strict project warnings intact. New focused checks: 39 passed. Affected Python groups: 263 passed in 153.62s. Affected host C++ groups: 302 passed in 238.56s. Logs: /home/gridsan/hcairney/tmp/channel-sgs-task044-9hnnub6x/. README records environment setup. Full suite, GPU/CFD runs, old-machine execution and performance benchmarks were not run.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the approved CPU portability fixes without installing packages or changing numerical/GPU settings. New regressions reproduced settings leaks and symlink dereferencing before the fixes. In Slurm CPU allocation 6139994, 263 affected Python/workflow tests and 302 host C++ tests passed (565 total); strict project warnings and existing checksum/wire comparisons remain enabled. README documents reproducible compiler/header setup. Full-suite, GPU/CFD and old-machine performance verification remain outside this bounded run.
<!-- SECTION:FINAL_SUMMARY:END -->
