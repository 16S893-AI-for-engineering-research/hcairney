---
id: TASK-021
title: Implement live framing and bounded delivery
status: Done
assignee:
  - '@openai'
created_date: '2026-10-24 22:16'
updated_date: '2026-10-30 04:01'
labels:
  - stage-5
milestone: m-4
dependencies:
  - TASK-014
references:
  - implementation_plan.md
type: task
ordinal: 21000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Proposal M5.1. Source: implementation_plan.md §§6–7, 9, and §8 Stage 5.

Transport must carry existing local codecs safely without becoming a second learning protocol. Own wire version/handshake, framing/checksums, limits, backpressure, acknowledgements and retry identity. Exclude training orchestration. Reference protocol/live_client patterns in §7 are inspection-only.

Session boundary: implementation plus small deterministic tests and bounded smoke tests. Document the relevant CPU/GPU/CFD budget before running; long validation is a handoff, not implicit authorization. Review prerequisite task handoffs and actual current code before planning. Keep project-specific implementation local under channel_sgs; reference projects are inspection-only and legacy smarties remains unchanged.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Same-host loopback TCP Python/C++ transport wraps existing snapshot/episode v1 bytes with a distinct versioned handshake, explicit identities and integrity checks; existing artifact semantics and legacy smarties remain unchanged.
- [x] #2 Live acquisition is in memory with independent pre-allocation frame/type/count ceilings, one pending episode and one outstanding data message; configurable 256 MiB default episode-content ceiling plus separately bounded live overhead/overlap prevents unbounded memory without payload-file fallback.
- [x] #3 Receipt, complete-content validation and higher-level replay/training/activation outcomes remain distinct; explicit buffer release and bounded identical-retry/conflict handling work before and after payload release without claiming crash recovery.
- [x] #4 CPU fake-peer tests and a real Python/C++ loopback smoke test cover partial I/O, truncation, malformed/oversized frames, versions, corruption, missing chunks, lost acknowledgements/reconnects, conflicts, blocked peers, timeouts and memory limits.
- [x] #5 Memory codec entry points preserve file-format content and validation equivalence; offline file workflows remain unchanged and live transport requires no episode-payload or deployment-snapshot files.
- [x] #6 Resolved endpoint/limit/deadline/retry settings are serialized; optional default-off monotonic timing emits bounded delivery/validation/byte/retry summaries without modifying artifact identities.
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [x] #1 Record changed paths, exact bounded test commands/results and resolved contracts/settings so a fresh-context successor can continue; serialize run-affecting decisions.
- [x] #2 Distinguish implemented, small-test verified, long-run verified and blocked checks. Record unavailable GPU/CharLES checks explicitly; mocks do not establish solver integration or physical validity.
- [x] #3 For deferred longer runs, provide validated configuration, launch/resume/analysis commands, prerequisites/resources/budget, expected artifacts and success/failure checks. Require explicit approval for expensive execution; do not claim pending milestone gates passed.
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Preserve snapshot/episode v1 semantics; add public memory snapshot codecs and a bounded in-memory RowWriter mode with file/memory equivalence tests.
2. Implement a local wire-v1 module in Python and CPU-only C++: fixed hashed headers, independent per-type limits, loopback handshake, synchronous deadline-limited I/O, explicit episode/snapshot identities and bounded retry records.
3. Provide one-pending-episode receiver/sender APIs, validation through existing MemoryContents validators, explicit replay-handoff release and separate snapshot ownership. Reconnect/resend only within live-process retry bounds; no learning/activation claims or crash recovery.
4. Test-first exercise frames, memory preflight, lost ACK/reconnect, duplicate/conflict handling before/after release, blocking/timeouts and real Python/C++ loopback delivery; run relevant offline regressions.
5. Document resolved settings/wire/ownership/budgets, exact checks and TASK-022/023 integration handoff; finalize only objectively verified criteria.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
User-approved design clarification (requirements only; no implementation or verification claimed).

Purpose and scope
- Provide safe delivery of existing immutable DPG snapshots and episode content, not a second learning protocol. TASK-021 owns wire framing, handshake, bounded acquisition, acknowledgements and reconnect identity; TASK-022 owns admission/replay/update transactions; TASK-023 owns solver collection and activation integration.
- Initial deployment: one single-rank solver environment and one Python service on the same host. Python listens on TCP 127.0.0.1; solver connects. Make endpoint settings explicit/configurable but restrict initial operation to loopback. Future priority is multiple solver environments feeding one learner, not distributed model training; defer remote networking/security, multi-environment queues/scheduling and concurrency. Preserve explicit environment identities.

