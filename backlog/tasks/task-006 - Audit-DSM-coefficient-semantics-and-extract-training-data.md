---
id: TASK-006
title: Audit DSM coefficient semantics and extract training data
status: In Progress
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-25 19:45'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-002
references:
  - implementation_plan.md
  - docs/dsm-field-output.md
  - docs/dsm-field-output-validation.md
  - src/channel_sgs/field_dump.py
type: task
ordinal: 6000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.1. Source: implementation_plan.md §§4, 7, 9, and §8 Stage 2.

DSM evaluated outputs may differ from executed SGS coefficients. Inspect actual DSM outputs/kernels before settling label meaning. Own raw/effective label decision, C_S² conversion, bounds handling, sampling and train/validation separation. Exclude actor fitting. Inspect solver anchors listed in §7; do not import reference implementations.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Documented source-to-label audit distinguishes raw coefficient, mapped action and capped effective viscosity; chosen label conversion is explicit and justified.
- [ ] #2 Local extractor produces a small traceable fixture with mesh/case, features, kernel conventions, label definition, bounds and provenance.
- [ ] #3 Out-of-bounds treatment and sampling/split policy are explicit; train/validation separation is checked and incompatible/nonfinite data rejected.
- [ ] #4 Bounded extraction tests validate conversions and metadata; large DSM acquisition/extraction is handed off with commands and required inputs.
- [ ] #5 Source audit establishes whether WRITE_SNAPSHOT .sles can provide synchronized DSM labels and compatible features; document exact required selectable fields, mesh/cell mapping, output timing/freshness and any missing instrumentation before user acquisition.
- [ ] #6 If the audit identifies missing snapshot support, required solver instrumentation or conflicting source/contract semantics, obtain user review before scope expansion or external solver changes; record the finding and agreed next step.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [ ] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [ ] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Review completed TASK-006.01 and its current output contract, reader and bounded real-output validation report, then reconcile the DSM source-to-label audit with the established default pi5/action contracts. Use the independent CSFD field dumps and existing local reader; the earlier gradient-export approval gate and proposed SLES-reader work are superseded.
2. Implement the local training-data extractor: preserve source quantities/provenance, compute default pi5 features and explicitly named direct raw C_S² labels, enforce mesh/cell/precision compatibility, and serialize all run-affecting settings. Finalize and test cap/near-cap, degenerate-input and action-bound exclusion rules with explicit exclusion counts; do not silently clip targets.
3. Implement uniform sampling over eligible owned cells and explicit whole-snapshot train/validation membership, with deterministic settings and separation checks. Snapshot times/membership remain user-supplied inputs; expected acquisition is four training snapshots and one validation snapshot. Record temporal-correlation and independent-case limitations.
4. Produce a small traceable fixture and deterministic tests for conversions, exclusions, metadata, incompatible/nonfinite inputs, sampling and split separation. Perform a bounded extractor check against the existing real field dumps, separately reporting fixture correctness and real-output compatibility. CPU budget: <=5 minutes per command, small fixtures; document memory/storage limits before execution. No solver build, GPU/CFD run or new acquisition is authorized.
5. Provide a reproducible user handoff: exact required fields/solver settings, extraction configuration and commands, acquisition/launch/resume/checking instructions as applicable, required identities/inputs, resources/budget, expected artifacts and success/failure checks. Full production acquisition, generation of the full pretraining dataset and actor fitting are not prerequisites for closing TASK-006.
Current boundary: clarification only. Do not begin implementation in this conversation. Seek user review if new solver changes, conflicting source/contracts or broader scope are required.

