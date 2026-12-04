---
id: TASK-043
title: Add opt-in nonempty count rule for power-law mesh bins
status: Done
assignee:
  - '@pi'
created_date: '2026-11-02 19:38'
updated_date: '2026-11-02 19:47'
labels: []
dependencies:
  - TASK-031
references:
  - src/channel_sgs/mesh_bins.py
  - src/channel_sgs/mesh_workflow.py
  - src/channel_sgs/config.py
  - tests/test_power_bins.py
  - docs/mesh-bins.md
type: feature
ordinal: 46000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The user wants to support coarser power-law mappings on the unchanged level1 mesh without requiring cell counts to decrease toward the centre. With five bins per side, one shared central bin and exponent 1.25, the geometric layout is valid but the existing count-order check rejects it. The observed signed-y counts are [20480, 22528, 10240, 6144, 4096, 6144, 4096, 6144, 10240, 22528, 20480], covering 133120 cells. Relaxing only count ordering enables this layout while preserving the current formula and other safety checks.

Scope is implementation, automated CPU testing and accompanying functionality documentation only. Existing strict mappings must retain their meaning and identities. Do not create a new precursor run configuration, prepare a persistent run, generate production mapping artifacts, modify existing user artifacts, or launch solver/GPU/CFD runs. Supplied-mesh checks must use temporary outputs. The central bin remains a geometric interval and need not contain only the centreline layer. Changes to bin weighting, actor execution, the solver, or physical-model validation are outside scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Power-law construction accepts an explicit mesh_bins.count_rule = "nonempty" option; omitting the setting retains the existing non-increasing-from-each-wall-through-shared-central-bin rule. Only the existing strict rule and nonempty are accepted; invalid types/values and nondefault use with layer construction are rejected.
- [x] #2 Under nonempty, increases in cell counts are allowed, but every bin must remain populated. Both rules retain the existing power-law formula, symmetric explicit walls, strictly increasing inward widths including the full central bin, endpoint assignment, complete unique cell coverage, valid coordinates/volumes, and identity/statistics checks.
- [x] #3 The saved mapping records the selected rule in its hashed boundary definition. Relaxed definitions use a new boundary version rather than reinterpreting version 2. Existing layer version 1 and strict power-law version 2 mappings remain readable with unchanged definitions, boundary identities, mapping identities and strict behaviour; default strict construction remains compatible.
- [x] #4 Construct, read, validate and reuse consistently enforce the saved rule. Reuse preserves saved edges, rule and boundary identity and rejects empty target bins under either rule. Configuration cannot override a saved rule during reuse/validation; nondefault construction-only rule settings are rejected there.
- [x] #5 CLI reports identify the effective saved count rule and continue computing actual counts_nonincreasing_toward_centre. A relaxed mapping with increasing counts succeeds while reporting false; diagnostics never pretend that ordering passed.
- [x] #6 Small automated CPU fixtures cover default strict rejection versus relaxed acceptance for the same population, count increases on either side and into the shared central bin, empty-bin rejection, retained geometry/coverage checks, invalid configuration, malformed/version-inconsistent artifacts, read/write validation, and reuse under both rules. Existing compatibility and CLI tests continue to pass.
- [x] #7 A bounded supplied-mesh CPU check using temporary outputs verifies N=5, p=1.25 and nonempty construct/validate/reuse behaviour: 133120 cells, 11 bins with 5/1/5 labels, expected signed-y counts, increasing inward widths and false count-order diagnostic. Existing 29-bin strict and 47-bin legacy identity regressions remain covered without modifying retained artifacts.
- [x] #8 CPU-only integration coverage demonstrates that an accepted relaxed mapping passes downstream scoring/collection preparation and precursor preparation with compatible mesh/reference/actor fixture inputs. The chosen rule survives saved-artifact validation; no scorer, actor or solver behaviour change is required.
- [x] #9 Document the setting, unchanged strict default, saved-rule/version compatibility, diagnostic meaning and temporary test commands. State that relaxed count ordering changes neither weighting formulas nor physical-validity claims, and keep production precursor configuration/artifact creation out of this task.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add focused failing CPU tests for opt-in nonempty construction and saved-rule enforcement.
2. Extend configuration and boundary versioning (v3 only for nonempty), preserving strict v2 and layer v1 definitions and identities; report the saved rule.
3. Cover malformed artifacts, reuse, retained safety checks, CLI workflows and downstream collection/precursor preparation with temporary fixtures.
4. Extend the bounded supplied-mesh smoke check for N=5, p=1.25 and strict/legacy identity regressions, using temporary outputs only.
5. Document compatibility, diagnostics, weighting limits and test commands; run CPU regressions and record evidence.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented nonempty boundary v3 with unchanged strict v2 and layer v1 definitions. Initial focused baseline: 151 passed; new acceptance tests first failed on missing count_rule argument, then passed after implementation. Supplied-mesh temporary smoke passed: 133120 cells, 11 bins, expected counts, increasing widths and false ordering diagnostic; pinned 29-bin strict and 47-bin legacy identities unchanged. Broader CPU run: 513 passed, 14 existing live-run tests blocked by host sqlite/libstdc++ CXXABI_1.3.15 loading mismatch; investigating test-environment-only invocation, not changing unrelated code.

Final verification: 534 CPU tests passed in 15.22s across power/layer mappings, CLI/config, scoring/collection, precursor/live preparation, references and tracking. Exact invocation and evidence recorded in docs/verification.md. Existing host SQLite import issue resolved for the test process only by LD_LIBRARY_PATH=/home/hcairney/miniforge3/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}; standalone SQLite import and all 30 live-run tests also passed with that invocation. No environment files or unrelated code changed.
Acceptance evidence: #1/#2/#4/#5/#6 automated library and CLI cases cover strict rejection vs relaxed acceptance, both-side/central increases, empty targets, geometry/endpoints/coverage/coordinates/volumes/statistics, invalid config, rehashed malformed artifacts and saved-rule reuse. #3/#7 temporary supplied-mesh script passed all six commands and pinned unchanged strict 29-bin/v2 and legacy 47-bin/v1 identities. Relaxed counts exactly match the task, boundary v3 identity sha256:9740234e8b83721411fefc38f2ac012aff16e4abdb2ea19a64ca8dd4b5e9fade; ordering diagnostic false, inward widths increasing. #8 test_relaxed_mapping_scoring_collection_and_precursor_preparation passed using only temporary compatible CPU fixture inputs, confirming copied saved rule and boundary identity. #9 docs/mesh-bins.md and docs/configuration.md cover defaults, v1/v2/v3 compatibility, saved-rule diagnostics, temporary test commands and weighting/physical-validity limits. git diff --check passed. No production configs/artifacts, persistent runs, retained artifact modifications or solver/GPU/CFD runs; full project suite not run.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented opt-in nonempty power-law count rule with hashed boundary v3; strict v2 and layer v1 definitions and identities remain unchanged. Construct/read/validate/reuse enforce the saved rule; reports retain truthful count-order diagnostics. Verified by 534 CPU tests and a six-read temporary supplied-mesh check (133120 cells, 11 bins, expected counts), including strict/legacy identity regressions and temporary downstream scoring/collection/precursor preparation. Documented compatibility and limits. No retained artifacts or production runs created or changed.
<!-- SECTION:FINAL_SUMMARY:END -->
