# Bead: bob-cli-uj.7 — Capture breadcrumbs: record-value completions show where a choice lives

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.7` · **Size:** small
**Created:** 2026-12-05 07:53:57 EST · **Closed:** 2026-12-05 10:39:23 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

capture_breadcrumbs: in bob-cli, order Choices record-value completions in outline pre-order and add an additive `detail` such as `in 🧱 What is SASE?` for nested choices, benched against the capture latency budget. In bob-mac-capture, render that detail as the row's secondary text. Capture grammar is unchanged.

## Notes

[2026-12-05T15:39:12Z · bob-cli-uj.7] PROPOSED FOLLOW-UP: run macos-ci-check from sase/repos/linked/bob-mac-capture (throwaway-branch gate incl. macOS build) for the recordValue secondaryText change, or watch the exact-SHA macOS run after push; athena Swift build + 96 CompletionRowContentTests already pass

[2026-12-05T15:39:23Z · bob-cli-uj.7] capture breadcrumbs done and verified: Choices record-value rows follow outline pre-order with additive detail 'in <ancestors>' (flat/held/list/root rows omit it; matching stays on key+label); Mac renders detail as recordValue secondaryText. Verified: 4 new lib tests + 48 records-module + 247 capture_complete lib + 2387 cli capture + 112 records/albums all pass; fmt clean; clippy no new warnings; docs-check passed; athena swift build + 96 CompletionRowContentTests pass incl. new breadcrumb test. Bench (51 runs, outlined album): before median 33.57ms/p95 39.15ms; after medians 31.6-41.7ms/p95 39.7-52.5ms across runs with high host-load variance, no systematic regression. No epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-uj.1](bob-cli-uj.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.12](bob-cli-uj.12.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.7/README.md) | [bob-cli-uj.7](bob-cli-uj.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a36d67a`](https://github.com/bobs-org/bob-cli/commit/a36d67a66e9dfde27880233fd1a28375a1f8adfe) | feat(capture-complete): order record choices in outline pre-order with breadcrumb detail | [bob-cli-uj.7](bob-cli-uj.7.md) | 2026-12-05 10:40:59 EST |
| bob-mac-capture | [`bob-mac-capture@52cc0e3`](https://github.com/bobs-org/bob-mac-capture/commit/52cc0e31a9827743175c4a1aed2575a8bb910c72) | feat(capture): render record value detail as secondary text | [bob-cli-uj.7](bob-cli-uj.7.md) | 2026-12-05 10:41:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.7][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-uj.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md

<!-- sase:referenced-by:end -->
