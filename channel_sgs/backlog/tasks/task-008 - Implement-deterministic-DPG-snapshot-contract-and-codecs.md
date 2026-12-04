---
id: TASK-008
title: Implement deterministic DPG snapshot contract and codecs
status: Done
assignee:
  - '@pi'
created_date: '2026-10-24 22:15'
updated_date: '2026-10-26 01:19'
labels:
  - stage-2
milestone: m-1
dependencies:
  - TASK-002
  - TASK-007
references:
  - implementation_plan.md
  - docs/actor-pretraining.md
  - docs/actor-pretraining-validation.md
  - docs/observations-actions.md
  - src/channel_sgs/actor_pretraining.py
  - src/channel_sgs/pretraining.py
  - docs/dpg-snapshots.md
  - docs/dpg-snapshots-validation.md
type: task
ordinal: 8000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M2.3. Source: implementation_plan.md §§3, 6–7, 9, and §8 Stage 2.

Turn a TASK-007 float64 behavior actor into a minimal, immutable, independently identifiable DPG deployment snapshot. Own the deployment format, actor-only compatibility contract, float32 conversion, local writer/reader/validator, safe publication, Python reference evaluation and actual TASK-007 integration checks. This is a policy package, not a CFD field dump, training artifact or restart checkpoint.

User agreed to wait for TASK-007 and include its completed implementation in TASK-008 verification. Reuse its artifact loader and behavior_copy function; do not expand TASK-007 or create an intermediate actor format. Training artifacts retain detailed history; deployment snapshots contain only policy execution/validation information and compact identity/provenance references.

Exclude actor fitting, implementing parameter noise, production training or noise-scale selection, critic implementation, CFD feature extraction, GPU inference/parity, solver activation, live delivery/session management, episode orchestration and restart checkpoints. Reference actor_device/protocol anchors in §7 are inspection-only; keep legacy smarties formats/behavior unchanged.

