---
id: TASK-3
title: Define strict numerical configuration and fixed-unit metadata
status: Done
assignee:
  - '@1hcairney'
created_date: '2026-10-05 21:55'
updated_date: '2026-10-05 23:08'
labels:
  - decision-needed
milestone: m-0
dependencies:
  - TASK-2
references:
  - implementation_guide.md
modified_files:
  - CMakeLists.txt
  - DECISIONS.md
  - README.md
  - configs/phase0_software_example.json
  - docs/configuration-schema-v1.md
  - include/channel_rans/Config.h
  - src/Config.cpp
  - tools/run_solver.cpp
  - tests/cmake/run_solver_cli.cmake
  - tests/cpp/configuration_test.cpp
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Source: implementation_guide.md, Sections 2.1 and 5.1–5.2; decision register: DECISIONS.md, D1 and D19.

Every solver, reference, and later target importer needs consistent dimensional inputs, strict versioned settings, and explicit conventions.

Agreed TASK-3 decisions:
- Use the system-provided header-only `nlohmann_json` package through its CMake config target. Version 3.6.1 on the recorded RHEL 8.8 environment is the tested version, not yet a general minimum-version claim. Normal builds must not download dependencies or require vendored JSON sources.
- Define a strict minimal Phase-0 schema with every guide-required top-level numerical group. Include only fields that can be validated at this phase; represent the initial no-forcing mode explicitly and reject unsupported modes rather than inventing defaults owned by later tasks.
- Require dimensional `h`, `nu`, and positive fixed `G`; wall scales are derived metadata. A canonical example/test case may exercise the contract but is not a scientifically qualified D2 verification case, which remains owned by TASK-13, TASK-15, and TASK-16.
- Limit this task's command-line surface to `--config`, `--output-directory`, `--dry-run`, and `--help`. `--output-directory` is the only configuration-value override in this task.
- `--dry-run` prints the fully resolved configuration and versioned derived metadata as JSON to standard output, performs no advancement, and creates no output path or artifact. Actual `channel_metadata.json` and numerical artifact lifecycle remain owned by TASK-11.

Open implementation detail to resolve and record in this task: the exact schema-v1 field names, required/optional status, enums, defaults, range and cross-field rules, and representation of an optional independently supplied Reynolds consistency assertion. Future fields are not silently accepted.

