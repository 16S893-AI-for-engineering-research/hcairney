---
id: TASK-009
title: Implement local GPU features and actor inference
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-26 03:49'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-008
references:
  - implementation_plan.md
type: task
ordinal: 9000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.4. Source: implementation_plan.md §§4, 7, and §8 Stage 2. User-approved scope clarification: standalone GPU features and actor evaluation; actual CharLES integration belongs to TASK-010.

Build a small project-local C++/CUDA library and standalone test executable that load TASK-008 snapshots and evaluate them on a GPU without invoking or linking CharLES. Accept device arrays representing solver fields, including supplied gradients of filtered velocity for pi10, or already prepared float32 features. Produce raw actor predictions and directly clipped C_S² actions for owned cells on a caller-supplied CUDA stream. This is the reusable component TASK-010 will call with actual solver arrays/stream, not a separate test-only model.

Own local pi5/pi10 arithmetic, native snapshot reading/validation, weight upload, supported dense MLP evaluation and bounded standalone CPU/GPU comparisons. Exclude real flow filtering, solver hooks/build integration, SGS application, flow advancement, critic execution, collection and arbitrary architecture support. TASK-010 connects existing CharLES velocity filtering/gradient operations and prepares filtered gradients whenever either configured model needs pi10. Inspect actor_cuda/rollout_cuda reference anchors in §7 only; do not depend on their implementation.

Session boundary: future implementation plus small deterministic CPU and standalone GPU tests with explicit budgets before execution. No source implementation or execution is authorized by this clarification. Solver builds and CFD checks require separate TASK-010 approval/budget. Review prerequisite handoffs and actual code before planning. Keep native code under channel_sgs/native; references remain inspection-only and legacy smarties unchanged. If native reader/features/inference cannot fit a focused session, stop and propose a split.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A small local C++/CUDA library and standalone test executable build and run without invoking/linking CharLES or depending on RANS/smarties files. CMake and host JSON/SHA-256 dependencies are explicitly declared/configured; no silent build-time downloads.
- [x] #2 An independent host reader validates the TASK-008 snapshot format, checksum, resource ceilings and actor compatibility before GPU eligibility; weights upload once per loaded snapshot. Malformed/incompatible/nonfinite snapshots fail before use. Standard JSON/crypto libraries are used rather than handwritten replacements.
- [x] #3 Device pi5/pi10 construction preserves the reference componentwise operation order, powf/logf, stabilization and conversion boundaries. Pi10 consumes supplied gradients of filtered velocity, not filtered gradients. The interface supports independent actor/critic feature needs, with filtered inputs required whenever either needs pi10, without deploying the critic.
- [x] #4 Float32 inference supports pi5/pi10 actors, relu/tanh and configurable widths/depth within TASK-008 deployment ceilings; default [8,8] alone is insufficient. Return raw predictions and directly clipped C_S² using serialized deployment bounds, never an additional square. Any proposed narrower support requires explicit agreement and pre-allocation rejection.
- [x] #5 A documented device-array interface uses actual inspected selected-solver field types/layouts without guessing or silent source-field pre-rounding, checks declared source precision, and accepts a caller-owned stream and fields. Local weights/work buffers have explicit ownership and lifetime. Normal evaluation has no per-cell Python callbacks, host field transfers, per-step allocations or device-wide synchronization.
- [x] #6 Bounded real Python/device fixtures separately test features, already prepared feature inference and combined evaluation; cover pi5/pi10, independent actor/critic selections, both activations, non-default widths/depth, clipping cases, supported source precision, invalid inputs and non-default-stream execution. CPU/stand-in tests do not establish actual GPU or solver integration.
- [x] #7 Initial implementation disables fast-math and uses explicit separate float32 network multiply/add ordering without FMA; device tanhf differences are allowed only within documented measured limits. Separate feature/raw/clipped absolute/relative tolerances are proposed before qualification and failures investigated rather than automatically widening limits.
- [x] #8 Invalid fields, nonfinite intermediate values or CUDA errors make evaluation fail and its outputs ineligible for application; no silent zero/lower-bound/previous-action fallback. Exact bounded build/parity commands, dependencies, GPU prerequisites and results are documented. Missing GPU checks remain explicitly blocked; actual CharLES stream/filter integration remains TASK-010 verification.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
- [x] #4 Document the reusable native API, field types/layout/precision and validation, stream/buffer ownership/lifetime, failure reporting, build dependencies, supported deployment ceilings, arithmetic/compiler settings and separately justified feature/raw/clipped tolerances. Record exact bounded commands/results so TASK-010 can reuse the same implementation.
- [x] #5 Handoff to TASK-010 explicitly identifies required solver call sites and field/filter prerequisites without claiming they are implemented or verified. Standalone supplied-stream GPU verification is distinct from actual CharLES integration. No runnable CFD launch/resume handoff is required for this standalone task; missing GPU checks remain blocked and later solver/physical gates remain pending.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Implement an independent bounded native snapshot reader with declared nlohmann/json and OpenSSL dependencies; test analytical Python-written snapshots and rejection paths first.
2. Implement reusable supplied-stream device features and configurable float32 dense inference with explicit ownership, reusable bounded buffers and device failure status.
3. Qualify separate features, prepared inference and combined paths against Python across supported contracts, precision, independent critic needs and non-default streams; document exact results and TASK-010 integration handoff.
Budget: <=300 seconds per command; one CPU thread; <=2 GiB host memory; <=256 MiB device buffers; <100 MiB generated files; one idle GPU (currently index4). No solver builds, source edits or CFD.