Session boundary: future implementation plus small deterministic CPU tests and bounded smoke checks. Announce/document resource limits before execution. No production fit, solver build, GPU/CFD run or expensive validation is authorized. Review prerequisite handoffs and current code before planning. Keep implementation local under channel_sgs and reference projects inspection-only. This update records agreed scope/settings only; leave To Do until implementation is requested.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 A single self-contained DPG snapshot uses a fixed header with magic identifier, format version and section lengths, JSON metadata, an explicitly byte-ordered float32 weight/bias block, and a trailing SHA-256 checksum covering all preceding bytes. It records supported MLP layout/activations, ordered feature schema/numerical definitions, action mapping/bounds and precision. No compression, alternative encodings or legacy-format emulation is introduced.
- [x] #2 Snapshots remain minimal: retain explicit base actor version, behavior identity, source actor artifact hash, noise rule/seed/scale and compact contract identities, but exclude pretraining history/metrics, dataset paths, initialization/optimizer settings or state, critic configuration and machine-specific/timestamp metadata. Meaningless action likelihood or learned action-sigma fields are absent; parameter-noise scale remains valid provenance.
- [x] #3 Identity rules are explicit and tested: base actor version is a caller-supplied nonnegative integer distinct from selected pretraining update; behavior identity hashes actual float64 behavior weights plus the actor-deployment contract before conversion; deployment hash hashes the complete snapshot file including its checksum. Source artifact hash references retained training origin, not current base weights after learner updates. Identical behavior contents share an identity irrespective of seed; zero-noise and repeat-export cases have documented behavior.
- [x] #4 A thin TASK-007 adapter loads pretrained artifacts with the existing full expected-contract checks and calls the existing behavior_copy function with explicit seed/scale. It supplies ordered weights/biases and provenance to the exporter without changing TASK-007 scope or introducing a second training artifact. Base version and noise metadata are supplied explicitly rather than inferred from selected_update or assumed attached to the behavior actor.
- [x] #5 Export makes a separate float32 copy using the settled round-to-nearest ties-to-even conversion, preserves the float64 base and behavior actors, rejects nonfinite/overflowing conversion and invalid deployment bounds, and saves/loads exported weights exactly. A separate actor-deployment compatibility contract includes execution-relevant actor/features/action/precision semantics and source-field precision declarations, excludes unrelated critic settings, and preserves the existing full training-contract identity/checks as provenance.
- [x] #6 A PyTorch-free Python reference evaluator accepts already prepared pi5/pi10 float32 features and returns raw network output plus directly clipped C_S² actions using explicit float32 arithmetic and serialized deployment bounds. Tests cover relu/tanh, default/non-default widths/depth, both feature dimensions and clipping cases. Document float64-to-float32 prediction differences and fixture-specific acceptance limits; do not claim bitwise GPU equivalence or impose one universal conversion-output tolerance.
- [x] #7 Malformed, truncated, trailing-byte, nonfinite, unsupported, incompatible or checksum/hash-inconsistent snapshots fail validation before eligibility for activation. Check section sizes, shapes, parameter counts and explicit metadata/file/layer/parameter ceilings before allocations based on untrusted lengths. Publication writes and validates a temporary file beside the destination, exposes only a complete artifact using an exclusive publication operation, and rejects existing destinations without overwriting; interruption/conflict cases are tested.
- [x] #8 Automated integration creates a small TASK-007 training artifact in a temporary directory, reloads it, creates zero/nonzero-noise behavior copies, exports/reloads/evaluates snapshots and checks reproducibility, unchanged source actors, exact exported weights and documented raw/clipped prediction differences. Include both activations and non-default architectures. Also perform a bounded smoke export/evaluation using an available retained TASK-007 actor, without production fitting; the normal test suite must not depend on an untracked artifact. Pi10 uses constructed fixtures, not an expanded training-data pipeline. Core codec/evaluator tests run without PyTorch; integration tests use the optional training dependency.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
- [x] #4 Document the exact minimal file schema/byte order, identity/checksum coverage and canonicalization, actor-only compatibility projection, source-field precision representation, resource ceilings, float32 evaluation arithmetic and numerical acceptance limits so TASK-009 can implement an independent reader/inference path. Clearly distinguish file format version, learner base version, selected pretraining update, training origin hash, behavior identity and deployment hash.
- [x] #5 Record portable TASK-007 integration commands/results and the bounded retained-actor smoke input/hash, noise fixture settings, exported snapshot identities and raw/clipped conversion errors. Verify core reader/evaluator availability without PyTorch and keep optional training tests explicit. Retain training history only in the source artifact; do not claim production quality, GPU parity, solver activation or physical validity. No long-run handoff is required if none is applicable; state that explicitly rather than fabricating runnable CFD/checkpoint commands.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Add dependency-free actor-only contract projection, canonical identities and a single bounded little-endian v1 snapshot codec, with test-first analytical fixtures.
2. Add immutable loading, explicit float32 reference arithmetic and validated exclusive temporary-file publication; exercise malformed and interrupted/conflicting inputs.
3. Add a thin optional TASK-007 load/behavior_copy/export adapter and small actual training-artifact integrations for both activations; constructed pi10 fixtures only.
4. Run portable tests, clean no-PyTorch isolation and retained qualified-smoke actor export/evaluation; record exact schema, ceilings, identities, fixture error limits and successor handoff. Limits: one CPU thread, <=2 GiB address space, <=300 seconds per command, <100 MiB generated output. No production fit, GPU, solver build or CFD.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved clarification (requirements only; no implementation started):
- Agreed minimal on-disk structure: fixed header + JSON metadata + float32 binary weights/biases + SHA-256 trailer. Format version describes file-reading rules, not learner revision. Section lengths locate/bound parts of the file. Embedded checksum detects accidental corruption; deployment hash identifies the complete file externally. Neither establishes authenticity.
- Parameter layout remains forward layer order with separate row-major W[out,in] and b[out]. Both relu and tanh and configurable hidden widths/depth remain supported. Linear output is clipped directly to C_S², never squared again. Learner bounds and explicitly rounded deployment bounds remain distinct.
- Derive actor-only deployment compatibility from the validated full resolved contract; do not weaken pretraining.load_artifact checks. Preserve the full training-contract identity as a compact provenance reference, not the entire critic/training document in the snapshot. Decide/document exact minimal feature metadata and source-field precision representation during implementation.
- Hash the source artifact file with an explicitly documented byte-level rule. Define unambiguous canonical bytes/order for the float64 behavior identity; the source artifact hash and selected pretraining update are not substitutes for behavior identity or learner base version. Avoid dependence on training artifact paths or timestamps.
- actor_pretraining.behavior_copy(base, scale=..., seed=...) already produces frozen independent float64 parameters but does not attach seed/scale metadata. TASK-008 should pass these settings explicitly, preferably through one small load/copy/export wrapper, and compute identity from actual weights. No TASK-007 changes are currently needed.
- Actor.forward produces raw float64 outputs. TASK-008 must evaluate raw float32 outputs AND separately clipped actions; clipped-only comparisons can hide conversion differences. No CFD feature computation belongs in the evaluator. Actual CPU/GPU tolerances remain TASK-009 work.
- Keep PyTorch confined to the optional training integration/adapter. Snapshot reading, validation and reference evaluation should not require PyTorch or reference projects. Do not introduce handwritten JSON/cryptographic implementations for the later C++ consumer; choose available explicitly declared standard third-party support when needed. TASK-009 owns GPU implementation.
- Current integration anchors: src/channel_sgs/actor_pretraining.py (Actor.layers, Actor.contract, behavior_copy), src/channel_sgs/pretraining.py (load_artifact and exclusive-publication pattern), tests/test_actor_{pretraining,workflow}.py, docs/actor-pretraining{,-validation}.md. Reinspect actual code at pickup.
- Retained bounded smoke candidate currently exists at artifacts/task007-qualified-smoke-actor.json; user also referenced artifacts/production-actor.json while clarifying that full training history must NOT be embedded. Inspect availability/provenance and choose a retained actor at execution time; do not require either path in portable tests or assume a production-quality qualification.
- Production CFD exploration scale and production fit quality remain deferred user decisions, not blockers to deterministic fixture/integration checks. Test scales are fixture settings, not recommendations for CFD.
- Still to resolve and serialize during implementation: exact field names/magic/version numbers, explicit byte order, canonical identity encoding, conservative allocation ceilings, reference arithmetic order and measured fixture tolerances, publication durability/failure cleanup details. Keep one simple format/path rather than adding variants or a mutable latest-policy mechanism.
Authorization: Backlog TASK-008 text/criteria/dependency update only. No source, environment or dependency-package edits, tests/fits, solver builds, GPU/CFD or task completion/status changes authorized.

