---
id: TASK-009
title: Implement local GPU features and actor inference
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-26 03:18'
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
- [ ] #1 A small local C++/CUDA library and standalone test executable build and run without invoking/linking CharLES or depending on RANS/smarties files. CMake and host JSON/SHA-256 dependencies are explicitly declared/configured; no silent build-time downloads.
- [ ] #2 An independent host reader validates the TASK-008 snapshot format, checksum, resource ceilings and actor compatibility before GPU eligibility; weights upload once per loaded snapshot. Malformed/incompatible/nonfinite snapshots fail before use. Standard JSON/crypto libraries are used rather than handwritten replacements.
- [ ] #3 Device pi5/pi10 construction preserves the reference componentwise operation order, powf/logf, stabilization and conversion boundaries. Pi10 consumes supplied gradients of filtered velocity, not filtered gradients. The interface supports independent actor/critic feature needs, with filtered inputs required whenever either needs pi10, without deploying the critic.
- [ ] #4 Float32 inference supports pi5/pi10 actors, relu/tanh and configurable widths/depth within TASK-008 deployment ceilings; default [8,8] alone is insufficient. Return raw predictions and directly clipped C_S² using serialized deployment bounds, never an additional square. Any proposed narrower support requires explicit agreement and pre-allocation rejection.
- [ ] #5 A documented device-array interface uses actual inspected selected-solver field types/layouts without guessing or silent source-field pre-rounding, checks declared source precision, and accepts a caller-owned stream and fields. Local weights/work buffers have explicit ownership and lifetime. Normal evaluation has no per-cell Python callbacks, host field transfers, per-step allocations or device-wide synchronization.
- [ ] #6 Bounded real Python/device fixtures separately test features, already prepared feature inference and combined evaluation; cover pi5/pi10, independent actor/critic selections, both activations, non-default widths/depth, clipping cases, supported source precision, invalid inputs and non-default-stream execution. CPU/stand-in tests do not establish actual GPU or solver integration.
- [ ] #7 Initial implementation disables fast-math and uses explicit separate float32 network multiply/add ordering without FMA; device tanhf differences are allowed only within documented measured limits. Separate feature/raw/clipped absolute/relative tolerances are proposed before qualification and failures investigated rather than automatically widening limits.
- [ ] #8 Invalid fields, nonfinite intermediate values or CUDA errors make evaluation fail and its outputs ineligible for application; no silent zero/lower-bound/previous-action fallback. Exact bounded build/parity commands, dependencies, GPU prerequisites and results are documented. Missing GPU checks remain explicitly blocked; actual CharLES stream/filter integration remains TASK-010 verification.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
- [ ] #4 Document the reusable native API, field types/layout/precision and validation, stream/buffer ownership/lifetime, failure reporting, build dependencies, supported deployment ceilings, arithmetic/compiler settings and separately justified feature/raw/clipped tolerances. Record exact bounded commands/results so TASK-010 can reuse the same implementation.
- [ ] #5 Handoff to TASK-010 explicitly identifies required solver call sites and field/filter prerequisites without claiming they are implemented or verified. Standalone supplied-stream GPU verification is distinct from actual CharLES integration. No runnable CFD launch/resume handoff is required for this standalone task; missing GPU checks remain blocked and later solver/physical gates remain pending.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Implement an independent bounded native snapshot reader with declared nlohmann/json and OpenSSL dependencies; test analytical Python-written snapshots and rejection paths first.
2. Implement reusable supplied-stream device features and configurable float32 dense inference with explicit ownership, reusable bounded buffers and device failure status.
3. Qualify separate features, prepared inference and combined paths against Python across supported contracts, precision, independent critic needs and non-default streams; document exact results and TASK-010 integration handoff.
Budget: <=300 seconds per command; one CPU thread; <=2 GiB host memory; <=256 MiB device buffers; <100 MiB generated files; one idle GPU (currently index4). No solver builds, source edits or CFD.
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
<!-- SECTION:NOTES:END -->