4. Use installed fmt6.2.1 header-only for correct shortest binary64 digit conversion after a deterministic canonicalization test exposed a json3.6.1 spelling difference. No install/runtime dependency added. Finish isolated native build/read, two bounded CUDA memchecks, CPU/no-PyTorch regression and exact API/settings/handoff documentation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification only; leave To Do, with no implementation/tests/builds/GPU/CFD execution authorized yet.
- Standalone means no CharLES invocation or link dependency. Host snapshot loading is permitted; GPU residency applies to per-cell feature/inference execution. Accept already prepared features to isolate snapshot inference from feature calculation.
- Preferred native dependencies: nlohmann/json and OpenSSL libcrypto, host-side only; confirm compiler compatibility and explicit versions/locations during implementation. Use local native/include, native/src and native/adapter structure as appropriate.
- Solver owns fields/stream; local component owns uploaded weights and reusable bounded work buffers. Document output ownership/lifetime; initialization/cleanup/explicit error boundaries may synchronize. Test a non-default stream.
- Match actual inspected selected-solver source precision/layout. Keep source precision, feature working arithmetic, final float32 feature conversion and float32 inference distinct. Concrete types require inspection, not assumptions.
- Retain TASK-008 architecture ceilings by default; consider reusable bounded cell batches rather than default-network hard-coding. A smaller supported subset needs explicit user agreement.
- TASK-009 proves supplied-stream behavior using standalone CUDA tests. TASK-010 proves actual CharLES scheduling/stream use, real velocity filtering/gradient preparation and action application. Neither standalone arrays nor mocks prove a real solver filtering path.
- This agreed boundary supersedes the original TASK-009 wording that assigned real filter construction and actual solver-stream execution to this task. Relevant implementation_plan.md/docs source updates are deferred to implementation; this request changes Backlog records only.

Current conversation authorizes implementation and bounded standalone tests, superseding historical clarification-only restrictions. Agreed numerical rule: original source arrays remain unchanged and are checked against declared precision; separate working values explicitly convert to float32, matching Python dsm_training.pi5; final float32 features feed the float32 snapshot actor. Source precision is not feature-working precision. Inspected cti_ffp=float in common/cti_utils_gpu.hpp, row-major dudx[9*cell+3*i+j], scalar cti_ffp mu_lam and sp_vol_f, double vol_cv; existing density rule float(1.0/double(sp_vol)). CUDA12.4, GCC8.5, CMake3.26.5, nlohmann/json3.6.1, OpenSSL1.1.1k available; no installs/downloads planned.

Test-first reader missing-executable failure, then analytical native roundtrip passed. Prepared inference first failed on unsupported request API; after implementation, 5 real native/GPU cases passed. Expanded parity/rejection suite exposed a real hidden intermediate overflow: nu/Delta^2 could become infinity while logf yielded a finite zero. Added explicit intermediate checks rather than relaxing limits; 82 real native tests now pass in34.91s. No solver/reference edits or dependencies. GPU qualification measures RSS instead of address-space ulimit because CUDA reserves a large virtual address range; measured peak117016KiB, host budget unchanged.

