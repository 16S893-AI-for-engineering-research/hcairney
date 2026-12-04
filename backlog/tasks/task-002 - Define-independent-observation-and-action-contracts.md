---
id: TASK-002
title: Define independent observation and action contracts
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 00:09'
labels:
  - stage-1
milestone: m-0
dependencies:
  - TASK-001
references:
  - implementation_plan.md
type: task
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.2. Source: implementation_plan.md §§2, 4, 7, 9, and §8 Stage 1.

Independent schemas prevent actor/critic feature conflation and coefficient misinterpretation. Own schema identifiers/order/dimensions/scaling/precision, signed eta, supported initial MLP activations/layout and clipping endpoint derivative decisions. Exclude GPU arithmetic and model fitting.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Versioned actor and critic contracts permit pi5/pi10 actors and independently selected pi5/pi10 critics with optional signed eta or coordinate-only Q(eta,a); action is always a separate critic argument.
- [x] #2 Direct clipped C_S² bounds are finite, nonnegative and strictly ordered; bounds are distinguished from solver viscosity limits and future signed actions are not accepted.
- [x] #3 Supported architecture/activation set, learner/deployment precision, clipping endpoint derivative and feature numerical definitions are explicit and serialized.
- [x] #4 Bounded schema/compatibility tests cover every allowed observation pairing, invalid configurations, eta convention and endpoint semantics; GPU feature implementation is not required here.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Extend the closed TOML schema with independent observation/action settings and a versioned serialized contract; preserve established feature formulas by inspection only of reference/selected solver sources.
2. Add test-first CPU contract helpers for signed eta, direct clipping and endpoint derivatives; define independent MLP layouts and float64-learning/float32-deployment conversion without model fitting or GPU arithmetic.
3. Expose contract metadata/identity in read-only inspection and document all fields, numerical definitions, compatibility rules and successor checks.
4. Run bounded CPU regression and CLI smoke tests; record commands, paths, limits and handoff. Budget: <=5 minutes per CPU command; no GPU/CharLES/CFD runs or expensive validation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Agreed implementation decisions (clarification only):
- Fully connected MLPs with configurable hidden-layer widths and tanh or ReLU hidden activations; default ReLU and two hidden layers of 8 neurons each. Linear scalar actor output followed by direct action clipping.
- Clipping derivative is zero at and outside both action bounds, and one strictly inside.
- Default actor observation is pi5; default critic is coordinate-only Q(eta, a), with action a a separate argument. Other required independent pairings remain supported.
- User approved float64 learning for actor and critic, with float32 actor deployment. Preserve float64 training weights and optimizer state. Form the parameter-perturbed behavior actor in float64, then export a separate float32 copy of its weights and biases for float32 deployment inference; do not round the training model in place. The critic remains learner-side.
- Serialize learner/deployment precision and the conversion convention. Replay must retain actions actually executed by the deployed snapshot, not reconstructed float64 predictions. Later export/device tasks must explicitly check conversion and CPU/GPU output differences with documented tolerances; this task defines the contract and does not establish GPU parity.
Task remains To Do. No implementation, tests, solver/GPU runs, or verification have been performed as part of this clarification.

Implemented TASK-002. New paths: src/channel_sgs/contracts.py, tests/test_contracts.py, examples/observations-actions.toml, docs/observations-actions.md. Updated src/channel_sgs/{config,inspection,cli}.py, tests/test_inspection.py, README.md, docs/{configuration,verification}.md. Full resolved contracts, field defaults, source provenance, compatibility/version rules and successor obligations are documented and serialized in read-only inspection. Optional TOML v1 section adds explicit defaults, so historical configuration identities change (documented); no runtime behavior enabled.
Defaults: independent pi5 actor and Q(eta,a) critic; ReLU [8,8] networks; direct C_S² clip [0,0.5]; derivative 0 at/outside endpoints, 1 strictly inside; signed eta=y/h, h=1. Float64 actor/critic learning and optimizer state; independent perturbed float64 behavior copy followed by separate float32 deployment copy. Deployment-rounded bounds serialized and finite/order checked, including overflow/collapse rejection. Source-field precision must be declared by later snapshot/case metadata, not inferred from weight precision. Executed actions must be retained in replay.
Budget recorded before testing: <=5 minutes per CPU command; no GPU/solver/CFD or expensive runs. Test-first missing API/metadata and missing float32-bounds validation failures observed before implementation. Final .venv/bin/python -B -m pytest -q -p no:cacheprovider => 103 passed in 0.75 s (Python 3.13.13). .venv/bin/python -m pip check => passed. git diff --check plus new-file whitespace checks => passed. bash scripts/check_isolation.sh > /tmp/channel-sgs-task002-isolation.log 2>&1 => exit 0; clean wheel install with reference projects/checkout/solver hidden and sandbox network disabled, 103 passed in 0.54 s (Python 3.11.5), dependency checks, human/JSON inspection and invalid-example exit codes passed. All ten observation pairings, invalid settings, eta, endpoint/nearest-inside semantics, identities and exact bound conversion covered. No new runtime dependencies.
CLI smoke: .venv/bin/python -B -m channel_sgs inspect examples/minimal.toml and examples/observations-actions.toml, each with and without --json, all passed; parsed JSON asserted full_run_ready=false and serialized bounds; human output included contract identity. Exact reproducible commands, versions and paths in docs/verification.md TASK-002 section.
Implemented/small-test verified: closed schema, serialized contracts/compatibility, scalar eta/clipping references and inspection. Long-run verified: none. Blocked in-scope checks: none. GPU arithmetic/parity, actual weight export, autodiff gradients, CharLES integration, fitting/training and scientific validity remain later-task checks; no solver/GPU started and no reference/solver code changed. No validated CFD config, checkpoint or long-run launch/resume/analysis command exists for this contract-only task; not handed off as passed. Later exporters/device/learner tasks retain their prerequisites and must obtain explicit approval for expensive execution. No pending milestone gate claimed passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented independent versioned actor/critic observations, direct C_S² action/endpoint rules, explicit MLP/feature/precision contracts and strict TOML/inspection integration. Verified 103 CPU tests locally and 103 in a clean wheel sandbox without reference projects or solver; CLI smoke/dependency/whitespace checks passed. Specification/example: docs/observations-actions.md and examples/observations-actions.toml; reproducible evidence and limits: docs/verification.md. No GPU/CFD runs, model fitting or solver integration claimed.
<!-- SECTION:FINAL_SUMMARY:END -->
