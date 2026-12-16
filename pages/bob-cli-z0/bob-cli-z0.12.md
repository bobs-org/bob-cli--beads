# Bead: bob-cli-z0.12 — Shared SnapshotService in bob-ledger-tools

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.12` · **Size:** medium
**Created:** 2026-12-15 10:32:49 EST · **Closed:** 2026-12-15 22:56:42 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshot_service: move the write service out of bob-articles into a shared SnapshotService fed by one cached background `bob snapshots list -f json`, with capability gating, refresh triggers, album pre-flush, and zero spawns from paint.

## Notes

[2026-12-16T03:56:19Z · bob-cli-z0.12] PROPOSED FOLLOW-UP: flake in bob-plugins scripts/obsidian-prose-snapshots-e2e.cjs — after the mid-render Page.reload, openPost() calls app.vault.getAbstractFileByPath("post.md") before Obsidian has re-indexed the 1500-note scratch vault and fails "open-post: missing post.md" (1 of 2 live runs on an unchanged tree; the rerun passed 33/33). openNote/openPost should wait for the file to appear before opening it.

[2026-12-16T03:56:25Z · bob-cli-z0.12] PROPOSED FOLLOW-UP: `bob snapshots list -f json` (snapshots_v1) does not name a subject's kept source files, so the plugin SnapshotService can refresh on edits to the subject note and album members but not on edits to a kept one-level embed (live drift then updates only on the next focus/keep/ref trigger). Add the latest version's source paths to each subject (additive) and have the service watch them.

[2026-12-16T03:56:42Z · bob-cli-z0.12] snapshot_service done in bob-plugins. The write service moved out of bob-articles/036 into bob-ledger-tools fragments 241tna (pure model: args, decoders, list index, typed keep result), 241tnb (reads: one cached background `bob snapshots list -f json`; refresh after keep, on window focus, on ref/ create or reading-copy change, debounced 2 s on edits to a subject with history; stale served while refreshing; readers never spawn), and 241tnc (writes: keep/retry/preview over `bob snapshots keep`, single-file save + -e, album pre-flush of every dirty editor on <album>.md or under <album>/, one queue and printing marks per subject, and the unchanged `bob prose snapshot` prose path). Exposed as bob-ledger-tools `api.snapshots` v1; bob-articles api.prose.snapshot* now delegate to it with its own bob path, plan refresh, and repaint. snapshots_v1+snapshot_write_v1 gate everything; an older bob answers unsupported (re-asked at most every 10 min) and prose behaves as today. Verified: npm test 12570 unit + 48 perf pass, 0 fail; new scripts/test-ledger-tools-snapshot-service.cjs (21 tests on reports captured from this bob-cli build) and the prose service tests (all 10 original assertions unchanged, now through the real shared service) pass; existing sheet and cabinet tests pass unchanged; npm run docs:check (bob-cli gate) passes; live Obsidian prose e2e 33/33 (one earlier run hit a reload/index flake, noted as a follow-up); a real-bob run of the service against a scratch Git vault kept a note (v3, committed, version_kept after 14 ms), kept an album from a track page after saving a dirty record editor, previewed, and typed a not-eligible refusal. Budgets: card paint zero spawns (unit-tested); vault-wide `bob snapshots list -f json` on ~/bob p50 82 ms / p95 84 ms over 25 runs (a run under load average ~50 measured p95 311 ms); sheet layout 32 ms and numbers 80 ms in the prose e2e. bob plugins sync deployed bob-ledger-tools 1.187.35 and bob-articles 0.6.6 (athena runs bob 0.9.1, so the service answers unsupported there until bob ships `bob snapshots`). API docs: docs/develop/plugin-apis.md#snapshots-v1.

## Dependencies

- **Blocks:** [bob-cli-z0.13](bob-cli-z0.13.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.14](bob-cli-z0.14.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.8](bob-cli-z0.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.12/README.md) | [bob-cli-z0.12](bob-cli-z0.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d7234c0`](https://github.com/bobs-org/bob-plugins/commit/d7234c00767bac11e7c3d0223e41855e4b3c9231) | feat(snapshots): share one SnapshotService in Ledger Tools for every note | [bob-cli-z0.12](bob-cli-z0.12.md) | 2026-12-15 22:57:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.12][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.13][2] | see what SnapshotService landed for the sheet phase | 1 |
| read-by | [agent:bob-cli-z0.14][3] | See sibling phase status, notes, and what the SnapshotService provides to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.15][4] | Sibling phase notes: what SnapshotService, cabinet, sheet, and diff provide, to build version_sheet on top | 1 |
| read-by | [agent:bob-cli-z0.16][5] | Extract exact timing figures for each phase from the untruncated notes | 2 |
| read-by | [agent:bob-cli-z0.2][6] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.land][7] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.14/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.15/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->
