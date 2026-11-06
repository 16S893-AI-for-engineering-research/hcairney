---
id: TASK-066
title: Qualify single-node CMA with separately approved short solver runs
status: To Do
assignee: []
created_date: '2026-11-06 08:47'
labels:
  - cma
dependencies:
  - TASK-065
documentation:
  - docs/implement_cma_training.md
  - docs/episodes.md
  - docs/returns.md
  - docs/task027-pressure-history-gap.md
type: task
ordinal: 69000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Verify the assembled CMA path on actual CharLES workers, where CPU fixtures cannot establish solver ordering, flow continuity, or concurrent execution behavior. Creating this task does not authorize solver runs or choose experiment settings: explicit user approval of bounded runs and their inputs/settings is required before execution. Scope is one shared single-node allocation, including distinct-GPU and multiple-environments-per-GPU cases. Expected scope: 1–3 agent sessions subject to toolchain/allocation availability. Scientific improvement claims, duration/convergence studies, independent best-policy validation, GPU-sharing benchmarks, production training, and multi-node qualification remain separate follow-up work.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Before any solver execution, the task records explicit approval and the approved executable/build, actor, mesh/ordinary restart inputs, mapping/reference, fixed DT, warmup/collection counts, population, sigma0, seed, generation budget, placement, and bounded resource/run limits. No production settings are inferred from external examples.
- [ ] #2 A short one-worker campaign spans multiple candidate installations and shows that the first candidate receives initial warmup instead of ordinary warmup, later candidates receive ordinary warmup, and the candidate remains fixed through each evaluation.
- [ ] #3 Retained boundary evidence demonstrates continuous flow across policy changes, collection-statistics reset without flow reset or forced field refresh, and no extra flow steps while waiting or stopping.
- [ ] #4 At least one collection window has independent retained-field score calculations agreeing within a stated justified numerical tolerance with the validated bin summary and reported positive volume-weighted absolute profile error; evidence covers exclusion of warmup/initial state and time averaging before spatial reduction.
- [ ] #5 Approved short concurrent runs demonstrate independent workers on distinct GPUs and multiple independent environments on one assigned GPU, with isolated outputs, valid assignment/snapshot identities, no multi-rank conflation, and a complete CMA generation update.
- [ ] #6 An interrupted/resumed campaign restores CMA state from a valid generation checkpoint, launches new workers from ordinary flow restart inputs with initial warmup, records a new segment without overwriting old evidence, and does not mix partial pre-restart scores into the resumed generation.
- [ ] #7 Relevant short RL and precursor regressions pass against the integrated canonical solver, and clean completion/interruption releases owned workers without terminating unrelated processes.
- [ ] #8 A retained qualification report links approved settings, build identity, logs, candidate/assignment records, independent score calculations, generation checkpoints, and resume evidence. It explicitly separates implementation correctness from scientific validity and records remaining limitations without claiming untested cases passed.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Each required qualification case has retained evidence and a recorded result; unavailable or failed required cases keep the task incomplete rather than being waived by CPU tests.
- [ ] #2 Approval details, exact run/reproduction commands, numerical comparison tolerances, and output locations are recorded for handoff.
- [ ] #3 Any discovered out-of-scope defects or studies are reported for separate tracking; no multi-node support, throughput promise, or production/scientific validation is implied.
<!-- DOD:END -->
