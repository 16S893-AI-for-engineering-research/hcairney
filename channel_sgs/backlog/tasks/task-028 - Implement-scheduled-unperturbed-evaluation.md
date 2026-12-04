---
id: TASK-028
title: >-
  Report live-training scores and publish best behavior and scheduled base
  actors
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:16'
updated_date: '2026-11-01 17:29'
labels:
  - stage-6
milestone: m-5
dependencies:
  - TASK-025
references:
  - implementation_plan.md
documentation:
  - docs/training-reporting.md
  - docs/task028-results.md
type: task
ordinal: 28000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Agreed replacement scope for proposal M6.3: live-training score reporting, best observed behavior-actor retention, and scheduled base-actor publication. This supersedes the original in-training unperturbed evaluation proposal and affected evaluation wording in implementation_plan.md.

Every complete, validated training episode reports global-volume absolute normalized error independently of its learning return. Retain the exact deployed behavior actor with the lowest observed error, and publish immutable unperturbed learner/base actors on a configured schedule. These are candidates for later evaluation, not evidence of independently measured policy superiority.

Task 28 deals only with the live training run. It adds no evaluation episodes, extra CFD steps, evaluator process, or evaluation-flow protocol. Separate CharLES evaluation, its metrics/costs, pilot analysis, and scientific comparison are deferred to later task work. Do not expand the learning-return configurations supported by the live runner.

