---
id: TASK-5
title: Spike batched callback ownership and error handling
status: Done
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-06 22:03'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-4
references:
  - implementation_guide.md
modified_files:
  - DECISIONS.md
  - README.md
  - bindings/python_module.cpp
  - benchmarks/task-5-callback-overhead.json
  - docs/task-5-callback-spike.md
  - python/channel_rans/__init__.py
  - python/channel_rans/_snapshot_spike.py
  - scripts/benchmark_callback_spike.py
  - tests/python/test_binding_contract.py
  - tests/python/test_callback_spike.py
  - tests/python/test_snapshot_spike.py
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 3.3; 7 early gate.

The future flow-dependent closure needs a safe batched Python boundary before substantial integration.

Resolved spike decisions: the synchronous toy callback receives a synthetic cell-major `(N, F)` native-endian, C-contiguous NumPy `float64` batch as a borrowed read-only view valid for the callback invocation. Python may read it for inference and may retain an explicit owned copy, but must not retain the borrowed view or an object sharing its memory. The callback returns a strict native-endian, C-contiguous NumPy `float64` array of shape `(N,)`; C++ validates the complete return and immediately copies it into C++-owned storage before commit. Read-only is a documented correctness contract, not a security boundary against hostile Python code. Any field returned for retention is independently owned.

Callback overhead will be measured across the representative toy sweep `N = 64, 128, 256, 512, 1024`, with environment, warm-up, repetitions, median and spread recorded. The sweep has no throughput gate and does not select a production mesh or claim CFD performance.

Scope guard: use synthetic feature columns and validate only shape, dtype, order and finiteness; do not choose physical action bounds. Preserve synchronous GIL safety, transactional error propagation and a narrow toy snapshot feasibility check. Production feature meanings, replay schemas, parameter-noise machinery, callback/Picard timing, under-relaxation and coupled convergence remain owned by later tasks, including D18/TASK-32/TASK-43/TASK-44. Add focused tests for the stated behavior; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A private toy harness invokes one synchronous callback with a synthetic cell-major `(N, F)` native-endian, C-contiguous NumPy `float64` batch exposed as a callback-lifetime borrowed read-only view; Python can use it for inference or retain an explicit owned copy.
- [x] #2 The callback must return an exact native-endian, C-contiguous NumPy `float64` array of shape `(N,)` containing only finite values; C++ performs no implicit conversion, validates the complete return, copies it into C++ ownership before commit, and exposes only independently owned retained output.
- [x] #3 Explicit GIL scopes release around toy pure-C++ work and reacquire for the callback; callback exceptions and invalid return type, shape, dtype, byte order, layout or values propagate without success marking, candidate-field commit or partial acceptance.
- [x] #4 A tiny independent evaluation-mode PyTorch snapshot passes zero-noise parity, parameter/buffer non-aliasing and live-learner mutation-isolation tests under `torch.inference_mode()` without implementing production exploration or replay.
- [x] #5 Callback overhead is measured reproducibly for `N = 64, 128, 256, 512, 1024` with environment, feature count, warm-up, repetitions, median and spread recorded; results are labeled toy-only, have no throughput gate and do not select a production mesh.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 The callback spike remains a private/test-only boundary, is clearly separated from the existing dtype probe and production solver APIs, and introduces no Python dependency when `CHANNEL_RANS_BUILD_PYTHON=OFF`.
- [x] #2 The agreed shape, dtype, order, ownership, lifetime, copying, GIL and exception rules are documented, and DECISIONS.md D19 records the resolved ownership contract and representative toy benchmark sweep while leaving D18 open.
- [x] #3 Focused tests cover valid inference/copy use, non-aliasing retained output, every stated callback rejection class, exception propagation, transaction atomicity, GIL behavior, zero-noise snapshot parity and live-mutation isolation.
- [x] #4 A reproducible benchmark artifact reports the complete toy sweep and methodology without a pass/fail performance threshold or CFD-throughput claim.
- [x] #5 Fresh Debug and Release editable installs pass the Python suite, and fresh Python-disabled Debug and Release builds pass CTest plus dependency, strict-build and fast-math checks.
- [x] #6 No production feature schema, physical action bound, replay contract, parameter-noise implementation, nonlinear callback schedule, under-relaxation rule or coupled convergence criterion is introduced by this task.
- [x] #7 All acceptance criteria are supported by reviewable software-contract evidence; no callback, snapshot or benchmark result is represented as numerical verification or physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Re-establish the TASK-4 baseline by running the existing Python tests and inspecting the optional-extension build path, keeping the current strict dtype probe separate from the new callback spike.
2. Add focused failing Python tests for a private toy callback harness: one invocation receives a synthetic cell-major `(N, F)` native-endian, C-contiguous `float64` batch whose NumPy writable flag is false, and a valid callback returns a strict finite `(N,)` array.
3. Implement the minimum pybind11/C++ toy harness with explicit synchronous GIL scopes: release the GIL around simulated pure-C++ work, reacquire it for the single batched Python callback, and introduce no threaded callback execution or production solver API.
4. Enforce the agreed ownership transaction: treat the input as a callback-lifetime borrowed view, validate the entire callback return without implicit conversion, copy it into C++-owned candidate storage, and commit/return only an independent owned field after validation succeeds.
5. Exercise rejection and atomicity paths for callback exceptions and wrong return type, shape, dtype, byte order, contiguity or finite values; verify no success marking or candidate-field commit occurs, returned arrays do not alias callback storage, and owned Python copies of input data remain usable independently.
6. Add a narrow test-only PyTorch snapshot check using a tiny module with parameters and a buffer: create an independent zero-noise copy, put it in evaluation mode, run under `torch.inference_mode()`, and verify parity plus isolation from subsequent live-model mutation. Do not implement TASK-32 exploration, persistence or replay behavior.
7. Add a reproducible toy benchmark for `N = 64, 128, 256, 512, 1024`; record platform/runtime context, feature count, warm-up, repetitions, median and spread, and clearly label results as callback-spike overhead with no production threshold or CFD-throughput claim.
8. Document the callback shape, dtype, order, lifetime, copying, GIL and exception contract and update D19 with the resolved ownership rule and toy benchmark evidence, while leaving D18 and the production feature/schedule decisions open.
9. Run focused pytest checks in fresh Debug and Release editable installs, rerun fresh Python-disabled Debug and Release CMake/CTest checks, inspect dependency and fast-math boundaries, and record software-contract evidence without claiming numerical verification or physical-model validation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Established the pre-change Python baseline in the existing development venv: 8 tests passed and the build-info test failed because the imported TASK-4 artifact was stale and lacked build_testing; this was not a source regression.

