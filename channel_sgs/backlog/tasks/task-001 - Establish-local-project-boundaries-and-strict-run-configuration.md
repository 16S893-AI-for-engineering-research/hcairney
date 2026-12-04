---
id: TASK-001
title: Establish local project boundaries and strict run configuration
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:12'
updated_date: '2026-10-24 23:04'
labels:
  - stage-1
  - contracts
milestone: m-0
dependencies: []
references:
  - implementation_plan.md
type: task
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M1.1. Establish a self-contained foundation so later components cannot accidentally depend on the RANS or smarties implementations. Source: implementation_plan.md §§1, 7, 8 Stage 1, 9.

## Purpose and scope
Provide local package/build/test entry points, declared dependencies, a documented external CharLES adapter interface, strict versioned run configuration, and safe inspection/dry-run. This task does not implement models, numerical preprocessing, live transport, solver integration, or CFD runs.

## Agreed implementation decisions
- Use a standard Python package under channel_sgs/, pyproject.toml for packaging/dependency declarations, TOML run configuration, and pytest for bounded CPU-only foundation tests. Choose and document the supported Python version after inspecting the available environment. Exact package layout and command names are implementation choices; no further user decision is required.
- Start with one run-configuration file. Resolve relative paths against that file's directory. Document defaults explicitly. Do not add environment-variable or command-line setting override layers in this task; selecting a config file and inspection output format is allowed.
- Include an explicit configuration version. Change it for incompatible changes: renamed/removed fields, changed meaning or units, behavior-changing defaults, or newly mandatory fields that break existing configurations. Optional fields with behavior-preserving defaults and new supported options may be added within the same version. Reject unknown fields and unsupported versions clearly; older code may reject newer fields even within the same version. Record the project revision alongside the resolved configuration when available, with an explicit unavailable marker otherwise.
- Later tasks may add configuration fields and their validation as needed. Define explicit named sections and a documented component-validation extension mechanism; do not accept unrestricted extras or silently ignore unknown fields. Keep basic parsing/type/value/capability checks separate from component-specific checks. Unimplemented or unavailable checks must never be presented as passed. The implementer must document which fields/checks exist now and how successors add them.
- Initial supported scope remains one environment, one MPI rank, synchronous episode-boundary updates, channel geometry, nonnegative SGS actions, and every-step action inference. Reject explicitly requested unsupported capabilities such as multiple environments/ranks, asynchronous training, backscatter, or held-action inference. This is capability validation, not implementation of those runtime systems.
- Inspection provides readable output plus optional JSON, resolved settings with explicit defaults and paths, a stable resolved-configuration identity, project revision, and relevant declared dependency/artifact identities where available. Document the stable hashing/serialization rules. Report validated, unavailable, and not-yet-implemented checks separately. State the file-existence/identity checks performed; do not fabricate identities or claim full-run readiness. No writes by default, CFD advancement, exploration-noise draws, model updates, or solver/GPU startup.

## CharLES boundary
The intended external solver source is ../charles_sources/CharLES_Save_newNudging_BL_TensorSGS/src/BFM_RL_HC_TEST/ (relative to channel_sgs/). Inspect its build setup to document requirements and expected connection points. Supply dependency locations explicitly rather than discovering/reusing smarties implementation files. Project-owned adapter logic stays under channel_sgs/; necessary calls/hooks in this selected external CharLES source are allowed in later integration tasks. Task 1 documents this arrangement and does not modify the solver or implement those hooks. Preserve existing smarties behavior.

## Independence and verification
RANS and smarties are inspection-only references: no imports, compilation, linking, runtime loading, or symlinks to their implementation files. CharLES and declared third-party libraries are allowed external dependencies. Use a proportionate source/build/dependency review plus a clean installation/test run where the reference projects are unavailable. Achieve isolation without moving, renaming, or modifying those directories; document the method and its limits. Foundation installation/tests/inspection must not require CharLES, CUDA, or a running solver. Declare solver/GPU requirements separately. A C++/CUDA build scaffold is optional here; documented future code locations and build entry points are required, not a working solver build.

## Deferred decisions and successor boundary
Do not guess bin counts/tolerances, reference formats/units/mapping, model architecture/precision/clipping derivatives, DSM label interpretation, episode durations/cadence/tracking counts, noise/optimizer/replay settings, or transport/checkpoint formats. Tasks 2 onward own those decisions and their validation. Task 1 must provide an extension path, not placeholder scientific defaults or unrestricted unvalidated sections.