User-approved relocation preparation only: recreate the copied local virtual environment and install this checkout; remove implicit sibling solver lookup from optional writer tests; update current documentation and reference locations while preserving historical evidence and old run configurations. Leave evidence/ unchanged and document its archived script limitation. Verify local imports and bounded CPU tests (<=300 seconds per command, <=1 GiB test memory, no solver/GPU/CFD). Extractor implementation remains deferred.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User clarification (scope/decisions; implementation not started):
- Audit must confirm whether CharLES WRITE_SNAPSHOT .sles output can supply sufficient synchronized DSM training data, including exact selectable field names, host/device freshness, output timing, mesh/owned-cell identity and local read support. Provide a verified field list/input example before user launches acquisition; do not assume restart/output availability implies suitable labels.
- User will run a new Re550 DSM simulation on the same mesh as previous tasks and owns CFD acquisition; no solver run is authorized here.
- Preserve source quantities/provenance and derive explicitly named direct C_S^2 targets. Exclude cells affected or potentially affected by viscosity caps rather than learning capped targets; audit must define reliable detection and handling of ambiguous/degenerate inversion.
- Prefer excluding action-out-of-bounds rows rather than clipping them; exact policy/tolerances to be confirmed after data inspection. Keep raw data and report exclusion counts.
- All owned cells eligible; uniform cell sampling. User expects approximately five snapshots: four training, one validation, separated by whole snapshot with explicit membership. Snapshot spacing/correlation remains a documented limitation, not independent-case validation.
- Extraction format/interface, metadata and bounded CPU test/fixture budget remain local task responsibilities; CFD collection budget/launch is user-owned. No acceptance criteria verified by this clarification.

Fresh-context handoff and review boundaries (user approved):
- No further user decisions are required to begin the source audit and bounded local implementation. Leave task To Do for the next implementation session; this session only clarifies the task.
- Start with the DSM source-to-label and WRITE_SNAPSHOT audit; produce exact supported field names/input example and a collection checklist before the user launches acquisition. Then implement the local extractor with deterministic fixtures/tests. Validate against user-provided snapshots when available; distinguish synthetic-fixture verification from real .sles/solver verification.
- REVIEW POINT: if required data cannot be exposed through existing WRITE_SNAPSHOT support, or reliable conversion/cap exclusion requires new solver instrumentation, stop and present findings, missing fields, alternatives and proposed scope changes for explicit user approval. Do not modify the external solver or legacy smarties, silently substitute a different label, or broaden implementation scope. Likewise, seek clarification if source conventions conflict with the established action/feature contract.
- Use the existing default pi5 actor contract unless explicitly changed; no actor fitting (TASK-007), GPU feature deployment (TASK-009) or CFD execution is included. Source/mesh identity must be confirmed from current prerequisite artifacts rather than inferred from case names.
- Exact coefficient conversion, cap/degenerate-cell detection and exclusion tolerances must follow inspected source, not assumptions. Proposed action-bound exclusion details can be finalized after data inspection with the user. Preserve original source values and serialize/report exclusion rules and counts.
- User will choose snapshot times and provide explicit whole-snapshot train/validation membership (expected 4/1 split); these are not blockers to starting implementation. Record spacing/correlation limitations and avoid claiming independent-case generalization.
- Extractor interface/output format and a straightforward local implementation are engineering choices within task scope; serialize run-affecting settings and document bounded CPU resource limits before tests. User owns CFD collection resources and launch.
- Preliminary inspection only: WRITE_SNAPSHOT dispatches to processWriteSnapshot; dudx, mu_sgs, lijmij and mijmij are registered in selected BFM_RL_HC_TEST sources. This does NOT verify snapshot selectability, GPU-to-host freshness, stage alignment, label recoverability or local .sles reading. No verified collection recipe exists yet; do not treat the provisional field list from discussion as launch-ready.
- If real snapshots or required solver checks are unavailable, explicitly report the blocked validation and handoff prerequisites; do not claim task acceptance or scientific/solver validity from mocks alone.

Implementation session paused at mandatory user review gate. Audit recorded in docs/dsm-source-audit.md. Confirmed blocker: registered dudx is DN33_DATA, but common/cti_solver_sles.cpp writeSlesRecord supports only scalar/vector cell arrays and skips tensors; common/core/cti_register_core.cpp compFunc also rejects tensor component selection, so dudx[0][0] is not a repair. No verified collection recipe exists. Proposed review option: minimally expose three rows of synchronized dudx as snapshot-compatible owned-cell vectors in selected solver; alternative shared tensor writer extension has wider scope. Neither approved nor implemented.
DSM audit: cdel2=-0.5*lijmij/(mijmij+1e-12); raw direct cs2=cdel2/Delta²; executed DSM viscosity uses min(cdel2*rho*|S|,0.25*powf(vol,2/3)*rho*|S|), not configurable absolute MU_SGS_CAP. Host c_smag is uncapped. Normal end-step path prepares consistent DSM RHS and syncToHost copies gradient/states before interval snapshots, but actual solver copy/precision/output remains unverified. Existing local reader is MLES-only; SLES reader/extractor/tests pending. Prerequisite artifact declares 133120 cells and mesh sha256:31da0b67a6cb23e687a739619326be109ccf91f8b231cdff5ff2d0d368fd7e34.
Changed local documentation only, plus task metadata via CLI. Read-only source inspection and small metadata/hash commands only; no tests, solver modifications, GPU/CFD, acceptance checks or scientific validation. CPU fixture budget recorded as <=5 minutes per command for subsequent approved work. Await explicit user decision before proceeding.