Approved in-memory path (supersedes earlier discussion of disk staging/completed file delivery)
- Collect the full encoded episode in bounded solver host memory and send only at the episode boundary. No streaming during active collection initially. Python receives into bounded memory, validates existing content, registers non-archiving admission and copies into replay arrays.
- No mandatory episode-payload or deployment-snapshot files in the live path; no silent fallback to disk and no automatic live payload archive. Existing offline file-output workflows remain available and unchanged. Small admission/transaction records, settings, identities, logs and later checkpoint-owned files are separate from payload retention.
- Reuse existing snapshot v1 bytes and episode v1 chunk/manifest schemas, field ordering, hashes and scoring validation. Add memory encode/decode entry points where missing; Python uses MemoryContents/admit_contents. Do not invent new scientific schemas, legacy smarties identities or probability fields. Verify memory/file content equivalence.
- One connection, one pending episode on each side, one data message awaiting acknowledgement, no background send queue. Slow receivers block/fail the sender within configured deadlines; never drop rows.

Limits and memory ownership
- Retain configurable episode_bytes default 256 MiB from TASK-014 as the encoded-content ceiling, not a scientific requirement or total-process memory cap. Existing defaults: chunk_rows=4096, chunk payload=1 MiB, writer host buffer=4 MiB, selected GPU staging=1 MiB; preflight includes 1 MiB metadata allowance, 36-byte chunk headers and <=512 descriptors. Preserve independent receiver ceilings; peer requests cannot raise them.
- Whole-episode live storage is additional to existing collection buffers. Bound/document Python object overhead, receive buffers and overlap with replay insertion arrays, plus solver buffers and retained retry/snapshot bytes. Calculate a conservative live memory budget before advancement, avoid unnecessary whole-episode copies and reject incompatible settings. Replay capacity/byte budget remains separate. Allocation failures stop explicitly.
- Use separate bounded frame limits by message type rather than snapshot fragmentation initially. Existing snapshot maximum is 4,065,596 bytes (64 KiB metadata, <=1,000,000 parameters, <=16 layers, width<=1024); row chunk limit includes the 36-byte header beyond payload. Bound control metadata/counts and retry records too. Check all lengths before allocation.
- TASK-021 exposes explicit buffer ownership/release; receipt or content validation alone does not authorize sender release. TASK-022 records successful replay handoff and provides higher-level confirmation; both sides then release encoded episode buffers. Retain lightweight retry/transaction identity after payload release. Retain current/pending snapshot bytes while needed for installation/retry; release superseded bytes only once safe (TASK-022/023).

Wire semantics, retries and failure
- Define a distinct channel_sgs wire protocol v1 with fixed-size frame header, message type, declared lengths, explicit versions/identities and integrity hashes. Handshake confirms supported wire/artifact versions, intended environment and compatible independent limits; detailed scientific compatibility remains in existing validators. Minimal operations cover handshake, episode start/chunks/final metadata, snapshot, acknowledgement and explicit error.
- Distinguish chunk receipt/integrity, whole-episode content validation, admission/replay handoff, training completion and solver snapshot activation. Chunk receipt means validated bytes retained in memory, not crash durability. Validation is not admission/training; snapshot receipt is not installation. Keep incomplete content pending until existing final validation succeeds.
- Identical retries are harmless; conflicting contents under the same identity fail. Use explicit environment/episode identity and artifact/snapshot hashes, not paths or connection numbers. Support bounded reconnect/resend only while the processes remain alive, including lost acknowledgements and retries after buffers have been released. Do not rerun updates or silently recreate completed work; detailed transaction handling belongs to TASK-022.
- Starting configurable settings: connect timeout 30s, no-progress timeout during active transfer 60s, up to 3 reconnect attempts within an overall 120s reconnect budget. Distinguish legitimate training/boundary waits from active-transfer inactivity; TASK-022/023 define explicit separate boundary wait behavior/timeouts.
- Exhausted retries, corruption, conflicts, incompatibility or allocation errors propagate clearly and stop advancement; never skip data or silently continue on an old policy. Process-exit/restart recovery is unsupported here: persistent admission history does not restore volatile replay/optimizer/flow state. No automatic promotion or continuation after restart; later checkpoint/recovery tasks own this.

Optional timing and verification
- Optional timing flag defaults off. Use monotonic durations for sender total episode delivery, chunk send-to-ack, receiver processing/validation, transferred bytes, retries and effective throughput. Log bounded summaries outside scientific artifact identities. Send-to-ack includes receiver work, not pure network latency. Do not require synchronized clocks. Training/install timing belongs to later integration tasks.
- TASK-021 completion uses small CPU tests plus a real Python/C++ loopback smoke test, not CFD. Cover partial reads/writes, truncation, malformed/oversized frames, unsupported versions, corruption, missing chunks, conflicts, reconnect/lost acknowledgement, slow/blocked peers, deadlines and bounded memory/buffer release. Verify transport never reports admission/training/activation as its own success.
- Declare concrete CPU/build/output budgets before tests. No GPU/CFD or expensive validation authorized by this requirements update. Actual loop orchestration, solver activation and multi-episode CFD qualification remain TASK-022 through TASK-025. Serialize all resolved run-affecting settings and document exact tests and remaining gates.