## Implementation handoff
At clarification time, channel_sgs/ contains the implementation plan and backlog but no package/build/test implementation. Reinspect current code and environment before starting. No further user decisions are blocking this foundation task. Keep work to implementation and bounded CPU tests; record the test budget before execution. No GPU/CFD or expensive validation is authorized by this task. Provide a valid minimal TOML example and invalid examples/tests sufficient for a fresh session to reproduce inspection and failures. Passing foundation tests does not establish solver integration or scientific validity.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Local Python package, pyproject.toml, pytest entry point and usage/build documentation exist under channel_sgs/. Python/third-party requirements are declared; CharLES/CUDA requirements and the intended external solver/adapter boundary are documented separately. Foundation installation and tests do not require a solver/GPU.
- [x] #2 TOML configuration has an explicit version, documented fields/defaults, config-directory-relative paths, and no setting-override layers. It rejects unknown fields, unsupported versions/capabilities and invalid basic values with clear errors. Versioning rules distinguish compatible additions from incompatible changes; a documented component-validation extension path does not silently accept unvalidated settings.
- [x] #3 Inspection supports readable and JSON output, reports resolved settings, a stable configuration identity and project revision/availability, and separates performed validation from unavailable/unimplemented checks. It performs no writes by default, solver/GPU startup, CFD advancement, exploration-noise draws or model updates.
- [x] #4 Bounded CPU tests cover valid minimal TOML, malformed/unknown/version/type/value/capability failures, documented defaults/path resolution, deterministic configuration identity, component-validation extension behavior and inspection side effects. Tests and documentation do not imply validation of unimplemented numerical components.
- [x] #5 Independence is checked by source/build/dependency review and an isolated clean installation/test/inspection run without RANS or smarties available, without modifying those directories. No reference-project files are imported, compiled, linked, loaded or symlinked; declared CharLES/third-party dependencies remain allowed.
- [x] #6 Python environment setup is documented using a Git-ignored local .venv without system-site-packages, a declared test extra and activation-optional commands. A separate temporary environment verifies clean installation (preferably from a built wheel); actual Python/dependency versions are recorded. Foundation setup requires neither Conda/uv nor a Python GPU stack; full learner-environment locking is explicitly deferred.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact test commands/results and resolved contracts for a fresh-context successor; distinguish implemented, small-test verified, long-run verified and blocked checks.
- [x] #2 Document any longer-run handoff with validated configuration, launch/resume commands, resources/budget, expected artifacts and success/failure checks; expensive runs require explicit approval.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Inspect environment and external CharLES build; document boundaries.
2. Add Python 3.11+ package and test extra; test-first strict TOML parsing and read-only inspection.
3. Document schema, extension rules, adapter/build locations, and reproducible setup.
4. Run bounded CPU tests, wheel build and isolated clean installation/test/inspection; review dependencies.
Budget: at most 5 minutes per CPU test/install command, no GPU/CFD or scientific runs. Use a temporary root with only copied project inputs and a clean venv to hide reference projects if OS sandboxing permits.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification: TOML configuration; versions track incompatible changes; compatible fields and validation may be added as needed. Confirmed target CharLES source and permitted future solver-hook exception to local-code placement. Remaining routine implementation choices are delegated; no further user decisions block TASK-001. Clarification only: task remains To Do, no implementation or verification has been performed.

Agreed Python environment policy (required implementation guidance):
- Use a project-local .venv/ excluded from Git, created with the selected interpreter via python -m venv .venv; do not enable system-site-packages or rely on reference-project environments.
- Declare test dependencies as a test extra in pyproject.toml. Document editable development installation with .venv/bin/python -m pip install -e '.[test]' and test/inspection commands using .venv/bin/python so activation is optional.
- Use a separate temporary virtual environment for the clean-install check; prefer installing a built wheel rather than the editable source. Keep the previously required reference-directory isolation checks: a virtual environment alone does not prove reference files are inaccessible.
- Do not require Conda, uv, or a Python GPU stack for the foundation. Solver/CUDA dependencies remain separate.
- Record the actual Python version and installed dependency versions used for foundation verification. pyproject.toml declares compatible dependencies, not a fully pinned environment. Full environment locking is deferred until learner framework and CPU/GPU requirements are settled; do not introduce speculative learner dependencies in this task.
This clarification changes documentation requirements only; implementation has not started.

Implemented closed TOML v1 parser, CPU-only inspection/CLI, schema and CharLES boundary documentation. Initial test-first missing-API failures followed by 36 passing CPU tests. Clean isolation first attempt reached successful wheel build but host bubblewrap lacks --clearenv; adjusting sandbox invocation to use env -i (same isolation scope). No solver/GPU started.

Completed foundation implementation and handoff in README.md and docs/{configuration,charles-boundary,verification}.md. Source paths: .gitignore, pyproject.toml, src/channel_sgs/, tests/, examples/, scripts/check_isolation.sh.
Verification: .venv/bin/python -B -m pytest -q -p no:cacheprovider => 37 passed (latest 0.54 s) on Python 3.13.13; pip check passed. bash scripts/check_isolation.sh => wheel built with setuptools 84.2.1, clean offline installation into separate temporary venv under system Python 3.11.5, 37 passed in 0.34 s, both inspection formats succeeded and invalid examples returned 2. Bubblewrap hid /home, /mnt, checkout and all reference/solver directories; network disabled; directories not modified. Source/import/build/dependency and symlink review passed. Versions and exact commands recorded in docs/verification.md.
Contract: strict TOML v1 with runtime/paths sections; no scientific placeholders; config-relative paths and explicit defaults; canonical JSON SHA-256 identity; read-only inspection reports validated/unavailable/not-implemented separately and never claims full-run readiness. Documented python -B invocation prevents interpreter bytecode writes. No GPU/CFD, numerical validation or long runs performed; no blocked foundation checks. No longer-run handoff applies; any future expensive run requires explicit approval.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented independent Python 3.11+ package, strict versioned TOML configuration, readable/JSON inspection, explicit validation-extension rules, examples and setup/CharLES-boundary documentation. Verified 37 CPU tests locally and 37 from a clean wheel install in a filesystem/network sandbox without reference projects or CharLES. Full commands, versions, paths and limitations: docs/verification.md. No solver/GPU changes or runs; scientific/runtime components remain explicitly unimplemented.
<!-- SECTION:FINAL_SUMMARY:END -->
