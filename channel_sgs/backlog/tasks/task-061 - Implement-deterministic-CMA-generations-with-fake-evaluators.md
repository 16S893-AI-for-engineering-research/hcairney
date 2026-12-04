---
id: TASK-061
title: Implement deterministic CMA generations with fake evaluators
status: Done
assignee:
  - '@pi'
created_date: '2026-11-06 08:45'
updated_date: '2026-11-07 23:39'
labels:
  - cma
dependencies:
  - TASK-060
documentation:
  - docs/implement_cma_training.md
type: feature
ordinal: 64000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Establish the optimizer and scheduling behavior independently of solver execution so concurrency cannot silently change which continuous flow a candidate inherits. This task owns generation state and fake-evaluator tests; storage, networking, and launch remain separate tasks. Use the optional cma package rather than a custom optimizer and preserve the approved design. Expected scope: 1–2 agent sessions. CMA remains separate from the RL learner, with no critic, replay, or gradient updates.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 One generation owner mutates CMA using ask()/tell(); ask() is called once for the full configured population, and tell() once only after every candidate has one valid result, using the original search vectors and matching errors in candidate order.
- [x] #2 Each generation retains immutable float32 deployment snapshots separately from original search vectors and matches results to the exact assigned candidate and snapshot.
- [x] #3 Seeded shuffling produces balanced, predetermined per-worker queues with recorded assignment/order. Arrival timing never changes assignments or enables work stealing.
- [x] #4 Population size remains independent of placement, with correct behavior for uneven queues, more workers than candidates, and more candidates than workers; workers with no remaining assignments are explicitly idle.
- [x] #5 An environment receives initial warmup on its first actual evaluation, including when initially idle, and ordinary warmup thereafter. Candidate weights remain fixed over each warmup and collection window.
- [x] #6 Incomplete or invalid generations never reach tell(); duplicate submissions cannot cause another update, and evaluation failures stop the campaign rather than adding penalties, retries, or replacement workers.
- [x] #7 The controller stops cleanly at the fixed generation budget and reports CMA convergence indications without automatic optimizer restarts. A publication boundary prevents the next ask() until completed-generation persistence succeeds; generation zero has an equivalent pre-ask boundary.
- [x] #8 CPU tests using the real optional CMA package and fake evaluators cover a known objective, reproducible assignment, out-of-order results, immutable original vectors, exact ask/tell counts, idle workers, and publication failure gating.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Focused CPU tests pass with reproducible seeds and recorded commands/results; no solver or GPU runs are needed.
- [x] #2 The generation/evaluator and persistence boundaries are documented so later transport and storage work does not move CMA mutation into worker handlers.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Agreed approach (planning only; implementation has not started):

1. Add a small solver-independent controller with start(), next_assignment(worker_id), submit_result(result), and fail(reason), or equivalent clearly documented operations. A single owning thread mutates CMA; future connection handlers forward requests to that owner. next_assignment returns assignment, wait, or stop. Repeated requests while an evaluation is outstanding return the same assignment; only an accepted result advances the worker queue.

2. Bind assignments/results to campaign, segment, generation, candidate, worker, worker-episode, and snapshot identities. Retain original search vectors separately from immutable float32 deployment snapshots. Assignments specify initial or ordinary warmup and collection steps. Apply initial warmup on each environment’s first actual evaluation, even if initially idle, and hold its policy fixed throughout warmup and collection.

3. Use a dedicated campaign-owned random.Random(seed), separate from CMA randomness. In configured worker order, distribute a shuffled list of candidate IDs 0..P-1 round-robin into fixed queues. Preserve queue order, record assignments, and expose the shuffle RNG state for later checkpointing. Never steal or redistribute work based on completion timing; idle workers wait without advancing flow. Shuffling avoids fixed candidate-index-to-worker/order associations but does not remove continuous-flow history effects.

4. Provide a synchronous Python publisher.publish(boundary_state) interface called only by the controller, never by solvers. Publish generation zero before the first ask(): initialized optimizer and RNG state with zero completed generations, not an extra evaluation. Publish again after every tell(), including the final generation, before permitting another ask(). Expose optimizer state, assignment RNG state, completed-generation count, and relevant generation records needed by TASK-062; TASK-062 owns serialization, atomic disk publication, exports, and resume. Use an in-memory/failing publisher in TASK-061 tests. Publication failure permanently stops this controller; do not roll back or retry in-process. Later transport must keep servicing waiting connections during publication.