Completed a red-green slice for the private callback and snapshot contracts. Added focused tests that initially failed on missing private APIs, then implemented a synchronous C++ harness with explicit GIL release/reacquisition, strict no-conversion return validation, transactional C++ copying/commit, independently owned output, and a private deep-copied evaluation-mode zero-noise snapshot helper. The 14 focused tests now pass.

Final verification: fresh Debug and Release editable installs each passed all 24 Python tests via `PYTHON=/home/hcairney/miniforge3/envs/channel-rans-dev/bin/python ./scripts/check_python_builds.sh build/task-5-python-clean`. Fresh Python-disabled Debug and Release builds each passed all 5 CTests via `./scripts/check_clean_builds.sh build/task-5-standalone-clean`; its dependency-cache, strict C++17, and fast-math inspections passed. `git diff --check` passed.

The final Debug toy benchmark used F=4, 100 warm-ups and 1000 measured invocations for N=64,128,256,512,1024. Median latencies were 48.596, 69.3095, 104.8765, 165.5045 and 330.486 microseconds; IQRs were 3.7745, 7.5945, 29.45275, 55.21775 and 116.8945 microseconds. The artifact explicitly has no performance gate and makes no production-mesh or CFD-throughput claim.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented a private, synchronous pybind11 callback harness with callback-lifetime borrowed read-only feature views, strict exact-array return validation, explicit GIL handling, transactional C++ ownership and independent retained outputs. Added the isolated evaluation-mode zero-noise PyTorch snapshot check, complete rejection/atomicity tests, reproducible full-sweep benchmark artifact, and D19/README contract documentation while leaving D18 production choices unresolved. Verified all 24 Python tests in fresh Debug and Release editable installs and all 5 CTests plus dependency, strict-build and fast-math inspections in fresh Python-disabled Debug and Release builds. This is software-contract evidence only, not numerical verification or physical-model validation.
<!-- SECTION:FINAL_SUMMARY:END -->