Minimize files: episode errors belong in one common file per training segment; use compact shared publication/improvement records and reuse identical immutable snapshot contents. Preserve segment history across restart rather than rewriting old output.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Review TASK-025 handoff, TASK-026/027 checkpoint/restart contracts and current code before planning; coordinate with in-progress restart work. Document relevant CPU/GPU/CFD budgets before execution; no expensive execution is authorized by this requirements update. Keep changes local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Each complete, validated live-training episode reports finite positive-sign global-volume absolute normalized error (lower is better; zero allowed), independent of the learning return. Reuse the existing collection-time mean-profile, bin-volume, reference and normalization-floor contract; exclude warmup. Do not change learning labels or expand supported learning objectives. Document the corresponding negative return and independently verify the calculation.
- [x] #2 Write episode errors progressively to one common file per training segment, not one score file per episode. Records identify run, segment, episode, actual deployed behavior hash, base version, scoring/configuration identities and collection endpoint sufficiently for independent interpretation. Minimize auxiliary files with compact shared records; preserve completed records after interruption without presenting partial records as completed episodes.
- [x] #3 Select the best observed training behavior only from complete, validated episodes, replacing it only for strictly lower global-volume absolute error; ties retain the earlier winner. Save the exact immutable actor deployed during the winning episode, including its exploration/deployment provenance, not the post-update base actor. Retain a compact history of improvements. Label this best observed training behavior, not best independently evaluated policy.
- [x] #4 An [evaluation] section in the existing live-run TOML declares a positive integer export interval measured in completed training episodes and a boolean enabling/disabling periodic exports. Initial and final base-actor exports are always enabled. Resolve and serialize these settings; the interval is a run-specific setting. Periodic exports occur after the episode learning cycle, including legitimate not_ready outcomes. No evaluation simulation runs during live training.
- [x] #5 Export immutable unperturbed current base-actor inference snapshots with no added parameter noise. Include run/segment, completed training episode, base version, optimizer-update counts, deployment hash and observation/action/configuration provenance. Record each scheduled point even when actor weights are unchanged; identical immutable snapshot contents may be shared. If periodic and final points overlap, publish once and mark final. Initial means logical run start, not every resumed process; final means successful configured run completion, not interruption/checkpoint creation. Actor exports are not restart checkpoints.
- [x] #6 Reporting, best selection and scheduled publication add no CFD steps and change neither continuing-flow lifecycle, policy/exploration scheduling or random draws, replay admission/sampling, optimizer updates nor training counters. Reuse existing terminal statistics rather than requiring optional diagnostics. When TASK-035 diagnostics are enabled, its final global-volume absolute return equals the negative of this episode error within existing numerical bounds; its per-bin, squared and intermediate cumulative diagnostics remain unaffected. Do not require TASK-035 implementation or enablement for reporting.
- [x] #7 Preflight and serialize finite storage/file-count and memory bounds for the configured finite run: retain all scheduled base publications while sharing identical contents, one current winning behavior snapshot, compact records, and older winners still referenced by retained checkpoints. Do not delete checkpoint-required contents; remove unreferenced superseded winners safely. Creation/write/flush/publication failures are explicit rather than silently losing promised records or winners. Publish complete contents before exposing valid references; prevent conflicting overwrites.
- [x] #8 Extend checkpoint/restart state with best score/winner provenance and verified immutable snapshot references, export schedule/publication position and committed score-record position. Preserve checkpoint-required files and verify referenced contents/hashes. Resume continues training episode counts, best selection and periodic schedule from the restored checkpoint, writes a new segment score file and creates no extra initial export. Added publication state introduces no new solver-state capture requirements.
- [x] #9 Define segment-safe retry and latest-checkpoint recovery only, preserving TASK-027 latest-only resume. Overlapping episode numbers and regenerated scores/exports in different segments are allowed after uncheckpointed work, with distinct segment identities and checkpoint ancestry; do not require identical regenerated results. Keep old segment output historical, but results beyond LATEST must not influence resumed best or schedule. Within a segment, retries must not duplicate committed completions/publications; conflicting contents under the same identity fail. Handle interruption between score, winner, export and checkpoint writes without claiming incomplete work committed.
- [x] #10 Bounded automated tests cover independent global-volume absolute scoring across supported learning-return settings; exact winning deployed weights, strict improvement/ties and invalid/incomplete exclusion; exports without noise or extra learning/RNG effects; initial/periodic/disabled/unchanged/final-overlap; compact segment output; storage bounds and missing/tampered files; publication failure/retry safety; checkpoint/resume including interruption, latest-only enforcement, overlapping segment episodes and checkpoint-pinned winner retention. Document schema/settings/commands, distinguishing CPU/native checks from GPU/CharLES verification and scientific validity. Expensive runs require fresh explicit budget and approval.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Keep TASK-027 LATEST-only selection unchanged. Add strict resolved [evaluation] periodic_exports/export_interval settings and finite reporting resource estimates before preparation creates output.
2. Test-first add independent fixed global-volume absolute scoring; reuse validated terminal summaries without changing learning objectives.
3. Add one fsynced segment journal containing score/improvement and base-publication records, shared immutable inference snapshots, strict ties/exact deployed winners and retry-safe writes. Publish contents before references; safely collect only superseded unpinned winner contents.
4. Integrate handoff scoring, initial/post-cycle base exports and successful-final labeling with no RNG/learning/solver changes. Extend checkpoint manifest/state with journal prefix and immutable references; verify on capture/preflight/restore, preserve histories and checkpoint pins, restore into fresh segment without initial export.
5. Bounded CPU tests for scoring/provenance/scheduling/no-effects/failures/retention/connected latest resume; update docs, examples, implementation plan and exact evidence/handoff. No expensive execution. Read finalization guide and check only objectively verified criteria.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Requirements-only update approved by user in this conversation. Original in-training evaluation scope and four acceptance criteria replaced; implementation has not started for TASK-028. Keep To Do/unassigned with criteria unchecked. Evaluator operation and evaluation-flow protocol are intentionally deferred, not open decisions blocking this task. No new evaluator task was created here.

User confirmed regenerated information after restoring an older checkpoint is acceptable: preserve both segments, distinguish their identities, and continue best/export state from the checkpoint rather than later abandoned-segment records. One-current-best retention has the explicit exception for older winners pinned by retained checkpoints. Initial/final are logical-run events, not per-process events. Exact filenames, fields, safe-write mechanics and run-specific interval values remain implementation details within these contracts.

Coordinate the shared scoring definition with TASK-035 without broadening its diagnostics scope or the live runner learning objectives. Review current TASK-027 work before implementation; this update does not change its files, status or ownership. Historical GPU permissions are not inherited. No source changes, tests, builds, solver execution or implementation completion are claimed.

Initial implementation review: TASK-025/026/027 handoffs and current returns/resume code inspected; TASK-027 is now Done and working tree initially clean. Clarification requested before implementation: TASK-028 AC9/10 require older-checkpoint branch recovery, but current production live-resume deliberately accepts only committed LATEST (resume.py latest_checkpoint/prepare_resume; cli.py; docs/restart.md). Proposed resolution is explicit selection of a retained committed checkpoint, retaining LATEST as the default, with fresh segment ancestry and no automatic fallback or checkpoint rewriting. Await user confirmation whether this production restart extension belongs in TASK-028 or whether only publication-state tests should cover hypothetical older restore. No source changes, tests, builds, GPU or CFD execution performed; no historical execution permission inherited.

