---
id: TASK-015
title: Audit Stage 3 offline collection evidence and document remaining validation
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-28 01:27'
labels:
  - stage-3
milestone: m-2
dependencies:
  - TASK-014
  - TASK-007
references:
  - implementation_plan.md
  - docs/episode-artifacts.md
  - docs/episode-artifacts-validation.md
  - scripts/check_task014.py
  - src/channel_sgs/collection_check.py
  - docs/offline-collection-audit.md
modified_files:
  - docs/offline-collection-audit.md
  - docs/verification.md
  - tests/test_collection_check.py
  - tests/test_rows_writer.py
  - native/tests/episode.cpp
  - native/tests/rows.cpp
type: task
ordinal: 15000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M3.5. Source: implementation_plan.md §8 Stage 3; §§3, 5–6.

Independently audit the completed frozen-policy offline collection path against Stage 3 requirements. Reuse preserved TASK-011–014 runs, tests and evidence; verify that the implementation and enforced checks support their stated conclusions. Own the consolidated requirement-to-evidence report and focused tests or integration fixes for demonstrated gaps, not another collection implementation or a duplicate CFD campaign.

Audit-first, CPU-first scope: inspect current code and prerequisite handoffs, verify identities and rerun existing independent package/scoring/unchanged-flow checks on retained TASK-014 final-v2 artifacts, writing new audit reports. Add small CPU tests only where coverage is missing. Document concrete CPU/time/memory/output limits before execution. Preserve historical runs/reports and existing user changes; never relaunch, overwrite or resume completed evidence.

No new GPU/device execution, solver builds or CFD runs are planned or authorized by this scope update. Ask for explicit approval with the identified evidence gap and proposed resource budget before any such execution. Stop and consult the user on timing/scoring/flow contradictions or changes to agreed contracts. Keep project-specific work local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.

Document deferred longer-run questions, required inputs, resource estimates, analysis/pass-fail checks and approval requirements. A validated longer-run configuration, new expensive run or interrupted-episode resume command is not required to complete this audit. Explicitly state that interrupted-episode recovery is unsupported. Learner admission/replay, live communication, recovery, multi-rank rows, performance and scientific validation remain later work.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Every Stage 3 requirement is mapped to inspected implementation, concrete tests/checker assertions and retained evidence, with limitations and any missing evidence explicit; documentation claims alone are not treated as verification.
- [x] #2 Preserved final TASK-014 artifacts pass existing independent package/source, scoring and exact unchanged-flow/restart checks under newly named audit reports. Relevant input, implementation/build and artifact identities are checked; historical outputs are not overwritten and any identity mismatch is explained before relying on evidence.
- [x] #3 Critical connections are reviewed: preparation-to-successful-completion row acceptance; policy replacement/warmup/collection; deterministic global cell/bin selection; all-cell temporal accumulation/source summaries/returns; pending-to-final publication; and resource preflight versus actual buffering. Include coordinate-only critics, chunk completeness and continuous multi-episode flow. Findings are resolved or recorded as blockers.
- [x] #4 Demonstrated coverage gaps receive focused tests or integration fixes, preferably CPU-only; adequate existing tests are reused. Check whether verification-tool rejection cases and failure after earlier successful collection are covered, without assuming defects or requiring redundant tests.
- [x] #5 A consolidated report records exact audit commands/results and changed paths, separates inspected and CPU-rechecked evidence from reused device/solver evidence, and clearly distinguishes bounded infrastructure verification from unexecuted long-run, physical, performance, multi-rank, learner/live and recovery gates.
- [x] #6 Deferred longer-run questions, required inputs, resource estimates, expected artifacts and analysis/pass-fail checks are documented without inventing scientifically adequate durations. No new GPU/CFD execution or runnable longer-run configuration is required; any proposed expensive follow-up needs separate explicit approval. Interrupted-episode recovery remains unsupported.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record inspected and changed paths, exact bounded CPU/checker commands/results, source/input/artifact identities and resolved run-affecting settings so a fresh-context successor can reproduce the audit. Preserve historical evidence and distinguish reused reports from newly executed checks.
- [x] #2 Resolve in-scope findings or explicitly record blockers; do not mark a requirement verified solely because an earlier task is Done. Separate implemented, inspected, CPU-rechecked, previously device/solver-verified and pending checks; do not claim physical validity or later milestone gates.
- [x] #3 Document deferred validation questions, prerequisites, resource estimates, expected artifacts, analysis/pass-fail checks and explicit approval requirements. A validated long-run configuration or resume command is not required; state unsupported interrupted-episode recovery and require approval before new GPU/CFD work.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect Stage 3 requirements, prerequisite handoffs, implementation and preserved final-v2 evidence; check identities before reliance.
2. Record concrete CPU/time/memory/output budgets; rerun independent package/source, scoring, exact unchanged-flow and lifecycle checks into fresh TASK-015 reports. No production-native/solver builds, GPU or CFD execution; existing host-only CPU test fixture compilation allowed within declared limits.
3. Review critical lifecycle, selection, scoring, publication and buffering connections and existing failure/rejection coverage. Add focused CPU coverage for native comparison-reader rejection and failure after prior accepted collection/chunk output, without production changes.
4. Write consolidated requirement/evidence audit and deferred-validation handoff; record exact commands, settings, identities and explained test-source changes; recheck preservation, verify criteria and finalize.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved scope clarification: TASK-015 is primarily an audit with targeted tests as necessary, not a repeat of TASK-014 solver integration. TASK-014 reports 724 CPU tests, 5 host serializer tests, 182 device/native tests and final four-episode/16-step solver verification: 1024 rows/20 chunks, exact 16 source/16 native snapshots and 37 restart fields, all six scoring choices inside unchanged TASK-012 bounds. These are starting evidence to inspect, not TASK-015 audit results.

