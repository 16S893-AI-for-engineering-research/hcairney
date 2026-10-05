---
id: TASK-2
title: Create standalone C++ build and test scaffold
status: Done
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-05 22:30'
labels: []
milestone: m-0
dependencies:
  - TASK-1
references:
  - implementation_guide.md
  - DECISIONS.md
modified_files:
  - CMakeLists.txt
  - README.md
  - DECISIONS.md
  - .gitignore
  - cmake/RejectFastMath.cmake
  - include/channel_rans/Scaffold.h
  - src/Scaffold.cpp
  - tools/run_solver.cpp
  - tools/generate_reference.cpp
  - tests/cpp/core_smoke.cpp
  - tests/cmake/reject_fast_math.cmake
  - scripts/check_clean_builds.sh
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.1–3.2, 4.4, 7 (Phase 0), and 8; decision register: DECISIONS.md, D19.

Create the smallest standalone C++ scaffold on which the numerical tasks can build. It must establish the C++17/CMake/CTest dependency boundary without implementing configuration semantics, solver advancement, Python packaging, or physical-model behavior.

Decision cross-reference — D19 (Runtime and packaging):
- Preserve now: the core builds and tests without Python, PyTorch, MPI, or a learner; Python is optional; validation paths must not inherit fast-math.
- Resolve in TASK-2 with build evidence: the tested standalone OS/environment, compiler and CMake versions, the CMake minimum version justified by used features, and the adopted CMake target/output names. The current machine (RHEL 8.8, GCC 8.5.0, CMake 3.26.5, GNU Make 4.2.1) is a candidate tested environment, not yet a portability claim or agreed minimum.
- Leave unresolved for the named owners: JSON dependency/schema (TASK-3), Python/NumPy/PyTorch/pybind11 versions and packaging backend (TASK-4), callback copy ABI and benchmark cell count (TASK-5), and integrated qualification (TASK-39). Do not select these in this scaffold.

Proposed interface for review: adopt the guide's CMake targets `channel_rans_core`, `channel_rans_run_solver`, and `channel_rans_generate_reference`, the alias `channel_rans::core`, explicit CLI output names `run_solver` and `generate_reference`, and a default-OFF `CHANNEL_RANS_BUILD_PYTHON` boundary. Tool entry points remain non-solving scaffolds; runner configuration/dry-run behavior belongs to TASK-3 and completed numerical/artifact behavior belongs to TASK-11.

