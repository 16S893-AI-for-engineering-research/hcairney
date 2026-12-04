---
id: TASK-4
title: Validate optional Python packaging and CPU dtype contract
status: Done
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-06 01:17'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-2
references:
  - implementation_guide.md
modified_files:
  - CMakeLists.txt
  - DECISIONS.md
  - README.md
  - bindings/python_module.cpp
  - constraints/python311-tested.txt
  - pyproject.toml
  - python/channel_rans/__init__.py
  - scripts/check_clean_builds.sh
  - scripts/check_python_builds.sh
  - tests/python/test_binding_contract.py
ordinal: 4000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.1–3.2; 8.

A standalone CMake success does not establish that the installed extension was rebuilt correctly.

Open decisions / blockers: D19 packaging backend (scikit-build-core is a proposal), exact versions and dependency pinning await the spike.

Scope guard: preserve the guide contracts and this milestone gate. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A clean documented `venv` + pip editable install uses scikit-build-core to build and import the `channel_rans` package and `_channel_rans` extension, then runs the Python pytest suite successfully in both Debug and Release configurations.
- [x] #2 The default `CHANNEL_RANS_BUILD_PYTHON=OFF` Debug/Release CMake builds and CTest suite remain clean and do not discover or link Python, NumPy, PyTorch, pybind11, scikit-build-core, or LibTorch.
- [x] #3 A clearly test-only binding hook round-trips a one-dimensional C-contiguous NumPy `float64` array through C++ `double` without silent casting, rejects unsupported dtype/layout and nonfinite values, and is exercised from an explicit CPU `torch.float64` tensor conversion; production callback ABI and ownership semantics remain deferred to TASK-5.
- [x] #4 The selected backend and exact tested Python, NumPy, PyTorch, pybind11, pytest, and scikit-build-core versions are recorded with the tested platform; package metadata uses documented compatible ranges where appropriate and a checked-in constraints file reproduces the evidenced Python environment.
- [x] #5 Documented clean rebuild commands select the extension build type and CMake flags, report the imported module artifact path and build configuration, and demonstrate that a standalone CMake rebuild is not treated as an installed-extension rebuild.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 `pyproject.toml`, the minimal `python/channel_rans` package, and the optional `_channel_rans` pybind11 target provide a standards-based editable install through scikit-build-core; the C++ core and standalone executables remain independently buildable.
- [x] #2 The extension links the existing C++ core through pybind11 and Python/NumPy only; PyTorch remains a Python development/learner dependency, no LibTorch linkage is introduced, and no learner, solver callback, GIL policy, or production array-ownership contract is implemented in this task.
- [x] #3 Focused pytest coverage verifies package/extension import, loaded-artifact and build-configuration reporting, strict NumPy `float64`/C++ `double` round trips and rejection cases, and explicit CPU `torch.float64` interoperability without changing PyTorch’s process-wide default dtype.
- [x] #4 Fresh isolated Debug and Release editable installs build the extension and pass the Python tests, while fresh Python-disabled Debug and Release builds pass the existing CTest and dependency/flag inspections, including fast-math rejection.
- [x] #5 README setup/rebuild instructions and the checked-in tested-version constraints are executable and distinguish supported pip/venv usage, optional use inside Conda, standalone CMake artifacts, and the extension artifact actually imported by Python.
- [x] #6 DECISIONS.md D19 records scikit-build-core, the tested dependency/tool versions, CPU-double policy, extension build/rebuild workflow, and evidence gathered here, while leaving callback copy ABI and broader portability unresolved under their existing owners.
- [x] #7 All acceptance criteria are supported by recorded commands and reviewable software/build evidence; repository checks pass and no packaging or dtype test is described as numerical verification or physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Establish the baseline and first red checks: run the existing clean standalone Debug/Release script, confirm `CHANNEL_RANS_BUILD_PYTHON=ON` still fails for the intended unimplemented boundary, inventory the active Python/toolchain, and draft focused pytest expectations for package import, build identity, and strict dtype behavior.
2. Add the minimum Python packaging metadata and `python/channel_rans` skeleton. Select scikit-build-core as the PEP 517 editable-build backend, declare compatible runtime/development dependencies, and add an exact tested-environment constraints file without making Conda mandatory.
3. Replace the Python-ON CMake failure with an isolated optional pybind11 module target that links `channel_rans::core`, installs into the Python package, records the requested build configuration and relevant flags for inspection, and introduces no Python or LibTorch dependency when the option is OFF.
4. Implement only the test-facing dtype probe agreed for this task: accept a one-dimensional C-contiguous NumPy `float64` array without force-casting, validate finite values in Debug and Release, pass values through C++ `double`, and return `float64`; reject wrong dtype, layout, shape, and nonfinite input. Keep it explicitly separate from the production callback ABI owned by TASK-5.
5. Add focused pytest tests for package and extension import, imported artifact path/build identity, successful dtype round trip and rejection cases, and conversion from an explicitly created CPU `torch.float64` tensor. Do not change the global PyTorch default dtype or add learner/gradient behavior owned by later tasks.
6. Create and exercise clean, isolated editable-install workflows for Debug and Release using documented scikit-build-core configuration. Ensure each workflow rebuilds and imports the intended artifact rather than reusing a stale extension, then run the complete Python test suite in each configuration.
7. Re-run fresh standalone Debug and Release builds with `CHANNEL_RANS_BUILD_PYTHON=OFF`; verify CTest, compile-command inspection, fast-math rejection, and absence of Python, NumPy, PyTorch, pybind11, backend, and LibTorch discovery/linkage.
8. Document the venv + pip reference workflow, optional use from an already activated Conda environment, dependency/version policy, Debug/Release rebuild procedure, loaded-artifact inspection, and the distinction between standalone and installed extension builds. Update D19 with only the decisions and tested evidence owned by TASK-4.
9. Review the implementation against the scope boundary and every acceptance/Definition-of-Done item, run repository consistency checks, and record exact commands, versions, artifact paths, and results as software/build evidence rather than physical-model validation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented scikit-build-core editable packaging with an optional pybind11 target linked only to the existing core. Added package/build identity reporting, a strict test-only NumPy float64/C++ double copy probe, CPU torch interoperability tests, exact direct constraints, clean Debug/Release install automation, README workflows, and the D19 resolution.