5. Accept each valid result once. Compare validated result content, not raw message bytes: an identical duplicate is acknowledged without changing state; conflicting, unknown, stale, misassigned, or wrong-snapshot results stop the campaign. Retain accepted-result receipts across generation transitions within the current segment so delayed identical duplicates remain harmless. Never admit old-segment results into a resumed segment.

6. Use the real optional cma package: ask once for the configured population, accept results in any arrival order, and tell once with original vectors and corresponding errors in candidate order only after all results are valid. Stop at the fixed generation budget; report convergence indications without automatic restarts. Evaluation failures stop the campaign without penalties, retries, or replacement workers.

7. Add focused CPU fake-evaluator tests for a known objective, exact ask/tell counts, original-vector preservation and snapshot separation, deterministic queues, out-of-order arrivals, repeated assignment requests, uneven/idle workers including delayed first warmup, duplicate/error handling, budget stopping, and generation-zero/completed-generation publication failure gating. Document controller/evaluator/publisher boundaries and record test commands/results. No solver/GPU runs, networking, launch code, or checkpoint/resume implementation in this task.

Implementation detail: reuse the in-memory DPG snapshot codec and a caller-supplied summary validator (production scoring/step validation remains in the later exchange adapter). Add frozen assignment/receipt/generation records, an owner-thread controller, and synchronous publication snapshots with copied optimizer state. Follow test-first slices and run CPU regressions only.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented solver-independent single-owner controller and immutable in-memory DPG assignments. First test failed on missing module as expected; implemented core and expanded to 27 passing real-CMA fake-evaluator tests (3.40s). Baseline existing CMA tests: 43 passed (87.32s). No solver/GPU runs. Reviewing publication/RNG and adapter boundaries before final regression.

Full-suite attempt outside Slurm was interrupted before completion (incomplete output included two setup errors; not a completed verification). Per user direction, submitted the full CPU suite to debug-gpu as job 6190830, using README host compiler/header setup, one CPU thread per numerical library, CUDA hidden, native GPU/solver opt-ins unset, short node-local TMPDIR, and JUnit output runs/task061-cpu-tests/results.xml. Focused verification already passed: 197 tests in 16.64s.

Final focused CPU verification: OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 CUDA_VISIBLE_DEVICES="" .venv/bin/python -m pytest tests/test_cma_controller.py tests/test_cma_actor.py tests/test_cma_config.py tests/test_cma_integration.py tests/test_snapshots.py tests/test_returns.py -q -> 197 passed in 16.64s (29 controller cases). Full suite completed on requested debug-gpu partition, Slurm job 6190830, node d-7-5-1, exit 1: 2559 passed, 214 skipped, 1 failed in 715.26s. Sole failure is unrelated test_task049_cases.py::test_eight_cases_change_only_identities_actor_and_training_reward, which asserts production run directories do not exist, but runs/live_Re550_level2_dsm_actor_11bins_txe1 already exists. Left existing run data and unrelated test unchanged. Log: runs/task061-cpu-tests/slurm-6190830.out; JUnit: runs/task061-cpu-tests/results.xml. All CMA tests pass. No solver/GPU executions. README and design status now link docs/cma-controller.md, which documents evaluator, owner-thread and persistence boundaries, RNG state and later-task responsibilities. git diff --check passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented deterministic real-CMA generation ownership with immutable float32 DPG assignments and separate original vectors, seeded fixed queues, per-worker warmup, exact result matching and cross-generation duplicate receipts, fatal evaluation handling, fixed budget/convergence reporting, and generation-zero/completed-generation publication gates. Added 29 CPU controller tests and boundary documentation. Focused regression: 197 passed. Full suite on debug-gpu job 6190830: 2559 passed, 214 skipped, one unrelated existing-run-directory assertion failure; preserved run data and left unrelated code untouched.
<!-- SECTION:FINAL_SUMMARY:END -->