Retain the stated statistics limitation: the CFD checker verifies full-population denominators and interval/terminal consistency; independent device fixtures establish strict counting rules. It does not independently reconstruct every raw action across all CFD cells. This combined evidence is acceptable absent a concern found during review; do not add a full-population reconstruction merely to expand the audit.

This update changes task requirements only. Leave TASK-015 To Do and unassigned; no audit implementation, tests, acceptance checks, GPU/CFD execution or completion claims are authorized/performed by this task-text update. Record the execution plan when the audit is picked up.

Initial audit identities all match: 28 source/build, 19 inputs, 27 implementation entries, 186 TASK011 +181 TASK012 +420 TASK014 artifacts. Fresh package/source and exact flow/scoring checks pass into evidence/task015 only. Narrow CPU coverage additions exercise malformed native comparison evidence and failure after earlier accepted collection/chunk output; no production collection changes. CPU host fixture compilation only, no solver/CUDA builds or execution. Full current CPU suite:734 passed/187 expected skips. Detailed report and preservation recheck underway.

Final report: docs/offline-collection-audit.md, discovery link docs/verification.md. Fresh evidence/task015/{identities,artifacts,comparison,trace,preservation}.json all pass. Independent artifact/source check15.04s; exact flow/scoring65.49s:1024 rows/20 chunks, exact16 source+16 native snapshots and37 final restart fields, all4 episodes/all6 scoring choices inside unchanged frozen budgets. Trace:16 steps/4 excluded warmup/12 contributions/8 row opportunities. Initial28 source/build+19 inputs+27 implementation+787 artifact entries matched; final preservation retains all production sources/libraries/executable/inputs/artifacts and reports exact deliberate host-test/doc hash differences. First final helper stopped on known edited host drivers; narrow test-only allowlist added and fresh preservation-final.log passes5.81s. No unexpected mismatch, timing/scoring/flow contradiction or contract change. Targeted17 baseline→27 final; full734 passed/187 expected opt-in skips18.40s. New test-driver fault case first failed as intended then passed; no production defect claimed. git diff --check passes. No solver/CUDA build, GPU/device test or CFD run; reused182 device and5 optional host checks remain historical. Resource limits and deferred scientific/longer-run questions/inputs/estimates/checks/approval documented; interrupted-episode recovery unsupported.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Completed CPU-first Stage3 audit and requirement/evidence map in docs/offline-collection-audit.md. Rechecked pinned final-v2 inputs/build/source/artifacts; fresh independent reports pass1024 rows/20 chunks, all6 scoring choices across4 episodes, exact16 source/16 native snapshots and37 restart fields, and continuous16-step lifecycle. Added focused CPU rejection and post-success failure coverage without production changes;734 CPU tests pass/187 expected skips. All historical artifacts preserved; deliberate host-test/doc identity changes explicitly recorded. No new GPU/device/CFD execution or solver build. Deferred validation inputs/resources/pass-fail checks and separate approval requirements documented; interrupted recovery unsupported.
<!-- SECTION:FINAL_SUMMARY:END -->
