# Bead: bob-cli-x9.6 — One unreadable thread no longer blanks the Gmail list

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.6` · **Size:** small
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 15:34:40 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

gmail-partial-list: keep healthy rows in `bob gmail list -r` and mark the failed ones (bob-cli-ic).

## Notes

[2026-12-12T20:34:24Z · bob-cli-x9.6] PROPOSED FOLLOW-UP: bound repeated timeouts in `bob gmail list -r` — a timeout is now a per-row failure (as the plan asks), so a stalled network can cost up to gmail.timeout_secs (default 60s) for every displayed row, where the old code stopped at the first one; only a rate limit stops the remaining requests. Consider stopping after two timeouts in a row.

[2026-12-12T20:34:29Z · bob-cli-x9.6] PROPOSED FOLLOW-UP: docs/reference/json-outputs.md sits at exactly its 6000-word lint cap — any JSON field added there now fails `just docs-check` until other text is cut; split the page or trim it.

[2026-12-12T20:34:40Z · bob-cli-x9.6] Verified: `just check` exit 0 (all test binaries pass), `just docs-check` passes, 13/13 in tests/gmail_search_peek.rs; the new per-row tests failed before the fix. Ran the built bob against a fake gog with one deleted thread: healthy rows show `1 (+1 new)` beside `1 (not found)`, exit 0. Implements gmail_partial_exit = zero. JSON change is additive. Closed bob-cli-ic. Unclassified gog failures and network errors are also kept per row; setup, gog version, sign-in, and disabled-API failures still fail the whole command.

## Dependencies

- **Depends on:** [bob-cli-x9.5](bob-cli-x9.5.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [bob-cli-x9.7](bob-cli-x9.7.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.6/README.md) | [bob-cli-x9.6](bob-cli-x9.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`bb2cbef`](https://github.com/bobs-org/bob-cli/commit/bb2cbef65c6fb271e33b242e5720b4b16b2d0284) | fix(gmail): keep healthy rows when one thread cannot be read | [bob-cli-x9.6](bob-cli-x9.6.md) | 2026-12-12 15:35:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.6][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.6/README.md

<!-- sase:referenced-by:end -->