User clarification supersedes earlier older-checkpoint language: do NOT extend restart selection. Only LATEST may resume, per TASK-027. Historical retained checkpoints may pin older winners but are not selectable recovery points. Beyond-LATEST uncheckpointed work remains historical and cannot influence resumed reporting state. CPU-only budget for implementation: one numerical thread, CUDA hidden, <=300s per test command, <=20 minutes cumulative test execution, <=2GiB target host RSS, <=128MiB new test evidence. No native rebuild, GPU query/workload or CFD execution authorized/planned.

Implemented CPU-only reporting slices: strict [evaluation] export_interval/periodic_exports, finite serialized reservations, independent positive global-volume absolute scoring from validated terminal summaries, one fsynced segment training-records.jsonl, content-shared immutable actors, exact deployed strict-improvement winner/tie retention, initial/post-cycle/final exports and final-overlap promotion. Reporting extends checkpoint manifest/tagged state with verified journal prefixes and snapshot references, protects retained/staging checkpoint pins, discards beyond-LATEST best/schedule on fresh-segment restoration, and leaves resume.py/CLI latest-only unchanged. No RNG, solver protocol/native fields, replay/learning configuration, or existing numerical bounds changed. Production serve/resume CPU tests exposed insertion-order reconstruction from canonical manifest metadata; fixed restore to use the saved tagged state after verifying equality to the manifest copy. Independent checkpoint comparison normalizes only new execution-dependent reporting metadata and continues comparing scores, observed sums, winning hashes, settings, counters and schedules. Development evidence under evidence/task028. First bounded full partitions: core368pass177.67s, connected87pass136.27s, remaining1350pass182 optional native-device skips130.32s; final regression/closeout review pending. New docs/training-reporting.md defines schema, retention, failures, budgets and commands. No GPU/CFD query, build or execution; optional native device tests remain skipped, no physical/long-run claim.

Final CPU closeout: all 50 new reporting cases pass (7.12s). Exhaustive disjoint final suite1809 passed/182 optional native-device executable skips: core368pass176.74s peak370804KiB; connected87pass135.21s peak355148KiB; remaining1354pass182skip126.68s peak392068KiB. Exact environment/commands, acceptance evidence map, changed paths, deferred template/launch/resume/inspection handoff and verification limits are in docs/task028-results.md; schema/settings/durability/bounds in docs/training-reporting.md. Logs/source hashes retained under evidence/task028 (116KiB before source receipt); git diff --check passes. All test commands <=300s; cumulative repeated/development testing remained below20min, RSS below2GiB target. Reporting hard caps8GiB/65536files/256MiB additional reservation, with existing checkpoint inspection scratch separate, are serialized and history charged before a new journal. Final-point promotion occurs at successful finite finish after mandatory checkpoint, never at interruption/capture. Actual checkpoint publication interruption tests cover before-directory/before-pointer/after-pointer failures; both retained and conservative staging-manifest pins are protected, while only LATEST affects resumed state. User latest-only clarification is implemented; no old-checkpoint selector or fallback added. No solver/native runtime source change, adapter/original build, GPU query/workload, CharLES run, old checkpoint/pin rewrite, scientific validity or long-run verification; TASK-035 diagnostic enablement and later pilot/evaluation gates remain deferred. No expensive execution authorized.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented training-only global-volume absolute score reporting, exact strict-improvement deployed-behavior retention and scheduled unperturbed base inference candidates in one progressive journal per segment with shared immutable contents. Added strict [evaluation] settings, finite reporting reservations and verified checkpoint reporting state/pins. Resume stays LATEST-only and ignores beyond-checkpoint observations while preserving segment history. CPU1809pass/182optional skips, including50 new cases and production managed serve/resume transport; git diff --check passes. Contracts/evidence/commands: docs/training-reporting.md and docs/task028-results.md. No new GPU/CharLES or scientific/long-run qualification.
<!-- SECTION:FINAL_SUMMARY:END -->
