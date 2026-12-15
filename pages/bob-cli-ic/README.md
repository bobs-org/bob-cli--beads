# Bead: bob-cli-ic — bob gmail list -r fails the whole listing when one saved thread cannot be read

[Bead Pages](../README.md) / bob-cli-ic

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.cv` · **Size:** small
**Created:** 2026-11-07 13:29:09 EST · **Closed:** 2026-12-12 15:34:35 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-i1][1] | Reply detection for linked tasks would likely build on list -r style remote counts; a per-row-tolerant remote count is a prerequisite-quality fix |
| related | [bead:bob-cli-iv][2] | bob gmail list -r reads saved threads through the same thread_metadata call |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-i1/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-iv/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/gmail/list.rs:103-113 (list::run, remote_message_count(...)? inside the per-row loop)`

Found by code reading during the Gmail thread ↔ note sync research (not yet reproduced live; apollo has no working gog read grant).

`list::run` with `--remote` loops over every displayed row and calls `search_peek::remote_message_count(...)?` (src/native/gmail/list.rs:103-113). The `?` propagates the first per-row error out of the whole command, so the listing prints nothing but one error document.

Repro (fake gog, the same way the Gmail tests do):
1. Save two threads in a temp vault, so `bob gmail list` shows two rows.
2. Point `BOB_GMAIL_GOG` at a fake gog whose `gmail thread get <id> --format metadata` returns a normal thread for one id and a 404 (the `gone` path) for the other.
3. Run `bob gmail list -a -r -f json`.

Expected: both rows are listed; the readable one has `new_messages`, the other is marked unreadable/gone (and the human table shows that row without a `+N new` count).
Actual: `{"ok": false, "error": {...}}`, with no rows at all.

Also fix while there: the `-r|--remote` paragraph in docs/gmail.md (line 574) sits under "## Link", not "## List".


`bob gmail -r` is the only way to see which saved mail notes have fallen behind Gmail (notes refresh only on demand). One thread deleted in Gmail, or any single transient per-thread failure, hides drift for every other tracked thread. It also blocks scripting a "refresh stale notes" job on top of `list -r`. Fix size: per-row error handling in list.rs plus table/JSON rendering for a failed row, a fake-gog test, and the docs move.

## Notes

[2026-12-12T20:34:35Z · bob-cli-x9.6] Fixed in src/native/gmail/list.rs under phase bob-cli-x9.6. Failing before: in tests/gmail_search_peek.rs, list_remote_keeps_the_healthy_row_beside_a_missing_thread got exit 1 and only {"ok":false,"error":{"kind":"not_found",...}}. Passing after: the healthy row keeps new_messages 1, the missing row has new_messages null plus remote_error, the table marks it `1 (not found)`, and the command exits 0. Also covered: wrong thread, malformed response, timeout, rate limit (no further requests), all rows failed (ok false, exit 1), and old gog / sign-in / disabled API still failing the whole command. The `-r` paragraph in docs/gmail.md moved from Link to List. `just check` and `just docs-check` pass.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ic: bob gmail list -r fails the whole listing when one saved thread cannot be read [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.6][1] | Original bug behind phase gmail-partial-list | 2 |
| read-by | [agent:research.6i.cdx][2] | Record current statuses for the independent top-ten recommendation | 2 |
| read-by | [agent:research.6i.final][3] | Lead researcher: verify status and size for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.grk][4] | Verify highest-impact product-bug task beads against current code | 2 |
| read-by | [agent:research.6i.mus][5] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
