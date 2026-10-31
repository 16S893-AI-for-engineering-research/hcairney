---
id: TASK-025
title: Qualify the live loop and hand off extended validation
status: In Progress
assignee:
  - '@openai'
created_date: '2026-10-24 22:16'
updated_date: '2026-10-31 15:22'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-024
references:
  - implementation_plan.md
type: task
ordinal: 25000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.5. Source: implementation_plan.md §8 Stage 5; §§3, 5–6, and §8 Stage 5.

Join live components in a small reproducible synchronous run. Own integration harness and narrow integration fixes; exclude extended training campaigns and scientific conclusions.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Repeat the clean TASK-023 v6 actual single-rank solver smoke on current code: four continuous episodes, one warmup plus three collection steps each (16 total), matching numerical inputs, seeds and smoke learner settings, with fresh identities/directories. Independently verify continuity, exact base/behavior/deployment provenance, immutable episode weights, boundary field preservation and current-policy preparation before collection.
- [ ] #2 Compare produced diagnostic fields against retained clean TASK-023 v6 evidence: expected fields, shapes, metadata, cadence and finite values; compare numerical values and report exact agreement or measured differences. Exclude expected run identity/path/timestamp/timing changes. Audit any identity-dependent randomness; investigate numerical differences rather than silently accepting tolerances.
- [ ] #3 Verify independently checked final statistics and local/global labels, one retry-safe processing cycle per admitted episode (including legitimate replay not_ready), and no duplicate updates. Verify TASK-024 concise logs, events.jsonl, result.json, cleanup outcomes and strengthened activation/finish checks against the actual solver evidence; reuse bounded CPU fault tests instead of requiring a new GPU fault campaign.
- [ ] #4 Add an ordinary longer-run configuration template for 1000 episodes, each with 1000 warmup and 4000 collection steps, with diagnostic field output disabled. Preparation-check it using existing configuration mechanisms only; add no special campaign infrastructure or launch path. Do not execute it. Windows are provisional and their scientific suitability is outside this task.
- [ ] #5 Add an explicit solver.require_idle_gpu option, default true, separating GPU selection from availability checks. With false, skip both idle checks without disabling GPU selection, memory checks or other validation; serialize the choice and clearly log the skipped check. Keep both checks enabled for the qualification smoke and cover enabled/disabled behavior with bounded tests.
- [ ] #6 Document exact smoke configuration, input/build identities, bounded commands/results, comparison evidence and implemented versus actually verified checks. Provide ordinary template preparation/launch/analysis guidance and explicit unsupported-resume limits; no long-run, physical-validity or useful-learning claims. Record a fresh execution budget and approval before expensive execution.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add test-first strict solver.require_idle_gpu boolean, persisted default true, bypass logging and both launcher checks while preserving GPU selection and all memory validation.
2. Add an ordinary 1000 x (1000 warmup + 4000 collection) template with no field diagnostics; preparation-check it with existing commands, no launch.
3. Add independent diagnostic comparison and operational-record checks alongside existing task023 integration checker; audit tracking and learner randomness.
4. Rebuild current local native/solver bridge without editing reference sources; pin inputs/build/settings. After other pieces pass, execute exactly one fresh four-episode/16-step smoke with both idle checks, then independently compare all fields and operational/provenance evidence.
5. Run bounded CPU regressions, document exact commands/results, implemented versus verified limits and ordinary longer-template handoff; finalize only with objective evidence.

