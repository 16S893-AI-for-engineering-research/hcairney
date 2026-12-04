---
id: TASK-011
title: Implement frozen-policy episode lifecycle
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-26 18:31'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-010
references:
  - implementation_plan.md
documentation:
  - docs/episodes.md
  - docs/episodes-validation.md
modified_files:
  - README.md
  - docs/configuration.md
  - docs/episodes-validation.md
  - docs/episodes.md
  - docs/local-actor.md
  - docs/verification.md
  - implementation_plan.md
  - native/adapter/adapter.cpp
  - native/adapter/episodes.inc
  - native/include/channel_sgs/adapter.h
  - native/include/channel_sgs/episode.hpp
  - native/tests/adapter_fixture.cpp
  - native/tests/episode.cpp
  - scripts/check_task011_trace.py
  - scripts/prepare_task011_check.py
  - scripts/solver_patches/task-011-identities.json
  - scripts/solver_patches/task-011.patch
  - tests/test_episode_native.py
  - tests/test_episode_trace.py
  - tests/test_native_local.py
type: task
ordinal: 11000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.1. Source: implementation_plan.md §§3, 7, 9, and §8 Stage 3.

A continuous flow must move through policy activation, warmup, collection and waiting without physical reset. Own explicit integer warmup/collection step-count validation, fixed-timestep validation, endpoint accounting and boundary policy installation. Configure warmup_steps >= 1 and collection_steps >= 1; physical durations are derived reporting values, not configuration inputs. User-approved simplification: preserve the already prepared old-policy RHS at activation; replace the network without forcing a boundary RHS/retained-field refresh. Require at least one complete warmup step before collection so the transition step is excluded. These decisions supersede the original physical-duration configuration and boundary-refresh requirements in this task and implementation_plan.md; update affected source documentation during implementation. Physical warmup calibration is separate future work. Exclude reductions, row transport and learning. Collector/solver lifecycle references are listed in §7.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Configure warmup_steps and collection_steps as explicit integer counts, with warmup_steps >= 1 and collection_steps >= 1. Use fixed CharLES TIMESTEP DT and reject timestep changes. Do not accept physical-duration configuration or perform duration-to-step conversion. Record derived physical durations as step counts times DT. Activation, inference and collection-relative row cadence remain separate schedules.
- [x] #2 One immutable installed policy spans warmup and collection. Preserve the existing RK/retained-field schedule and recompute actions in normal per-step preparation; the first warmup step may consume the already prepared old-policy calculations. No replay rows or return statistics include warmup.
- [x] #3 Boundary activation validates and installs the next network without forcing prepared-RHS or retained-field refresh. Invalid replacement stops without further flow advancement and without silent old-policy fallback. Waiting retains flow state without advancement.
- [x] #4 Bounded state-machine/actual-solver smoke tests demonstrate correct transitions, post-step endpoint accounting and multiple episodes without physical reset. Real-solver test uses four actors: pretrained original plus three independently perturbed copies of the same original using existing parameter exploration with sigma=0.01 and recorded seeds/identities. Each episode has one warmup step plus three collection steps: 16 total CFD steps, four warmup steps and twelve collection contributions.
- [x] #5 Verify through inspection of actual solver ordering and bounded real-solver evidence that one completed warmup step after network replacement is sufficient to exclude old-policy calculations from collection. If this cannot be established or evidence contradicts it, stop and report; do not silently change warmup length, force prepared-field refresh, or proceed on an assumption. Mocks alone do not satisfy this verification gate.
- [x] #6 Run the four-actor, 16-step real-solver test in a new dedicated run directory, following the TASK-010 pattern. Preserve existing TASK-010 run directories, the source collection template, the pretrained actor and restart inputs unchanged. Give each new solver execution attempt its own fresh run/output directory; record its exact paths, inputs, commands and artifacts.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect current solver preparation, timing and prerequisite handoffs; implement a project-owned native lifecycle with strict integer settings and fixed DT, plus a predetermined validated boundary sequence (no live communication).
2. Test-first verify transitions, immutable policy phases, waiting/failure gates, endpoint/collection-relative cadence accounting and replacement without RHS refresh.
3. Add minimal selected-solver hooks and archive their patch/identities; update timing documentation.
4. Prepare four snapshots from the unchanged production base (seeds 1101,1102,1103; sigma .01), new dedicated run/output, DT=5e-5, 1+3 steps per episode. Build and run within declared budgets.
5. Inspect and verify real prepared-policy ordering and all collection boundaries, record exact commands/hashes/results and deferred validation handoff. Stop on contradictions.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User decisions from clarification:
- Deliberately permit the first warmup step after network installation to consume already prepared old-policy calculations. Do not force boundary recomputation. Verify against actual solver ordering that one completed warmup step is sufficient to exclude old-policy calculations from collection; report any contradiction rather than assuming it. Minimum warmup is a bookkeeping safeguard, not a physically calibrated duration.
- Fixed timestep is selected through the CharLES input TIMESTEP DT option. Reject nonintegral duration/DT ratios using an explicit documented numerical tolerance (exact tolerance still to be selected), and reject timestep changes.
- Adopt post-step, timestep-weighted velocity contributions for return statistics, excluding the collection-start state and all warmup steps. Actual reductions belong to TASK-012.
- Use a predetermined validated snapshot sequence or a small boundary test interface; live communication remains TASK-023. First actor is pretrained; later actors use existing parameter exploration with sigma=0.01. Record reproducible seeds and whether perturbations are relative to the same base or chained; the latter choice remains open.
- Short real-solver multi-episode verification is agreed in principle; publish concrete commands and resource/time/output limits before execution. No implementation or execution performed in this clarification.
- Row cadence origin is still under discussion: collection-relative cadence versus alignment with global solver step numbers. Exact solver step/time IDs should be retained regardless.

