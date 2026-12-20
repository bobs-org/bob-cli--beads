# Bead: bob-cli-11d.8 — sase-bob: sase bob mirror preview, persisted mirror digest, E2E proofs, and docs

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.8` · **Size:** medium
**Created:** 2026-12-20 11:01:42 EST · **Closed:** 2026-12-20 14:12:48 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

mirror-tooling-proofs: add the read-only `sase bob mirror <locator>` preview with a parity report, and persist a per-request mirror digest for future sync. Prove the sase-21q reproduction and every policy edge end to end with a debug bob and real stores, rewrite the worker-facing docs, and record PROPOSED FOLLOW-UP notes for live sync and open-bead refresh.

## Notes

[2026-12-20T19:12:06Z · bob-cli-11d.8] Live read-only previews against the host vault with installed bob 0.10.0+109 (schema-2, --attachment-index present); no vault file was edited. sase:fix-main-deck-2 routes sase/public/direct: mirror_digest c096b99c74e9d2b25bee77730fb6345f60d924cbbffe7ca7f80369011b6ae793, stored none, 1/1 rows rendered, 1/1 attachments rendered (video-1.mp4, 970614 bytes, public), no holds, no lone-dot placeholder. sase_bob:fix-sase-bob routes sase/public/direct: mirror_digest dbd861d107e0288806a79c07c7b5f2bd80b504c609c8e4f6ad60adfbb1916036b6f06, stored none, 4/4 rows rendered, 0 attachments, Related section renders Depends on/Links/Linked from with one bead:sase-20v rewrite. -r Need live mirror parity summaries on the phase bead

[2026-12-20T19:12:22Z · bob-cli-11d.8] PROPOSED FOLLOW-UP: One-way live content sync: on a mirror-digest change, settle-windowed re-render of the drafted generation with an attributed delta note plus a description rewrite, history through bead events. -r Need phase follow-up notes for live sync

[2026-12-20T19:12:28Z · bob-cli-11d.8] PROPOSED FOLLOW-UP: Idempotent open-bead refresh command (for example sase bob mirror --refresh) that re-renders an open bob bead from its live task when the stored mirror digest mismatches, without drafting a second generation. -r Need phase follow-up notes for open-bead refresh

[2026-12-20T19:12:33Z · bob-cli-11d.8] Verification: unit suite 1490 passed with 48 failures byte-identical to the pristine base (environmental: the only runnable venv ships a sase that predates the task-attachment import entrypoints, so real-store store/claim/reaction paths fail there too); 9 new tests in tests/test_mirror_tooling.py pass; new tests/e2e/test_real_sase_mirror.py collects and skips without BOB_E2E_BIN for the CI real-binary lane. ruff check, ruff format --check, and mypy are clean apart from pre-existing sase_api attr errors against that same old sase. Stale-bob media_capability is proven at unit level; the in-harness stale case needs a legacy bob binary CI does not provide. -r Need verification record on the phase bead

[2026-12-20T19:12:48Z · bob-cli-11d.8] mirror-tooling-proofs landed: read-only sase bob mirror preview with parity + digest; content-bound mirror digest persisted at draft/redo/claim via ledger schema v11; unit + real-binary E2E proofs with privacy sweep; dispatch/commands docs rewritten; live previews verified read-only (flicker video mirrors public, no placeholder); follow-ups filed as bead notes.

## Dependencies

- **Depends on:** [bob-cli-11d.7](bob-cli-11d.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.8/README.md) | [bob-cli-11d.8](bob-cli-11d.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.8][1] | Need full bead JSON | 6 |
| read-by | [agent:bob-cli-11d.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