Evidence so far: clean Python 3.11.15 Debug and Release editable installs each reported the site-packages extension and passed 8 tests before the added endian case; rebuilt Debug/Release extensions then passed 9 tests each. Release `ldd` listed only libc/libm/libgcc/libstdc++ and no LibTorch/Python library. Fresh Python-disabled standalone Debug and Release builds passed all 5 CTests each, fast-math negative checks, and dependency/cache/link inspections.

Final validation: `PYTHON=/home/hcairney/miniforge3/envs/pycharles-sgs/bin/python ./scripts/check_python_builds.sh build/task-4-python-final` created fresh isolated Debug and Release venvs, removed shared CMake state first, installed the exact constraints, reported distinct imported site-packages artifacts/build identities, and passed 9/9 pytest cases in each configuration. `./scripts/check_clean_builds.sh build/task-4-final-standalone-2` created fresh Python-disabled Debug and Release trees and passed 5/5 CTests in each plus strict C++/dependency/link and fast-math inspections. `git diff --check` and shell syntax checks passed. This is software/build regression evidence only, not numerical verification or physical-model validation.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the TASK-4 packaging and dtype spike. Added scikit-build-core metadata, a minimal `channel_rans` package, and an optional pybind11 extension linked to the existing core while preserving Python-free standalone builds. Added imported-artifact/build reporting and a test-only strict 1D C-contiguous native NumPy float64 to C++ double copy hook with dtype, shape, layout, and finite-value rejection plus explicit CPU torch.float64 coverage. Added compatible dependency ranges, exact tested constraints, clean Debug/Release automation, README rebuild guidance, and the D19 resolution while leaving production callback ownership/GIL semantics to TASK-5. Fresh Python Debug/Release installs passed 9 tests each; fresh standalone Debug/Release builds passed 5 CTests each and dependency/fast-math checks.
<!-- SECTION:FINAL_SUMMARY:END -->
