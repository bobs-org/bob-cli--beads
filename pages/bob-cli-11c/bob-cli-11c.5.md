# Bead: bob-cli-11c.5 — Shared session module, behavior-frozen

[Bead Pages](../README.md) / [bob-cli-11c](README.md) / bob-cli-11c.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9v.plan.md) · **Assignee:** `bob-cli-11c.5` · **Size:** medium
**Created:** 2026-12-20 10:56:40 EST · **Closed:** 2026-12-20 14:03:28 EST
**Plan:** [202612/gcal\_private\_note\_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)

## Description

session-extract: move the raw-key guards, input/key parsing, card renderer, prompts, and note persistence helpers out of ack.rs into gcal/session.rs with no output change, under the existing ack and PTY tests.

## Notes

[2026-12-20T19:03:28Z · bob-cli-11c.5] Extracted gcal/session.rs from ack.rs (commit 81c10e4ca), byte-identical apart from pub(crate) visibility; ack.rs keeps queue, key dispatch, summary. Verified: cargo fmt clean, cargo check/clippy pass with repo gates (-D unused, -D private_interfaces; only pre-existing advisory warnings), 323 gcal lib tests pass incl. 5 moved session_tests unmodified, 40 gcal_ack + 7 gcal_ack_tty + 43 gcal_note_cli integration tests pass unmodified. No epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-11c.4](bob-cli-11c.4.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11c.6](bob-cli-11c.6.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11c.7](bob-cli-11c.7.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11c.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.5/README.md) | [bob-cli-11c.5](bob-cli-11c.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3cdda7c`](https://github.com/bobs-org/bob-cli/commit/3cdda7cd4be99459cdd97fa642f52d5ada417867) | refactor(gcal): extract shared session module from ack | [bob-cli-11c.5](bob-cli-11c.5.md) | 2026-12-20 14:05:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11c.5][1] | check notes and remaining work | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.5/README.md

<!-- sase:referenced-by:end -->