Scope guard: preserve the guide contracts and the m-0 gate. Add focused software/build tests for the stated behavior; their success is not physical-model validation. Proposed guide paths and commands become supported only when implemented and verified here, and README text must distinguish them from later-phase proposals.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 C++17 core, namespaced alias, standalone tool targets and CTest build without Python, PyTorch or MPI.
- [x] #2 Python bindings are optional and Debug/Release compile commands are inspectable; validation paths do not enable or inherit fast-math.
- [x] #3 A clean-build test and README distinguish available commands from proposed commands.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 The repository contains a minimal C++17 core target, `channel_rans::core` alias, two explicitly named standalone tool targets, and focused CTest smoke coverage; no configuration or solver behavior from later tasks is implied.
- [x] #2 Fresh Debug and Release builds configure, compile, and pass CTest with `BUILD_TESTING=ON` and `CHANNEL_RANS_BUILD_PYTHON=OFF` on the recorded tested environment, without discovering or linking Python, PyTorch, pybind11, NumPy, or MPI.
- [x] #3 Actual compile commands for Debug and Release are inspectable and contain no fast-math option; a focused negative check proves inherited fast-math is rejected rather than silently accepted.
- [x] #4 README commands have been executed from a clean checkout/build directory and clearly distinguish currently available standalone commands from proposed later-phase solver and Python commands.
- [x] #5 DECISIONS.md D19 records the evidenced standalone compiler/CMake/environment and adopted target interfaces while leaving JSON, packaging/library versions, callback ABI, and benchmark-size decisions unresolved under TASK-3, TASK-4, TASK-5, and TASK-39.
- [x] #6 All acceptance criteria are verified with reviewable build/test evidence, repository checks pass, and no scaffold test is described as numerical verification or physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Confirm the review choices and D19 ownership boundary before implementation: use the proposed target/alias/output names, default the Python option OFF, and treat the observed RHEL 8.8/GCC 8.5.0/CMake 3.26.5/Make 4.2.1 toolchain as a candidate tested environment rather than a broad support promise.
2. Start a test-first scaffold slice: add one focused C++ core smoke test and CTest registration, observe the missing-target/build failure, then add only the root CMake structure and minimal core API needed to make it pass. Require C++17 without compiler extensions and expose `channel_rans::core`.
3. Add minimal `channel_rans_run_solver` and `channel_rans_generate_reference` build targets with explicit `run_solver` and `generate_reference` output names. Keep them non-solving and avoid configuration, physics, output-schema, or artifact behavior owned by TASK-3 and TASK-11.
4. Add `CHANNEL_RANS_BUILD_PYTHON` as an isolated, default-OFF CMake boundary. Verify the OFF path performs no Python, PyTorch, pybind11, NumPy, or MPI discovery; leave the installable extension and packaging backend to TASK-4.
5. Add build-safety checks that reject inherited fast-math flags (including the supported compiler's spelling) and never add them. Enable compile-command inspection and test both a normal build and a deliberately contaminated configure so the guard itself is exercised.
6. Add a clean-build check that creates fresh Debug and Release trees, configures with testing ON and Python OFF, builds all scaffold targets, runs CTest, and captures the actual compile commands/flags. Keep this software evidence separate from numerical or physical validation.
7. Write README instructions for the exact verified standalone Debug/Release commands and tested environment. Clearly label later solver/configuration and Python commands as unavailable proposals, and document that enabling Python is deferred to TASK-4.
8. Run the clean-build and hostile-flag checks from clean directories, record exact tool versions and results, and update DECISIONS.md D19 in the same change with only the standalone decisions evidenced by TASK-2; retain the other unresolved D19 items and their owners.
9. Review the diff against all acceptance criteria and Definition of Done items, run formatting/static repository checks such as `git diff --check`, and record objective build/test evidence without making a physical-model validation claim.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented the standalone C++17 scaffold after confirming the initial missing-CMake red failure. Added the core/alias, explicitly named non-solving tools, CTest smoke coverage, default-OFF Python boundary, exported compile commands, inherited fast-math rejection with a negative test, and a reproducible clean Debug/Release build script.

Verification on RHEL 8.8 / GCC 8.5.0 / CMake 3.26.5 / GNU Make 4.2.1: `./scripts/check_clean_builds.sh` configured fresh Debug and Release trees, built all targets, and passed 4/4 CTests in each. Compile databases use `-std=c++17`, contain no fast-math flags, and CMake caches contain no Python/PyTorch/pybind11/NumPy/MPI discovery. Direct `CHANNEL_RANS_BUILD_PYTHON=ON` and `CXXFLAGS=-ffast-math` configuration checks failed with the intended diagnostics. `git diff --check` and `bash -n scripts/check_clean_builds.sh` passed. These are software/build checks, not numerical verification or physical-model validation.

Final verification reran the README Debug and Release command sequences from freshly removed `build/debug` and `build/release` directories: 4/4 CTests passed in each. The final clean-build script additionally checked strict `-std=c++17`, absence of fast-math and optional-dependency cache/link entries, then passed. Both non-solving executable outputs were exercised directly.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed the minimal standalone C++17/CMake/CTest scaffold with the adopted core alias and explicitly named non-solving tools. Added a default-OFF Python boundary, inspectable strict-C++17 compile commands, inherited fast-math rejection and negative coverage, reproducible clean Debug/Release checks, supported-command documentation, and the evidenced D19 standalone decisions while preserving downstream ownership. Verified on the recorded RHEL 8.8 toolchain by running the README Debug and Release builds and `./scripts/check_clean_builds.sh`; each configuration passed 4/4 CTests, and generated cache/link/compile commands passed dependency, extension, and fast-math inspections. These results establish software/build behavior only, not numerical verification or physical-model validation.
<!-- SECTION:FINAL_SUMMARY:END -->