PROPOSED storage-fix extension, awaiting user confirmation; no implementation in planning session:
A. Audit native sequence/rows/collection, Python episode schema/admission/source checkers and transport limits; use failing both-mode1000x128 preparation/schema tests to expose all schedule/index/manifest ceilings before edits.
B. Keep draws unchanged and upfront; design versioned compact run plan with shared common information, fixed record once or separate episode records once; never duplicate full plan in each episode manifest. Preserve independent current-selection validation, plan identity and actual deployment binding, old artifact readability and historical evidence.
C. Remove all-episode native index/eta duplication by resolving only current selection while waiting, fully validate/budget before advancement; preserve lifecycle, immutable weights, source/return contracts and failure semantics. Update existing ordinary preparation/native readers/admission/checkers together; explicit finite limits/accounting, no campaign framework, alternate launch path, checkpoints or new scientific settings.
D. Test exact draw equality before/after for both methods/lifetimes, changed-ID behavior, shared/distinct selection rejection, plan/episode hash mismatch, tamper/oversize rejection, independent manifest checking and old fixtures; connected tiny native/Python cases for both modes. Prepare1000-episode templates in both lifetimes, no long execution; budget all metadata/index/history/retry storage honestly.
E. Complete original task025 comparison/operational checker, then rebuild and pin current implementation before single approved16-step idle-GPU fixed-tracking qualification smoke. Rebuild is required after native changes; existing build/task025-charles.exe predates storage fix and is not final evidence. Keep broader actual GPU/per-episode/long-run claims unverified unless separately executed/approved. Document final contracts, exact commands and compatibility limits for successor.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Agreed scope from user clarification (requirements only; no implementation started):
- TASK-025 repeats TASK-023 clean v6 four-episode/16-step smoke using current code and checks that numerical diagnostics reproduce the reference and TASK-024 operational additions work in the actual solver run. Reuse existing launcher, learning, transport, checks and CPU fault coverage; narrow integration/comparison fixes only.
- Numerical reproduction is expected with matching seeds and all numerical inputs/settings/build environment. Fresh IDs/paths/timestamps/timings and new operational records necessarily differ. Inspect identity-dependent random selection; do not assume seeds alone suffice or silently loosen comparisons.
- Longer configuration is only a normal template: 1000 episodes, 1000 warmup and 4000 collection steps per episode (5 million steps total), diagnostic field output disabled. Preparation validation is not scientific validation. No new infrastructure makes this template special; no campaign execution, window-selection study, generalized campaign framework, checkpoints or recovery work.
- Explicit availability-check bypass: solver.require_idle_gpu defaults true; false skips the two idle checks but preserves device selection and all other validation. Persist/log the choice. Qualification smoke must retain checks; production users may explicitly bypass them for externally managed allocation.
- Base proposed fresh smoke allowance on TASK-023 v6: one attempt, exactly16 steps, <=300s solver wall time, <=512MiB new run output, one MPI rank/numerical thread, available allocated GPU with both fail-closed checks. Reference v6 measured85.93s,894056KiB peak host RSS,358662699 bytes output. Confirm current inputs/build and declare CPU/build/memory allowances before execution; no automatic retry or inherited historical permissions. This requirements update is not GPU/CFD execution approval.
- Keep task To Do/unassigned with criteria unchecked; no source changes, implementation plan, tests, GPU/CFD run or completed milestone claimed.

User explicitly approved GPU/CFD execution after other implementation pieces. Fresh declared budget: one solver attempt exactly16 steps <=300s <=512MiB new run output, one rank/numerical thread, idle GPU with both checks fail-closed; no retry/longer run. CPU <=300s/command <=20min total <=2GiB target; build <=2 jobs <=1800s/build <=16GiB host <=5GiB new files. Reference sources inspection-only; build outputs local. Initial git tree clean.