Further user decision: bounded multi-episode test uses exactly four actors: the original pretrained actor plus three independently perturbed copies of that same pretrained base, generated with existing parameter exploration at sigma=0.01. Do not chain perturbations. Record three reproducible seeds and all deployment identities. Row cadence origin remains undecided pending explanation of training-row sampling; this is distinct from all-cell return accumulation and per-step actor inference.

Latest user decisions supersede earlier timing notes: configure integer warmup_steps and collection_steps directly, not physical time intervals. No duration-to-step conversion or whole-step numerical tolerance is needed. Fixed CharLES TIMESTEP DT remains required; report derived physical durations. Minimum counts are one warmup step and one collection step. Collection-relative row cadence is agreed. Four-actor smoke test: four episodes, each with warmup_steps=1 and collection_steps=3 (four total steps per episode), giving exactly 16 CFD steps, four excluded warmup steps and twelve post-step collection contributions. Collection-start states are not extra contributions. No source implementation, tests or solver execution performed in this clarification.

User approved fixed TIMESTEP DT 5e-5 for the bounded four-actor/16-step test.

Declared budgets: builds <=2 jobs/1800s/16 GiB host/5 GiB new files; small commands <=300s, one CPU numerical thread, <=2 GiB CPU RSS (GPU commands measured RSS, <=256 MiB explicit fixture device buffers), <=100 MiB fixture files. Solver one idle GPU/one MPI rank, 16 new steps per main run, <=300s/attempt, <=1200s total, <=1 GiB total outputs; fresh directory each attempt. No long validation authorized.

Implementation complete; this supersedes the historical clarification-only/no-execution notes. Native shared Episode bookkeeping and opt-in LOCAL_EPISODES sequence implement positive explicit integer warmup/collection/cadence counts, exact fixed-DT gates, post-step eligibility, immutable installed policy phases and sticky failures. Physical durations are derived; no duration conversion. Row origin is first collection endpoint (index1), then every configured interval. The existing RHS/retained fields are deliberately preserved at activation. No reductions, actual replay rows, learning or live receive/resume were added.

