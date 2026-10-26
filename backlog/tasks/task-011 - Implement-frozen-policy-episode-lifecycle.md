---
id: TASK-011
title: Implement frozen-policy episode lifecycle
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-26 18:03'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-010
references:
  - implementation_plan.md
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
- [ ] #1 Configure warmup_steps and collection_steps as explicit integer counts, with warmup_steps >= 1 and collection_steps >= 1. Use fixed CharLES TIMESTEP DT and reject timestep changes. Do not accept physical-duration configuration or perform duration-to-step conversion. Record derived physical durations as step counts times DT. Activation, inference and collection-relative row cadence remain separate schedules.
- [ ] #2 One immutable installed policy spans warmup and collection. Preserve the existing RK/retained-field schedule and recompute actions in normal per-step preparation; the first warmup step may consume the already prepared old-policy calculations. No replay rows or return statistics include warmup.
- [ ] #3 Boundary activation validates and installs the next network without forcing prepared-RHS or retained-field refresh. Invalid replacement stops without further flow advancement and without silent old-policy fallback. Waiting retains flow state without advancement.
- [ ] #4 Bounded state-machine/actual-solver smoke tests demonstrate correct transitions, post-step endpoint accounting and multiple episodes without physical reset. Real-solver test uses four actors: pretrained original plus three independently perturbed copies of the same original using existing parameter exploration with sigma=0.01 and recorded seeds/identities. Each episode has one warmup step plus three collection steps: 16 total CFD steps, four warmup steps and twelve collection contributions.
- [ ] #5 Verify through inspection of actual solver ordering and bounded real-solver evidence that one completed warmup step after network replacement is sufficient to exclude old-policy calculations from collection. If this cannot be established or evidence contradicts it, stop and report; do not silently change warmup length, force prepared-field refresh, or proceed on an assumption. Mocks alone do not satisfy this verification gate.
- [ ] #6 Run the four-actor, 16-step real-solver test in a new dedicated run directory, following the TASK-010 pattern. Preserve existing TASK-010 run directories, the source collection template, the pretrained actor and restart inputs unchanged. Give each new solver execution attempt its own fresh run/output directory; record its exact paths, inputs, commands and artifacts.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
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
<!-- SECTION:NOTES:END -->
