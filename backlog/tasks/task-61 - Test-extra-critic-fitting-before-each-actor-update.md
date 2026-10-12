---
id: TASK-61
title: Test extra critic fitting before each actor update
status: To Do
assignee: []
created_date: '2026-10-12 02:37'
labels: []
milestone: m-5
dependencies:
  - TASK-24
  - TASK-36
references:
  - docs/task-35/duration-v1/report.md
  - docs/task-35/duration-v1/summary.json
  - python/channel_rans/train.py
  - python/channel_rans/experiment.py
  - python/channel_rans/learner.py
  - python/channel_rans/calibration.py
  - scripts/task35_duration.py
  - tests/python/test_training.py
  - tests/python/test_training_failures.py
  - docs/task-36-training.md
  - DECISIONS.md
  - implementation_guide.md
ordinal: 61000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-35 calibration found seed-dependent drift and late coefficient collapse despite converged solves. L1/seed2 passes through E_volume about 0.006275 at boundary144 before worsening to16.10 at256. Four critic-actor pairs (L3/L4) worsened outcomes; a higher critic learning rate (F1) did not resolve the seed split. Neither tested additional critic fitting while holding the actor fixed between collection events. The user requests this bounded experiment before returning to TASK-35, which remains In Progress.

Question: does making four critic batch updates before one actor update improve sustained unperturbed physical fitting compared with one critic update before one actor update? This is a training-schedule comparison, not a frozen-dataset experiment or proof of correct critic derivatives: subsequent policies/data differ and the additional replay samples advance the sampling stream.

Current code constraints verified during task creation: Experiment already accepts separate nonnegative actor_updates_per_evaluation and critic_updates_per_evaluation. TerminalLearner exposes independent critic_step/actor_step and separate optimizers/counters; no new learning algorithm is needed. TrainingRun.load rejects unequal counts, and execute samples once per pair then alternates critic/actor. Its audit identifies work by pair. Calibration analysis mostly already groups updates by role; declarations/report text assume equal pairs. Existing duration orchestration requires exact parent Python-source identity, so it cannot simply be reused after changing train.py. Actor-only exports/offline diagnostics already carry separate counters and are not resumable checkpoints.

Scope is the narrow scheduler/configuration/audit extension, its verification, a new immutable bounded campaign, and an evidence report returning the decision to TASK-35. Preserve old equal-count pair ordering, including multiple pairs and zero updates. For the new mode support positive critic count with exactly one actor update per eligible evaluation; reject other unsupported unequal combinations rather than inventing general scheduling semantics. No critic-only startup warmup, changed losses, rates, noise schedule, replay policy, architecture, solver, checkpoint/resume, directional-solve experiment, or automatic tuning. TASK-47 remains separate. Completion means trustworthy evidence, including an inconclusive or negative result, not a requirement that 4:1 wins.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Production configuration and dry-run explicitly support the new critic-first schedule through the existing count fields: K fresh replay batches and K critic updates while actor parameters/version/optimizer state remain unchanged, followed by exactly one actor update using the final critic batch and updated critic. No collection or exploration draw occurs between those updates. Existing equal-count pair ordering and zero-update behavior remain unchanged; unsupported unequal combinations fail before work.
- [ ] #2 Audit and failure evidence unambiguously identify each sample, critic substep and actor step, their batch association, evaluation and successful counters. Actor version advances only once per successful actor update. Replay readiness still gates the whole schedule without catch-up. Failure/interruption/storage error after any critic substep stops before further work, retains earlier successful critic work and reports incomplete boundaries honestly; no retry, rollback, partial final export or false resume claim.
- [ ] #3 Test-first checks cover K=1 parity, K=4 exact order/fresh batches/final-batch reuse/actor immutability, warmup, equal multiple pairs, zero updates, invalid counts, mid-sequence sampling/critic/actor/audit failures, and unequal-counter final-export/offline-boundary associations. Relevant existing learner/training/failure/replay/snapshot/calibration tests and a short matched CPU-float64 real-solver integration check are reported with commands and honest failures.
- [ ] #4 Before outcomes, a new versioned immutable campaign declares four fresh runs: L1 rates actor1e-4/critic1e-3 with schedules1:1 and4:1, each on seed triples35011/35012/35013 and35021/35022/35023, restarting original initialization. Preserve actor/critic[16,16] tanh, fixed log1p(y_plus), sigma.01, batch128/warmup8/capacity32, local returns/volume replay, Adam and all established Re550/N64 target/initialization/action-map/numerical settings. No fresh confirmation seeds. All generated configurations pass production dry-run.
- [ ] #5 Budget is four runs times256 attempted training evaluations (1024 training attempts), offline diagnostics0 and every16 through256 (68 attempts total), four separately streamed late coefficient-only draws per noninitial boundary (256 draws total), zero new exploration-screen or late-state solves. Complete runs have249 actor updates; controls249 critic updates/samples and treatments996 critic updates/samples. Manifest declares run order, unchanged failure/saturation review rules, work accounting and missing/unlaunched reporting before execution. No automatic extension or replacement seeds.
- [ ] #6 New campaign records current executing source/build/environment/input identities and immutable links to prior evidence without claiming unchanged software. Reuse of initial sigma screening is justified by checked unchanged exploration/model/action-map/physical-input content; incompatible reuse pauses for review rather than silently adding solves. New1:1 controls check coefficient/metric prefixes and completed diagnostic trajectories against original L1 duration evidence; unexplained numerical differences pause interpretation. Original campaigns and their identity checks remain unmodified.
- [ ] #7 Report compares matched seeds at every diagnostic boundary and final256, retaining secondary physical metrics, baseline improvement, coefficient ranges/regions, whole-mesh and exploratory saturation, critic loss/action sensitivity, actor/critic gradient norms, replay age/diversity and actual optimizer/solver cost. Distinguish extra samples from independent collected fields, and do not claim fresh replay batches yield directly comparable before/after losses. Apply unchanged TASK-35 feasibility/tie/review rules; best intermediate fit or lower critic loss alone is not success. Expected failures/pauses remain evidence; unexpected software/storage problems require review.
- [ ] #8 Document the supported scheduling exception and semantics consistently in D15/implementation guide/training and learner documentation without freezing calibrated defaults. Publish manifest, machine-readable summary, report and artifact identities; return a recommendation to TASK-35 whether4:1 helps, fails or remains inconclusive. Stop before architecture, further tuning or settings freeze; TASK-35 remains In Progress pending review.
<!-- AC:END -->