Implemented paths and exact commands/contracts/handoff: docs/episodes.md and docs/episodes-validation.md. One minimal external file changed: selected BFM_RL_HC_TEST/cti_solver_ig_gpu.cu; incremental TASK-010-based patch and before/after identities in scripts/solver_patches/task-011*. Reverse dry-run passed. Native C++14 / C++11 solver settings unchanged. Executable SHA256 ece7542888516e74fb08db7a615e307577fb74ac51320e991200d10f2968de3e.

Bounded actual solver: runs/task011_four_actors_v1, exit0/24.19s, STEP2000000 ->2000016, TIME148.9814086105636 ->148.9822086105634, DT5e-5. Four actors: unchanged production export plus independently perturbed copies of that same original, sigma.01 seeds1101/1102/1103 (never chained). Each episode1 warmup+3 collection; trace verifies exactly4 excluded warmup endpoints,12 post-step DT-weighted collection opportunities and8 row opportunities at cadence2. All episode actor identities are frozen. At replacement, old prepared hash is preserved; completed warmup prepares new policy; every collection entry consumes new policy. Actual RK inspection confirms stage RHS slots are rewritten before use and end-step preparation updates owned/ghost viscosity, totals/packing and next first-stage RHS. No contradiction, reset, forced refresh or warmup increase occurred.

Independent CPU reconstruction passes all16 snapshots/2129920 owned-cell evaluations and1056 exact source components using unchanged 1e-9+1e-4*abs(ref) viscosity tolerance. Max absolute5.587935447692871e-9; max nonzero relative.625 is at near-zero values covered by original absolute term. Actor2 clips all cells to the lower bound; retained as sampled, not resampled or labelled scientifically useful. all-cell-summary.json and per-step reports/logs retain all counts/identities.

Fresh separate runs/task011_bad_boundary_v1, expected exit255/21.00s, rejects actor1 deployment hash before step2000005; exactly4 native states/completions and no fifth flow step. Real adapter fixtures prove activation/waiting/rejection do not write existing viscosity, exhausted waiting repeats without advancement and failed replacement forbids old-policy inference fallback.

Tests: final CPU suite (CHANNEL_SGS_CHARLES_SOURCE configured)634 passed/134 opt-in native skips in16.64s. Final actual native/device suite135 passed in57.59s. Native+adapter isolated build/read with /home and /mnt absent passed. pip check and git diff --check pass. Local build6.14s and selected solver rebuild42.01s; peak measured child solver-build RSS430348KiB, main solver840400KiB. Total solver45.19s, allocated outputs343MiB/logical373781953bytes, all186 run artifacts hashed. No budgets/tolerances increased. All118 retained TASK-010 artifact hashes unchanged; actor/template/restart/mesh/reference input identities rechecked.

Status distinctions: implemented, small-test verified and bounded actual-solver verified. NOT long-run/performance/physical verified. Real legacy solver regressions and full-solver device-fault injection were not run; no evidence inferred from mocks. Reductions/rows/live transport/checkpoint recovery remain their later tasks and were not started. Longer engineering run and flow-only continuation commands/prerequisites/proposed budgets/expected artifacts/failure checks are in docs/episodes-validation.md and require separate explicit approval. One-step warmup is a computational/bookkeeping safeguard, not a physically calibrated duration.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented fixed-DT integer-step frozen-policy offline episodes, validated boundary replacement without RHS refresh, collection-relative endpoint/cadence accounting and sticky wait/failure gates. Verified 634 CPU tests, 135 native/device tests, isolated native/adapter build, four-actor continuous 16-step CharLES run, all16 independent all-cell source/viscosity checks (2129920 evaluations), and real invalid replacement stopping before further advancement. Preserved original inputs and all118 TASK-010 artifact hashes. Exact patch/hashes/commands/evidence and separately approved longer-run handoff: docs/episodes{,-validation}.md. No reductions/rows/live loop or physical/long-run validation claimed.
<!-- SECTION:FINAL_SUMMARY:END -->
