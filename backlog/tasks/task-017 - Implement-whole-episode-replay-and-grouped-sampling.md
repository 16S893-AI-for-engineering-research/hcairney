---
id: TASK-017
title: Implement whole-episode replay and grouped sampling
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-28 04:17'
labels:
  - stage-4
milestone: m-3
dependencies:
  - TASK-016
references:
  - implementation_plan.md
type: task
ordinal: 17000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M4.2. Source: implementation_plan.md §6; §9, and §8 Stage 4.

Rows sharing an episode are not independent policy evaluations. Own whole-episode capacity/eviction and uniform-episode then uniform-row sampling with separate RNG. Exclude model updates.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Replay retains complete validated episodes under a configured positive episode-count capacity, evicting whole episodes oldest-first by insertion order. An optional conservative memory safeguard fails for review rather than changing capacity or causing extra eviction; failed insertion leaves replay unchanged and partial episodes are never sampleable.
- [x] #2 Each batch element independently samples an episode uniformly then a row uniformly, with replacement, using a dedicated configurable NumPy PCG64 generator (default seed 0), stable episode ordering and exposed RNG state export/restore. Resolved replay settings and the sampling procedure are documented and serialized.
- [x] #3 Bounded CPU deterministic/statistical tests use unequal episode row counts and cover sampling, RNG independence/state continuation, eviction, empty/invalid requests, duplicate rejection, failed/partial insertion, memory-safeguard failure and independent batch storage.
- [x] #4 Document spatial sampling including stratified tracking without automatic volume weighting. Expose occupancy, row counts, episode identities, base actor versions and behavior snapshot identities; policy age is based on base actor version, not episode ID.
- [x] #5 CPU replay arrays preserve separate actor/critic observations, stored executed actions and row-aligned fixed terminal labels from the admission handoff. Sampled batches own their storage. No new episode files, mandatory archive, learner device transfer or model updates are introduced.
- [x] #6 Document the calling contract: only newly accepted episodes trigger ordinary insertion; already_accepted retries do not reinsert, and replay rejects currently retained duplicate identities without erasing admission history on eviction. Admission success followed by insertion failure stops processing for review; full orchestration and restart recovery remain later tasks.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add Replay bound to the existing AdmissionOwner: configured positive episode capacity, optional conservative replay-allocation safeguard, atomic whole-episode insertion from accepted records/direct contents, and fixed float32 row arrays.
2. Test-first add independent per-element PCG64 episode-then-row sampling, owned batches with provenance, stable occupancy metadata, settings serialization and RNG state export/restore.
3. Exercise real admission fixtures with unequal valid row counts; cover failures, duplicates, eviction, alignment, mutation isolation, statistical uniformity and independent RNG.
4. Document accounting, spatial distribution, policy-version age, caller filtering and stop-for-review failure contract; run bounded CPU regressions and record successor handoff. Budget <=300s/command, <=10min total, one numerical thread; no GPU/CFD/long runs.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification (requirements only; no implementation authorized by this update)

Purpose and existing handoff
- TASK-016 owns validation and durable duplicate-safe admission; TASK-017 owns bounded CPU replay storage and sampling, not another admission definition or model updates. Review src/channel_sgs/admission.py and docs/episode-admission.md before implementation; reuse AcceptedEpisode and the validated read/iter_labeled_rows handoff for offline or direct contents.
- Unequal episode sizes means unequal row counts, not different row schemas within one learner configuration. Fixed tracked-cell count and recording settings normally yield equal counts. Unequal-count fixtures establish that sampling does not accidentally weight episodes by their row counts.

Capacity, memory safeguard and failure behavior
- Capacity is a configured positive number of episodes. Evict whole episodes oldest-first by replay insertion order. No row-level eviction or partial sampleability.
- An optional conservative byte budget is a safety check only. It must not cause extra eviction, automatic capacity reduction or other retention-policy changes. Exceeding the safeguard causes failure for review; failed insertion leaves existing replay unchanged.
- Fully prepare and validate an incoming episode and its proposed normal episode-count eviction before publishing any change. Document conservative accounted-memory bounds using actual array sizes, metadata allowances and temporary insertion/batch allocations; this is not a guarantee about total process RSS. Resolve practical accounting details during implementation.