Execution budget declared before testing: CPU only, one numerical thread; individual pytest commands <=300s, total test/build <=20min, native g++ <=2 concurrent jobs/120s each, <=2GiB test RSS and <=256MiB new temporary/output data. Tiny fixture payloads only; no 256MiB allocation stress, GPU, CFD, external solver rebuild or long validation. Independent default live reservation will be calculated/documented, not inferred from RSS. No reference/legacy source changes.

Baseline plus first framing slice: CPU pytest tests/test_live.py tests/test_snapshots.py tests/test_rows_writer.py tests/test_admission.py: 181 passed in 10.17s after intended missing-module red. Added public snapshot memory codec, memory RowWriter mode, Python framing/ownership and CPU C++ framing/sender/snapshot receiver; native host-only g++ build passes. Verification still in progress; no acceptance criterion claimed yet.

Implementation complete; these results supersede the historical requirements-only notes above. All code is project-local. New wire v1 uses a 68-byte little-endian SHA-256 frame header, explicit environment/episode/artifact or snapshot identities, handshake version/independent-limit checks, bounded per-type acquisition, one pending episode and synchronous one-request/ACK delivery. Python EpisodeReceiver/ServerSession and Python/C++ senders support same-process reconnect/resend; snapshot receivers validate existing v1 bytes without installation. Explicit owner confirmations control payload release; bounded identity/descriptors survive release. No admission, replay update, training, activation or crash-recovery success is generated by transport. Retry-history exhaustion fails closed rather than evicting old identities.
Memory codecs: public Python encode_snapshot/decode_snapshot; native decode_snapshot; memory-only RowWriter(metadata)/take_contents with exact existing pending/chunk/manifest bytes. Existing offline signatures, artifact identities, scoring and file workflows remain unchanged. Complete episode is retained in bounded host memory, never silently staged to payload files. Live collection preflight must run in addition to artifact preflight before advancement.
Serialized defaults: examples/live-transport-settings.json; resolved_document in both languages returns settings plus reservation. Endpoint127.0.0.1:5555; episode256MiB, chunk payload1MiB(+36 header), metadata1MiB, control64KiB, snapshot4065596 bytes, max512 chunks, 64 retry records per owner, connect30s/progress60s/3 reconnects in120s; timing off. Separate overhead192MiB, replay overlap256MiB, collection host4MiB; conservative total758785400 bytes <=805306368 (768MiB). Replay capacity and existing selected GPU staging remain separate. Actual descriptor bytes may constrain count before512; preflight detects it. No peak-RSS certification claimed.
Verification: intended missing-module red first; baseline/framing181 passed10.17s; focused transport83 passed25.16s; final full CPU command OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 CUDA_VISIBLE_DEVICES='' timeout300 pytest -q:871 passed/189 optional skips41.50s, log evidence/task021/cpu-tests-final.log (local ignored evidence). Prior full run also871/189 in41.65s. Actual host C++ builds/loopback exchanges ran, not skipped. Coverage includes memory/file exact byte+validation equivalence; malformed/oversized/type/version/checksum/truncation frames; partial reads/forced writes; missing chunks; descriptor/count/memory preflight; wrong handshake; lost START/chunk/final ACK and reconnect; external release before lost final ACK; conflicts before/after release; no duplicate validation; blocked readers/writers/timeouts; exhausted retry count; snapshot integrity/case validation and explicit release. Strict -Wall -Wextra -Werror host g++ build, Python compileall and git diff --check passed. No GPU/CFD or external solver rebuild/source changes.
Changed paths and exact bounded commands/contracts/remaining gates: docs/live-transport.md and docs/live-transport-validation.md, linked from README.md, docs/verification.md, docs/dpg-snapshots.md and docs/episode-artifacts.md. Implementation paths: src/channel_sgs/{live,live_snapshots,snapshots}.py; native/include/channel_sgs/{live,rows,snapshot}.hpp; native/src/{live,rows,snapshot}.cpp; native/tests/live.cpp; native/CMakeLists.txt; tests/test_live.py; tests/test_live_protocol.py; examples/live-transport-settings.json.
Implemented/small-CPU verified only. No in-scope GPU check required or blocked; optional device/native/external-source skips are explicitly unverified, not passes. Stage5 live-loop gate, solver activation, multi-episode CFD, physical validity, long-run performance and process restart remain unverified/outside TASK021. No deferred longer TASK021 run or validated scientific launch/resume configuration exists. TASK022/023 must provide their own orchestration/wait/install integration and future qualification configuration/budget; expensive execution requires explicit approval. Do not use tiny transport fixtures as a scientific pilot.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Implemented bounded in-memory Python/C++ loopback wire v1, handshake/integrity/type limits, same-process reconnect identity, explicit owner-controlled release and default-off timing. Added memory snapshot/episode entry points with exact offline byte/validation equivalence. Serialized settings and conservative 758785400-byte reservation; no payload-file fallback. Verified83 focused transport tests,871 full CPU passes/189 opt-in skips, real C++ exchange and strict host build. Contracts/commands/handoff: docs/live-transport{,-validation}.md. No GPU/CFD, solver activation, training orchestration, long-run or restart-recovery claim.
<!-- SECTION:FINAL_SUMMARY:END -->