User declined proposed solver gradient-export change; no external change approved. Read-only alternatives audit added to docs/dsm-source-audit.md: WRITE_DATA diagnostic also rejects DN33 tensors (cti_solver_writeData.hpp addVarToVarVec); teacher_samples saves features plus legacy alpha, not DSM label/states, and helper arithmetic differs; legacy DUMP_FULL_FIELDS can save nine gradient components but lacks mu_lam/relaxation states/global IDs and is inside non-standalone RL communication gate; smarties full_field_dumps explicitly rejects DSM baseline in rollout_cuda.cu constructor. No existing route yet qualified as complete no-change acquisition. Possible further investigation: expression-based scalar/invariant exports, not ruled out by direct tensor rejection. No code changes, tests or solver runs.

Read-only expression audit (user explicitly requested no source edits): found source-supported route to export all nine existing dudx components without tensor-writer changes. Expressions dp(x_cv*0+d3(1,0,0),dudx), dp(x_cv*0+d3(0,1,0),dudx), dp(x_cv*0+d3(0,0,1),dudx) return the three gradient ROWS as DN3_DATA. Source chain: common/core/cti_register_core.cpp simpleBinaryIntFloatDoubleFunc DN3*I and DN3+D3 cases, d3Func at 1637, dpFunc DN3/DN33 branch at 1758; registered x_cv and dudx share &ncv; CtiData constructors preserve size_ptr. Multiplication/addition are componentwise; dp computes sum_k basis[k]*G[k][j]. No host gradient recomputation. Snapshot expressions are whitespace-delimited (commas inside functions retained), results accepted by writeSlesRecord DN3 branch and serialized as doubles in global cell order via existing IoHelper. Fields x_cv vol_cv rho mu_lam mu_sgs lijmij mijmij plus these three vectors provide source-supported default-pi5 acquisition candidate; c_smag optional diagnostic, STEP/TIME automatically added by parseWriteSnapshot.
Freshness source checks: current cti_ffp is float; common/cti_utils_gpu.cu tensor copyToHost overload explicitly copies 9*ncv floats and widens to double row-major. syncToHost copies gradient, laminar/effective viscosity and DSM relaxation states; normal end-step path prepares consistent DSM RHS before sync/output. Derived expression caches clear each RK stage and initialization. Align snapshot interval with SYNC_INTERVAL; require finite coordinates and fields. Pure DSM/no legacy correction required. Thus direct tensor rejection does NOT require new solver instrumentation; withdraw earlier instrumentation recommendation as premature.
Evidence level remains source audit only: no compiled expression-parser test, actual .sles, build verification or CFD/GPU run. No source/document files edited in this audit turn. Need bounded real-output preflight and local reader/extractor before a launch-ready recipe; source float arithmetic, near-cap exclusion tolerances, mesh/global mapping and metadata still require verification. Existing WRITE_DATA type checker also accepts resulting vectors, but full WRITE_DATA format/mapping path is not qualified here.

Created child TASK-006.01 (To Do, unassigned), Implement independent CharLES full-field dump output, at user request. It owns general-purpose solver dumping, including filtered-gradient exposure, independent versioned field files/metadata and local format validation. Parent retains DSM label/feature extraction and dataset policies. No further user decisions needed to create it; exact syntax/header details are implementation-time engineering choices. Scope is initially single-rank/static mesh, no byte compatibility required, no legacy RL dependency or copied reference implementation. Creation does not start implementation or authorize CFD/GPU runs. Prefer this child as the intended acquisition route; earlier snapshot-expression audit remains an alternative, not a collection recipe.

