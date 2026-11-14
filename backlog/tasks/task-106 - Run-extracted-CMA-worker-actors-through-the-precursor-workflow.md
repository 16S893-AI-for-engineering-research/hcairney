---
id: TASK-106
title: Run extracted CMA worker actors through the precursor workflow
status: In Progress
assignee:
  - '@codex'
created_date: '2026-11-14 08:05'
updated_date: '2026-11-14 08:24'
labels: []
dependencies: []
references:
  - src/channel_sgs/precursor.py
  - src/channel_sgs/cma_storage.py
  - src/channel_sgs/snapshots.py
  - docs/precursor.md
  - docs/local-actor.md
type: feature
ordinal: 104000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users need to evaluate the exact actor assigned to a particular CMA worker in a separate fixed-actor precursor run, with existing settling and collection diagnostics. Campaigns such as runs/cma-Re550-L0-sens03-w250k retain deployed snapshots in segment candidates.bin files and assignment/result metadata in records.jsonl, but precursor preparation currently accepts only pretrained JSON artifacts. Preserve the original deployed actor rather than converting it back to a training artifact. Scope is Python tooling, automated tests, and documentation only: no native/CharLES changes or rebuilds, no solver verification run, and no new cumulative warmup diagnostics. Reusing an actor does not reproduce its original flow history.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 An extraction command selects a saved CMA actor by campaign segment, worker, and generation or worker episode; missing or ambiguous selections fail clearly.
- [ ] #2 Extraction verifies saved snapshot length and hash and produces the exact actor.dpg bytes, the saved deployment contract as trusted-contract.json, and provenance identifying the segment, worker, generation, episode, snapshot hash, and recorded-result availability.
- [ ] #3 Extraction requires a matching recorded result by default; prepared-only assignments are available only through an explicit option and are clearly labelled as such.
- [ ] #4 Precursor configuration explicitly supports an existing deployed snapshot with an independently supplied expected contract and complete-file SHA-256, while existing pretrained-JSON configurations remain supported unchanged.
- [ ] #5 Snapshot preparation validates file integrity, expected hash, deployment contract, supported network/execution and source-field compatibility, and zero parameter noise; incompatible or damaged inputs fail before solver execution.
- [ ] #6 The prepared precursor actor is byte-for-byte identical to the extracted snapshot and retains its original complete-file hash; the contract and new inputs participate in existing input retention, integrity checks, provenance, and resource accounting.
- [ ] #7 Snapshot-based precursors reuse the existing fixed-actor settling and collection schedule, generated solver configuration, instantaneous diagnostics in both phases, collection-only cumulative diagnostics, window summaries, and final restart without changing the solver interface.
- [ ] #8 Automated tests cover extraction selection and result filtering, exact-byte/hash preservation, invalid inputs and compatibility failures, generated precursor configuration, and regression coverage for the pretrained-JSON route; no CFD or short solver run is required.
- [ ] #9 Documentation explains extraction and precursor configuration, fresh run directory requirements, existing diagnostic directives and phase coverage, and that no native rebuild is needed for an executable already supporting these features.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add a CPU-only CMA extraction command selecting a unique segment/worker/generation or worker episode, requiring a matching result unless explicitly overridden; preserve saved bytes and contract with provenance.
2. Add explicit precursor actor format, expected contract and SHA-256 inputs; validate deployed snapshots and reuse existing scheduling, retention, diagnostics and integrity checks.
3. Add focused tests and run precursor/storage/snapshot regressions without solver execution.
4. Document extraction, configuration, phase coverage and compatibility limits.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User requires every development test on debug-gpu. Initial local baseline timed out (no surviving process); all subsequent tests use CPU-only default_group/debug-gpu, 1 node/task, 4 CPUs, 16 GiB, 15 minutes, no GPU/native build/solver run.

Implemented cma-extract-actor and explicit deployed_snapshot precursor inputs, retained byte-for-byte with expected contract/hash checks and existing resource/pin accounting. debug-gpu baseline job 6247311: 226 passed; red extraction job 6247312 demonstrated missing module; red precursor job 6247322 demonstrated missing configuration fields. First green job 6247327: 247 passed, 1 test setup failure (default fixture was already compatible with optimized execution); corrected fixture to use tanh. Focused job 6247340: 26 passed, including pi10/batched and pi5/optimized, extraction-to-precursor CLI path and tamper checks. Documentation updated; no solver/native work.
<!-- SECTION:NOTES:END -->