Implemented dependency-free snapshots.py (bounded little-endian v1 codec, actor-only projection, float64-content behavior identity, immutable loading, float32 reference evaluation and exclusive/fsynced sibling publication), optional snapshot_export.py adapter, 67 core tests and 6 TASK-007 integrations, plus scripts/check_snapshot_export.py. Baseline 111 related tests passed. Test-first missing-module failure recorded; analytical first slice then 53 and finally 73 focused cases passed. Full bounded regression: 581 passed/5 optional external writer skips in 7.86s. Clean no-PyTorch isolated wheel: 530 passed/8 skips (3 torch modules +5 external writer cases) in 4.18s. pip check passed. No dependency installation or GPU/solver work. Documentation/final review in progress.
Bounded retained smoke succeeded: artifacts/task007-qualified-smoke-actor.json literal SHA256 f25d242d5786b4b951e28cc1ffb872fded00d3b83628bd935481b4f0aa9e4527; 256 retained validation rows; base_version=0 (selected_update=200), noise seed23/scales0 and0.01. Output artifacts/task008-smoke/report.json records snapshot/behavior/contract hashes and raw/clipped errors. This is conversion/integrity evidence, not production quality or CFD sigma selection.

Completion evidence and resolved specification: docs/dpg-snapshots.md and docs/dpg-snapshots-validation.md. This conversation explicitly authorized implementation/completion, superseding the historical task-text-only authorization above. Changed paths: src/channel_sgs/{snapshots,snapshot_export}.py; tests/test_snapshots.py; tests/test_snapshot_integration.py; scripts/check_snapshot_export.py; docs/dpg-snapshots{,-validation}.md; docs/observations-actions.md; docs/actor-pretraining.md; README.md; implementation_plan.md; CLI-managed task record. No TASK-007 source/format or reference/solver files changed.
Final contracts: magic CSGSDPG plus NUL, format1, <8sIQQ header (28bytes); canonical sorted compact ASCII Python-standard JSON; little-endian binary32 forward W[out,in] row-major then b[out]; SHA256 trailer over preceding bytes; deployment hash over entire file. Behavior SHA256 covers domain separator + uint64 canonical actor-contract length + contract bytes + actual little-endian binary64 behavior parameters. Full training identity retains existing sha256: prefix. Explicit caller base_version uint64 is not selected_update. Actor-only projection omits critic/coordinate/learner-only settings; full training loader checks stay unchanged. Closed source-field precision map declares gradient/cell_volume/rho/mu_lam and filtered_gradient only for pi10, each float32/float64. Max metadata65536bytes, dense layers16/width1024, parameters1000000, file4065596bytes. Standard host nearest-even environment; separate rounded multiply/add, bias-first ascending columns, host tanh rounded to32, direct clipping to serialized32 bounds. Actual float64 identity/origin cannot be reconstructed from deployed32 weights; protected provenance is not authenticity.
AC evidence: 67 dependency-free analytical/rejection/publication cases +6 actual optional TASK-007 integrations, including all supported feature dimensions/activations and configured depths, exact weights, full-contract mismatch, unchanged actors and canonical identities. Numeric limits fixed before measurement: scalar-chain abs2e-7; manufactured/retained raw and clipped abs1e-5 for these fixtures only. Manufactured max raw/clipped2.2079754108395022e-8. Retained raw/clipped errors scale0=3.73529920882909e-9/3.73529920882909e-9, scale0.01=2.1523675446111223e-8/7.824688341706576e-9. Retained deployment hashes scale0=faa0e415b70e51ec678099392fe6d9e7efe56c083cc7ff78feff94626f5fcd22 and scale0.01=146b90d3af98cab422677a69c4641a8b624db6af8482132ba9f1444c49a6fa6c; behavior hashes and input hash in report/docs. Repeated retained smoke at fresh output path produced identical report/hashes.
Final bounded commands/results are in docs/dpg-snapshots-validation.md: focused73 passed3.50s; full581 passed5 skipped7.86s; clean no-torch wheel530 passed8 skipped4.18s; pip check/git diff --check passed. All execution oneCPUthread/2GiB address space/300s percommand/<100MiB outputs. Implemented and small-test verified; no in-scope blocked checks. Long-run verified none; no long-run handoff applicable. External writer checks skipped without selected CharLES source; GPU parity, solver activation, physical validity, production sigma/quality and later milestone gates remain unverified and require their own work/approval. No expensive execution or follow-up task started.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented deterministic bounded DPG v1 snapshots, actor-only compatibility and content identities, separate float32 export, safe exclusive publication and a PyTorch-free raw/clipped reference evaluator. Reused the existing TASK-007 loader/behavior_copy through a thin optional adapter. Verified 73 focused tests, 581 full-suite passes (5 optional skips), 530 clean no-PyTorch passes (8 skips), and repeat-identical retained-actor smoke exports within the CPU budget. Exact format/settings/commands/identities/errors and TASK-009 handoff are documented in docs/dpg-snapshots{,-validation}.md. No production fitting, GPU/solver/CFD execution or qualification; no long-run handoff applies.
<!-- SECTION:FINAL_SUMMARY:END -->