Sampling, storage and batch contract
- Independently for each batch element, choose a retained episode uniformly, then choose one of its rows uniformly, with replacement. Repeated episodes and identical repeated rows in a batch are allowed. Reject empty-replay sampling and invalid batch sizes clearly.
- Use CPU-resident float32 arrays preserving recorded actor observations, critic observations, executed actions and correctly aligned terminal labels. Do not reconstruct observations/actions or relabel returns. The existing handoff repeats each selected cell's terminal label across collection times.
- Sampled batches own their storage so caller mutation cannot alter replay. Return episode provenance needed by the learner/diagnostics. Tensor conversion and any CPU-to-GPU transfer of sampled batches belong to the learner, not replay. Do not require new episode files or a permanent archive for direct contents.

Admission-to-replay calling rule and duplicates
- The caller connecting admission to replay forwards only a newly accepted result (status accepted) for ordinary insertion. An identical retry (already_accepted) is acknowledged without replay insertion, including if the old episode has since been evicted. Admission remains responsible for durable acceptance history; never erase that history when replay evicts an episode.
- Replay rejects duplicate identities currently retained rather than silently ignoring them. Do not add an unbounded replay-side history solely to detect all previously evicted identities; normal caller filtering handles repeated deliveries. Restart restoration is a separate later path, not ordinary reinsertion.
- Admission may succeed before replay insertion fails. Such a failure stops overall processing for review; do not silently continue or treat an already_accepted retry as recovery. Cross-component recovery and restart restoration are deferred.
- TASK-017 documents and tests its insertion contract but does not implement the full boundary orchestration owned by TASK-022.

Reproducibility, metadata and resolved settings
- Use a dedicated NumPy Generator with explicitly named PCG64 algorithm and independently configured replay seed (default 0); do not share tracking, noise or global RNG state. Maintain stable retained-episode insertion order and document the exact sampling procedure.
- Expose generator state export/restore for future checkpoints. Exact continuation also requires the same retained episodes and ordering; this task does not implement checkpoint/restart.
- Serialize resolved capacity, optional byte safeguard, seed, RNG algorithm and sampling convention. Concrete episode capacity and optional byte limit are run settings still to be supplied/selected before use; no further architectural decision currently blocks implementation.
- Expose occupancy, episode identities, row counts, base actor versions and behavior snapshot identities for diversity/policy-age diagnostics. Policy age uses current base actor version minus the episode's recorded base actor version, not episode ID. Do not assume one actor update per episode.
- Document the spatial distribution induced by tracking and uniform-row draws, including uniform-bin tracking. Do not introduce automatic volume weights: full-population return weighting and replay sampling emphasis are separate matters.

Scope and verification boundary
- Replay warmup, training batch-size defaults, update counts/order and full learner diagnostics belong to TASK-020. Model updates, live transport, full orchestration and checkpoint/restart remain later work.
- Add bounded CPU tests for unequal row counts, with-replacement sampling, deterministic RNG/state continuation, eviction order, duplicate rejection, failed/partial insertion, byte-safeguard failure and batch mutation isolation. Document execution budgets before running. No GPU/CFD/long run is needed to establish these replay behaviors; CPU tests do not establish scientific validity.
- This update records agreed requirements only. Keep To Do and all acceptance/DoD checks unchecked; no code, tests, implementation completion or later milestone verification is claimed.