Completed native implementation and qualification. Changed paths: native/CMakeLists.txt; native/include/channel_sgs/{snapshot,evaluator}.hpp; native/src/{snapshot.cpp,evaluator.cu}; native/tests/standalone.cpp; tests/test_native_gpu.py; scripts/check_native_isolation.sh; docs/native-gpu{,-validation}.md; README.md; implementation_plan.md; docs/{charles-boundary,dpg-snapshots,observations-actions}.md; CLI task record. No Python production source, solver, RANS or smarties files changed.
Resolved contracts: immutable native v1 reader requires trusted expected actor contract and external complete-file SHA256; same TASK-008 ceilings, closed semantics/canonical JSON/shape/count/finite validation before eligibility. nlohmann/json3.6.1 parses/escapes JSON; OpenSSL1.1.1k SHA256; installed fmt6.2.1 header-only provides shortest binary64 digits with Python canonical spelling adapter. A100 sm80, GCC8.5 C++14, CUDA12.4.99, CMake3.26.5, driver550.54.15. No native downloads or installs.
Numerics: original independently declared float32/float64 source arrays remain unchanged; explicitly float32 working copies match Python pi5, exact componentwise order/powf/logf/epsilon; specific-volume density rule source_type(1.0/double(sp_vol)) then float32. All actor/critic feature pairings supported without critic execution; actor pi5/critic pi10 filtered precision is caller-declared separately. Dense networks honor all existing ceilings with reusable capacity1..4096-cell batches, relu/tanh, bias-first ascending columns and separate __fmul_rn/__fadd_rn, no fast-math/FTZ/FMA. Direct clipping to serialized32 bounds, no square. Supplied stream/fields caller-owned; local weights/work/results instance-owned, reused until next evaluation/destruction. Initialization/cleanup/explicit finish may synchronize supplied stream only. Device sticky failure and NaN invalidation plus host exceptions prohibit fallback/application after invalid input/intermediate/CUDA errors. Normal evaluation has no host field transfers, per-step device allocations or device-wide synchronization.
Final objective evidence: 112 native cases passed49.18s on real GPU4, peak115288KiB. Separate features/prepared/combined tests, all10 feature pairings, mixed source precisions, source-byte preservation, density conversion, non-default nonblocking stream/reuse, default/non-default/ceiling architectures and129/4096-cell batches; malformed snapshots and invalid input/intermediate/CUDA-error paths, all-cell output invalidation; deterministic10000-number canonicalization and128 separate provenance snapshots. Standard regression581passed117skipped13.97s; clean no-PyTorch wheel530passed120skipped5.45s; native rebuild/read with /home and /mnt absent passed27.99s. Two actual compute-sanitizer memchecks0errors1.07s/0.95s, peak~149MiB. Fast-math configure rejected as intended. pip check/git diff --check pass. Exact bounded commands, paths and results in docs/native-gpu-validation.md; artifacts/task009-parity.json records numerical execution contract, seeds, tolerances, source/executable hashes and measured errors; all hashes rechecked against current files.
Limits fixed before GPU qualification: features abs3e-6+rel3e-5; raw abs2e-6+rel2e-5; clipped abs1e-6+rel1e-5 (sum rule). Measured max feature abs2.384185791015625e-7; combined raw abs5.960464477539063e-8; clipped abs5.960464477539063e-8. Prepared ReLU exact; sparse tanh maxabs5.960464477539063e-8, dense tanh2.2351741790771484e-8. No tolerance widened. Broader tests caught/fixed hidden nu/Delta² overflow and alternate binary64 canonical spelling; strict integer shape semantics also tested. Fixture limits are not universal all-actor/all-flow guarantees.
Implemented and small-test verified; long-run verified none; no in-scope blocked checks. Actual CharLES stream/filter integration, real C_S² SGS application, C++14 solver build/link qualification, performance at CFD scale, physical validity and later Stage2 gates remain pending TASK-010 or later, not claimed passed. Handoff docs identify computeRLSmagMuDevice/compute_stream, original float32 gradient/mu/sp_vol plus double volume, existing velocity filter then gradient path required for either model, caller failure gating and SGS/RK/cap prerequisites. No runnable CFD launch/resume handoff applies to this standalone task; no expensive/solver/CFD work or follow-up task started.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the standalone reusable native snapshot reader, supplied-stream GPU pi5/pi10 construction and configurable float32 actor inference, with explicit source/working conversions, direct C_S² clipping and fail-closed output handling. Verified112 native/GPU tests,581 CPU regressions,530 clean no-PyTorch tests, isolated native build/read, two zero-error CUDA memchecks and fixed-tolerance feature/raw/clipped parity. Exact dependencies, numerical settings, hashes, commands/results and TASK-010 API/solver prerequisites are documented in docs/native-gpu{,-validation}.md. No CharLES integration, solver/CFD execution, production/performance/physical qualification or later milestone gate is claimed.
<!-- SECTION:FINAL_SUMMARY:END -->