User-approved readiness and completion clarification (supersedes older review gates):
- TASK-006.01 is Done and supplies the implemented independent CSFD output facility, local reader/validators and bounded real CUDA DSM/single-rank/static-mesh verification. References: docs/dsm-field-output.md, docs/dsm-field-output-validation.md and src/channel_sgs/field_dump.py. The old gradient-export approval blocker is resolved; a new SLES reader is not part of the chosen extraction route. Earlier notes about those blockers remain historical only.
- TASK-006 is ready for a future implementation session. Its finish line is a fixture-tested extractor, a small traceable dataset fixture, a bounded compatibility check against already available real field dumps, explicit label/exclusion/sampling/split policies, and a documented reproducible way for the user to create the pretraining dataset. Full five-snapshot CFD acquisition or production dataset generation is not required for task closure; actor fitting belongs to TASK-007.
- Remaining implementation decisions include near-cap/degenerate/action-bound tolerances, dataset/interface format, deterministic sampling settings and explicit snapshot split configuration. Preserve source precision distinctions and raw values, serialize settings and report exclusions. The existing four consecutive-step verification exports are compatibility inputs, not automatically the intended training/validation collection. User-selected snapshot times and expected four/one membership may remain required inputs to the later production workflow.
- No acceptance criteria or Definition of Done items are checked by this clarification. Existing criteria remain in force; completed child evidence must be reviewed rather than assumed to complete parent extraction requirements. No implementation, tests, solver modifications, build, GPU execution or acquisition performed or authorized by this update.

Completed user-approved relocation preparation only. Recreated .venv with python3 -m venv .venv and .venv/bin/python -m pip install -e '.[test]' 'build>=1,<2'; old copied environment retained at /tmp/channel-sgs-old-venv.7bD9fW/venv. Confirmed imports resolve to /home/hcairney/channel_sgs/src/channel_sgs/__init__.py without PYTHONPATH; pip check passes. tests/test_field_dump_writer.py now requires explicit CHANNEL_SGS_CHARLES_SOURCE instead of inferred sibling sources (unset skips, empty/invalid fails). Updated README.md, implementation_plan.md, docs/{charles-boundary,configuration,dsm-field-output,dsm-field-output-validation,dsm-source-audit,mesh-bins,observations-actions}.md with current locations, environment recreation instructions, explicit source selection and historical-path clarification. evidence/ unchanged: archived review_checks.py retains its old sibling assumption; its invocation is labeled historical and commented out in current reproduction docs. No replacement review script added. Old run configurations, solver files and user .bashrc untouched. Verification: timeout 300s bash -c 'ulimit -v 1048576; export CHANNEL_SGS_CHARLES_SOURCE=/mnt/cissnei_data1/hcairney/PyCharLES_SGS_HC_MOD/charles_sources/CharLES_Save_newNudging_BL_TensorSGS/src/BFM_RL_HC_TEST; .venv/bin/python -B -m pytest -q -p no:cacheprovider' => 394 passed in 4.02s. Same bounded writer-only command with variable unset => 5 skipped; empty and nonexistent values each exit 1 as intended (logs /tmp/channel-sgs-{empty,invalid}-source-check.log). .venv/bin/python -B -m channel_sgs inspect examples/minimal.toml --json succeeds and reports local revision available/full_run_ready false; git diff --check passes. No solver build, GPU/CFD, new acquisition, extractor implementation or parent acceptance/DoD checks performed; TASK-006 remains In Progress.

Current implementation request: reviewed TASK-002, completed TASK-006.01, contracts.py, field_dump.py, source audit, output handoff/real-output validation and selected DSM/computePiFeatures source. Clarification needed before implementation: the feature contract requires preserving solver-declared source precision and not silently pre-rounding fields, but computePiFeatures uses one template type T for gradients, volume, viscosity, density and invariant arithmetic. Current CSFD inputs mix float32 gradients/viscosity with float64 host volumes/primary density, and exported primary density is not the reduced DSM rho_f_d. The contract does not explicitly select the common CPU feature arithmetic type/conversion for this mixed-precision acquisition. Ask user to choose documented float32 feature arithmetic (explicitly rounded local copies; originals retained) versus source-preserving float64 component arithmetic with existing powf/logf semantics; neither can be claimed GPU-parity verified here. No implementation, tests, solver changes/builds or GPU/CFD execution performed; task remains In Progress. Existing approval of extraction scope and independent CSFD route remains valid.
<!-- SECTION:NOTES:END -->