Implementation paused for user clarification before GPU/CFD. Implemented solver.require_idle_gpu strict bool defaulttrue, persisted by ordinary resolved config; false skips both guard calls, retains solver GPU selection and memory/input validation, prints bypass and emits schema-compatible gpu_idle_checks_skipped. Paths: src/channel_sgs/live_run.py, tests/test_live_run.py, tests/test_live_qualification.py, docs/live-run.md, examples/live-run.toml. Red evidence idle-red.log:3 intended failures; focused final37 passed5.65s, evidence/task025/idle-complete.log (earlier bypass event used unsupported fields, corrected to existing message schema; green final verified). Command: LD_PRELOAD=/home/hcairney/miniforge3/lib/libstdc++.so.6 OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 CUDA_VISIBLE_DEVICES="" timeout300 /usr/bin/time -v .venv/bin/python -m pytest -q tests/test_live_run.py tests/test_live_qualification.py tests/test_gpu_guard.py. git diff --check passed.
Current native build passed cmake --build build/native -j2 under1800s. Solver rebuilt from a210MiB project-local copy at build/task025-solver/src/BFM_RL_HC_TEST, external common/config/rules inspection-only symlinks; no reference source/executable changed. PATH=/usr/local/cuda-12.4/bin:$PATH timeout1800 /usr/bin/time -v make -j2 charles_ig_gpu.exe CHANNEL_SGS_LOCAL=1 CHANNEL_SGS_ROOT=/home/hcairney/channel_sgs CHANNEL_SGS_BUILD=/home/hcairney/channel_sgs/build/native CS_PHASE2=0;12.75s peak434388KiB exit0; copied to build/task025-charles.exe. Logs evidence/task025/{native-build,solver-build}.log. No device/GPU/CFD execution, no fresh smoke prepared or launched.
BLOCKER for AC4: existing preparation cannot represent1000 episodes even with only2 tracked cells and fixed shared tracking. CPU-only real-input fixture probe, exact retained script evidence/task025/probe-long.py and result long-preparation-blocker.json:1000x(1000+4000)=5million steps rejected before run directory creation with "Episode/tracking schedule exceeds bounded native metadata"; CFD input unchanged. Explicit ordinary settings retry_records1001 overhead1GiB live_memory2GiB history2GiB solverhost4GiB get past budget checks, but prepare expands the shared selection into every policy and enforces1048576/8-8192 bytes. Native LocalRows enforces1048576/8 and serializes entire resolved schedule into every episode manifest. Arbitrarily increasing only the preparation ceiling would therefore not solve native/wire/admission limits safely. Request user decision before changing these schedule/metadata contracts: allow a focused bounded shared-schedule representation fix in existing paths (no new campaign/launch infrastructure), or revise/defer the1000-episode preparation criterion. Do not silently reduce requested episode count, claim template validated or execute GPU before other implementation pieces are in place. All AC/DoD still unchecked; task In Progress.

Planning-only continuation requested by user: support BOTH tracking lifetimes (fixed and episode), explain/agree decisions now, record plan for a fresh agent; do not implement the storage fix in this planning session. Confirmed current behavior: tracking.py uses deterministic SHA256 stream + partial Fisher-Yates; uniform samples globally without replacement; uniform_bin equalizes bin allocation with randomly assigned remainder, rejects insufficient bin populations. Fixed random inputs deliberately exclude environment/episode IDs; episode inputs include both, so fresh names change selections in episode mode. All selections are made/validated at preparation. Fixed is stored once in sequence.json but episodes.inc expands it; episode mode already stores distinct complete records. rows.inc additionally precomputes local indices+eta for every episode under256KiB total limit and puts full resolved schedule in every episode manifest, besides its own selection. Therefore fixed-only deduplication or raising one ceiling is insufficient for requested both-mode support.
Proposed decisions awaiting user approval (NOT agreed implementation contracts yet): (1) preserve exact current sampling algorithms/seeds/identity inputs and prepare all draws upfront; (2) retain common run/tracking information once, fixed selection once, distinct per-episode selections once each; resolve/cache native local indices+eta only for current episode, while waiting and before flow advancement; (3) new live episode records remain independently checkable/self-contained for current selection, settings and actual deployment, bind to a run-plan hash and episode index/identity, but do not embed all other episodes; keep old offline artifacts/retained v6 evidence readable and unchanged, explicit versioning/dispatch instead of weakening validators; (4) minimum supported qualification target1000 episodes x128 tracked cells for both lifetimes, preserve both sampling methods, explicit preflight limits/budgets for larger settings, no unlimited-size promise; (5) preparation-check long template in both lifetimes CPU-only, small connected native/Python tests for both, only previously authorized fixed-tracking four-episode actual GPU smoke required; no new GPU fault or per-episode GPU campaign, no long run/resume implementation. Need user confirmation/change before approved plan replaces proposed design.
<!-- SECTION:NOTES:END -->
