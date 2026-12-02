# Bead: bob-cli-s9.14.1.3 — Publish the initial relation scan once

[Bead Pages](../README.md) / [bob-cli-s9.14.1](bob-cli-s9.14.1.md) / bob-cli-s9.14.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.3` · **Size:** medium
**Created:** 2026-12-01 16:48:40 EST · **Closed:** 2026-12-02 00:21:40 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

## Description

relation-publish: keep chunked relation reads but suppress scan-only intermediate rebuilds and notifications, preserving live edits, API flushes, and scan cancellation.

## Notes

[2026-12-02T05:21:27Z · bob-cli-s9.14.1.3] PROPOSED FOLLOW-UP: bob-cli docs-check reports generated drift for docs/reference/glossary.md on a clean bob-cli tree — BOB_CLI_DIR docs-check from this phase failed that gate after plugin inventory passed; the relation-publish plugin-apis.md edit did not touch glossary.md.

[2026-12-02T05:21:40Z · bob-cli-s9.14.1.3] Relation scan publishes once not-ready and once complete, independent of chunk count. 171-relation-index-lifecycle keeps 24-file chunks, versions, scan token, layout-ready, and teardown; scan-only chunk reads accumulate without rebuild; completed snapshot includes the overlay; live edit/rename/delete stamp live-wins so older scan reads lose; target-resolution publishes after complete. test-ledger-tools-relation-index.cjs covers many-chunk 24/48/72 (2 pubs each), ready polling, target reads, overlay, races, rescan cancel, empty/unreadable, and unload-during-await. Before: 48 files 3 pubs, 72 files 4 pubs; after: all sizes 2 pubs. Verified: npm run build, validate, docs:inventory:check, bundle budgets, relation index/mentions/chips/linked-from plus cycler/nav/bip relation tests. bob plugins sync deployed ledger-tools main.js. BOB_CLI_DIR docs-check still fails pre-existing glossary.md drift (PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [bob-cli-s9.14.1.2](bob-cli-s9.14.1.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.14.1.4](bob-cli-s9.14.1.4.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.3/README.md) | [bob-cli-s9.14.1.3](bob-cli-s9.14.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@33490e2`](https://github.com/bobs-org/bob-plugins/commit/33490e2e64e2d69011af008809572895b8f1be5a) | perf(ledger-tools): publish the initial relation scan once | [bob-cli-s9.14.1.3](bob-cli-s9.14.1.3.md) | 2026-12-02 00:23:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.14.1.3][1] | Confirm the phase bead stayed closed after finalizer keep on the linked repo | 6 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.3/README.md

<!-- sase:referenced-by:end -->
