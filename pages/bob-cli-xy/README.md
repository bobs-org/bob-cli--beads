# Bead: bob-cli-xy — Task Split leaks a bullet's \[created::\] field into the new task's title, block ID, and stub alias

[Bead Pages](../README.md) / bob-cli-xy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.99.cld` · **Size:** small
**Created:** 2026-12-14 08:38:36 EST · **Closed:** 2026-12-14 21:13:23 EST

## Description

`bob task split` strips the italic note-stamp lead before it builds a new task, but it does not strip an inline `[created::YYYY-MM-DD]` field that the bullet already carries. Capture writes that field on every notebook note and on plain top-level bullets, and 183 live plain bullets in 42 notes carry it today.

The result is a task with two `created` fields, a block ID that contains the word `created`, and a stub alias that shows the raw field. Tasks 8.6.0 keeps the older of the two dates, so the new task does not read as created today, which docs/task-split.md section 2 promises.

The JavaScript twin builds its line the same way (bob-plugins `257-task-split-apply.js`, the `taskLine` template), so both need the fix plus shared vectors in `tests/fixtures/task_split/vectors.json`.

Related gap, same cause: the Ctrl+Shift+] promote path keeps any existing `created` value as is, so a bullet carrying a datetime would become a #task line whose `created` Tasks cannot read.

---

\## Bug

- **Location:** `src/native/task_split/plan.rs (title from strip_note_stamp; task line near line 339) and bob-plugins plugins/bob-navigation-hotkeys/src/257-task-split-apply.js:516`

In a throwaway vault, put "- Ping Alice [created::2026-12-01]" under an existing "#task ... ^bar" in foo.md, then run: BOB_DIR=<vault> BOB_NOW=2026-12-14T09:00:00 bob task split -d -o -f json foo:bar -n 1. Output has block_id "ping-alice-created", title "Ping Alice [created::2026-12-01]" and stub "[[#^ping-alice-created|Ping Alice created::2026-12-01]]". Seen with bob 0.9.0+17.gf3f35b3.

Any split of a notebook note or other plain bullet that already has a created field gets a wrong ID, alias and effective creation date.

## Notes

[2026-12-14T13:39:04Z · research.99.cld] Scope check on the same build: the full split plan was reproduced for a note under a task. For section bullets in an area note and in a notebook, only the candidate listing was checked (bob task split -d -f json NOTE -s SECTION); both list the title with the raw [created::...] field, so they enter the same title path, but no split plan was run for them.

[2026-12-15T02:13:23Z · bob-cli-y6.1] Fixed by epic bob-cli-y6 phase bob-cli-y6.1 (split-leak). Rust plan.rs clean_split_title and the JS twin taskSplitCleanTitle (256-task-split-plan.js) drop every bracketed [key:: value] field from the title, alias, and minted ID for notes, drawer entries, section bullets, and carried reqs; an ^anchor written before fields is still reused; a fields-only bullet refuses as split_not_splittable; parenthesized (key:: value) prose fields stay. The bug repro (BOB_NOW=2026-12-14T09:00:00 bob task split -d -o -f json foo:bar -n 1) now gives block_id ping-alice, title "Ping Alice", stub [[#^ping-alice|Ping Alice]]. Shared vectors SP62-SP69 (created, spaced datetime created, created_at, closed_at, fresh, by) pass in both cargo and node; the old JS fails SP62. The promote path (030-task-toggles.js) now cuts a [created::YYYY-MM-DDTHH:MM] value to its date. just test, just lint, just fmt, just docs-check, and npm test pass; plugins deployed with bob plugins sync.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xy: Task Split leaks a bullet's [created::] field into the new task's title, block ID, and stub alias [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.1][1] | Phase fixes READY bug bob-cli-xy; need its details | 2 |
| read-by | [agent:research.6r.final][2] | Adjudicate swarm disagreement: does Task Split leak created fields into titles/IDs (mus) or does clean_description already strip them (gem) | 1 |
| read-by | [agent:research.6r.mus][3] | Research task create/close time sequencing | 1 |
| read-by | [agent:research.99.final][4] | Verify cld researcher's filed split bug for the universal-create-prop consolidation report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6r.final/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6r.mus/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.99.final/README.md

<!-- sase:referenced-by:end -->