Implementation authorized by current request and completed; historical requirements-only notes above refer to the earlier clarification session. Reviewed prerequisite TASK-016 handoff and current admission/artifact/scoring code before planning; no unresolved requirement needed clarification.
Changed paths: src/channel_sgs/replay.py, tests/test_replay.py, pyproject.toml, docs/replay.md, docs/replay-validation.md, docs/verification.md, README.md. Raw logs and final source hashes: evidence/task017/. No solver/reference-project/legacy smarties edits.
Resolved API: Replay(owner, capacity=required_positive_episode_count, seed=0, byte_limit=None), insert(AcceptedEpisode, contents=None), sample(positive_batch_size), settings, occupancy, export_rng_state/restore_rng_state. One sequential owner. Stable insertion-order tuple; prepare/revalidate complete incoming float32 arrays then publish normal oldest-whole-episode eviction. Float32 actor/critic arrays separate; actions/labels (n,1); sampled arrays own storage. Immutable per-element EpisodeInfo includes record, base actor version, behavior identity and deployment hash; policy_age subtracts base versions, not episode IDs.
Dedicated Generator(PCG64(seed)); exact procedure interleaves uniform episode-index and uniform chosen-row-index draws for each batch element, with replacement. Settings serialize seed/algorithm/procedure/capacity/safeguard/storage/eviction/accounting convention/admission rules identity; JSON RNG state continuation requires identical retained episode contents/order. Optional NumPy-only replay extra >=1.24,<3; no new mandatory base dependency or torch requirement.
Memory accounting v1: actual float32 payload + 8*canonical metadata UTF-8 bytes +4096 per episode. Insertion accounts all old episodes (including eviction victim), incoming and 4096+128*(ad+cd+9) row scratch; batches account retained plus n*(4*(ad+cd+2)+8+128)+4096. Failure stops for review without extra eviction/capacity change. Not total RSS: caller contents/prior batches/exports, admission independently bounded validator workspace and interpreter/allocator/device/model overhead excluded explicitly.
Caller contract documented/tested, not full orchestration: only accepted status forwards to ordinary insertion; already_accepted does not reinsert even after eviction. Retained duplicates reject; no unbounded replay history. Admission history survives eviction. Admission success followed by any insertion failure stops overall processing for review; do not use retry as recovery. TASK-022/restart tasks own that integration. Spatial tracking/bin emphasis has no automatic volume weights.
Budget declared before work <=300s/CPU command, <=10min total test execution, one numerical thread; completed within budget. Baseline admission100 passed/2.32s. Test-first missing replay API reproduced then green. Final focused: OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 .venv/bin/python -B -m pytest -q -p no:cacheprovider tests/test_replay.py tests/test_admission.py tests/test_episode_artifacts.py tests/test_returns.py =>208 passed/3.69s (40 replay cases). Final full: LD_PRELOAD=/home/hcairney/miniforge3/lib/libstdc++.so.6 OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 .venv/bin/python -B -m pytest -q -p no:cacheprovider =>879 passed/182 existing native opt-in skips/28.83s. Local Python3.13.13/NumPy2.5.4. Scoped LD_PRELOAD is existing TASK-016 local Conda workaround, not embedded in package.
Base isolation: OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 bash scripts/check_isolation.sh =>exit0,762 passed/212 optional skips/6.12s on Python3.11.5; script intentionally excludes NumPy/PyTorch, so replay module skipped (not isolated replay verification). Initial optional NumPy collection failure preserved in evidence/task017/isolation-before-optional-skip.txt, fixed with explicit extra/importorskip. Allocation-failure test needed restoration of patched np.empty before RNG-state export; no production expectation/tolerance weakened. pip check, AST parse and git diff --check pass.
Implemented and small-CPU-test verified. No blocked in-scope check; no GPU/CharLES/CFD/live/long-run/RSS/physical/checkpoint verification claimed. No deferred expensive run applies, so no long-run configuration or launch/resume command is claimed. Future expensive work requires explicit approval and its own resolved configuration, budget, commands, artifacts and pass/fail handoff. TASK-018 may consume CPU arrays/provenance and own tensor/device conversion; TASK-020 scheduling/defaults and later milestone gates remain unstarted.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented complete-episode CPU replay with oldest-first eviction, optional fail-for-review allocation safeguard, independent PCG64 episode-then-row sampling, owned float32 batches, provenance/policy-age diagnostics and serialized settings/RNG state. Reuses admission without new archives or history deletion. Verified 40 replay cases; 208 focused and 879 full local tests pass. Base isolated wheel passes 762 tests, with optional replay explicitly skipped without NumPy. Contracts and successor handoff: docs/replay.md and docs/replay-validation.md. No model updates, GPU/CFD/long-run or later milestone claims.
<!-- SECTION:FINAL_SUMMARY:END -->