Scope guard: preserve the guide contracts and this milestone gate. Do not implement geometry construction, closure behavior, advancement, output-file lifecycle, target import, Python experiment schemas, or physical-model behavior. Add focused software and dimensional-consistency tests; test success is not physical-model validation.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Versioned configuration round-trips physics, grid, closure, initial state, numerics, termination and output groups; unknown keys, invalid enums and nonfinite values fail.
- [x] #2 Derived u_tau, Re_tau and wall units agree with h, nu, G; inconsistent independent Reynolds specifications are rejected.
- [x] #3 Runner help and dry-run resolve overrides without advancing or creating output; metadata records schema and conventions.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 A documented schema v1 and typed C++ representation cover `schema_version`, `physics`, `grid`, `closure`, `initial_condition`, `forcing`, `numerics`, `termination`, and `output`; each field has explicit type, units/convention, required/default status, supported values, and validation rules, and unsupported future modes fail explicitly.
- [x] #2 Configuration parsing and serialization use the system `nlohmann_json::nlohmann_json` CMake target without network fetching or vendored sources. The tested package version and environment are recorded, while no unevidenced minimum-version or portability claim is made.
- [x] #3 A valid configuration survives parse–validate–serialize–parse without loss of supported values. Unknown keys at any depth, missing required values, wrong types, invalid enums, unsupported modes, malformed lengths/profiles, nonfinite numbers, invalid ranges, and inconsistent cross-field values produce path-specific errors and a nonzero runner result.
- [x] #4 Finite positive dimensional `h`, `nu`, and fixed `G` are the authoritative physical inputs. Derived `u_tau`, `Re_tau`, and wall-unit conversions match independent analytical fixtures, and any independently supplied Reynolds consistency assertion is rejected when inconsistent under a documented roundoff rule.
- [x] #5 Versioned metadata serialization contains the resolved configuration, derived scales, schema identifiers, units, positive-G convention, half-channel coordinate/boundary conventions, and cell-average versus face-field location conventions; TASK-3 does not create metadata or numerical output files.
- [x] #6 `run_solver --help` documents only the supported TASK-3 interface. `--dry-run` applies the `--output-directory` override, prints deterministic resolved configuration and metadata JSON, performs no advancement, creates no directory or artifact, and reports malformed CLI/configuration input with a nonzero exit status.
- [x] #7 Representative Phase-0 configuration fixtures and README instructions are present and clearly identified as schema/software examples rather than scientifically qualified D2 cases. DECISIONS.md D1/D19 record the adopted representation and tested JSON dependency while preserving downstream decision ownership.
- [x] #8 Focused configuration, dimensional-consistency, metadata, and command-level tests pass in fresh Debug and Release builds alongside the existing CTest suite; fast-math and standalone no-Python boundaries remain intact, repository checks pass, and no test result is described as physical-model validation.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Establish the baseline by running the existing standalone CTest suite, then sketch the public C++ configuration, derived-scale, metadata, and serialization interfaces before implementation.
2. Specify schema v1 in reviewable documentation: exact keys, types, units, required fields, explicit defaults, supported enums, range/cross-field constraints, and unsupported modes for `physics`, `grid`, `closure`, `initial_condition`, `forcing`, `numerics`, `termination`, and `output`. Define any optional Reynolds input as a consistency assertion, never as an alternative source of wall scales.
3. Add a failing focused test for loading and round-tripping one canonical valid configuration, then add the system `nlohmann_json` CMake dependency via `find_package(nlohmann_json CONFIG REQUIRED)` and implement only the typed configuration/serialization needed to pass. Keep configure/build network-free and record 3.6.1 as the tested version rather than an asserted minimum.
4. Add red-green slices for strict recursive validation: missing required keys, unknown keys at every object level, wrong JSON types, invalid enums, unsupported modes, malformed or inconsistent arrays/profiles, nonfinite floating-point values, invalid ranges, and cross-field inconsistencies. Ensure diagnostics identify the offending configuration path.
5. Add independent dimensional fixtures for `u_tau=sqrt(G*h)`, `Re_tau=u_tau*h/nu`, and wall-unit conversions; implement positive finite `h`, `nu`, and `G` validation and reject an inconsistent optional Reynolds assertion using a documented roundoff-based comparison.
6. Add a versioned metadata type and deterministic JSON serialization containing the resolved configuration, derived scales, units, sign/domain conventions, cell-average/face-location conventions, and schema identifiers. Do not write metadata or numerical artifact files in this task.
7. Add command-level tests for `run_solver --help`, valid and invalid `--config`, the sole `--output-directory` override, and `--dry-run`. Implement parsing so dry-run emits resolved JSON to stdout, returns appropriate status codes, does not call an advancement path, and does not create the configured or overridden output directory.
8. Add representative checked-in Phase-0 example configuration(s) and update README usage. Label canonical values as schema/software fixtures rather than qualified D2 numerical cases or physical validation.
9. Update DECISIONS.md D1 and D19 with the adopted unit/configuration representation, exact schema and tested JSON dependency evidence, while preserving downstream ownership of verification-case selection, Python packaging, and artifact production.
10. Run focused tests plus fresh Debug and Release builds/CTest, inspect dependency and fast-math boundaries, run `git diff --check`, and review every acceptance and Definition of Done item. Record software/contract evidence without claiming numerical verification or physical-model validation.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented strict schema-v1 typed C++ configuration, path-specific recursive validation, fixed-scale derivation/Re_tau consistency checks, deterministic metadata serialization, and the four-flag dry-run CLI. Added the system nlohmann_json CMake target, schema documentation, a clearly labeled Phase-0 fixture, decision/README updates, C++ contract tests, and command-level no-artifact tests.

Verification so far: test-first configure initially failed on missing Config.cpp as expected; focused Debug tests pass. Fresh Debug and Release builds via `./scripts/check_clean_builds.sh build/task-3-clean` each passed all 5 CTest tests, including inherited-fast-math rejection. The Python-enabled configure still fails at the TASK-4 boundary, and `git diff --check` passes.

Final verification: reran both fresh-build test trees after implementation review; Debug and Release each passed 5/5 CTest tests. `git diff --check` passed. Command checks confirmed the four-flag help surface, deterministic override-resolved dry-run output, no output path creation, nonzero malformed-input and non-dry-run behavior, and the preserved Python-off boundary.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @1hcairney
created: 2026-10-05 22:55
---
Planning update approved by the user: adopt the installed system nlohmann_json package (tested version 3.6.1), a strict minimal Phase-0 schema, one output-directory override, and stdout-only no-artifact dry-run metadata. No implementation or task status change was made.
---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented the strict minimal Phase-0 schema and typed C++ configuration/metadata layer using the system nlohmann_json target. Added recursive path-specific validation, fixed dimensional scale derivation and Reynolds consistency assertions, deterministic stdout-only dry-run CLI behavior, schema/example documentation, and D1/D19 decision updates. Verified through focused configuration/dimensional/metadata/CLI tests and fresh no-Python Debug and Release builds (5/5 CTest in each), inherited-fast-math rejection, the Python boundary check, and `git diff --check`; these are software and dimensional-contract checks, not numerical verification or physical-model validation.
<!-- SECTION:FINAL_SUMMARY:END -->
