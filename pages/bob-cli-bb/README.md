# Bead: bob-cli-bb — Link-form reuse of a completed multi-word Pomodoro name authors a hyphenated spelling (DEEP WORK → DEEP-WORK)

[Bead Pages](../README.md) / bob-cli-bb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.2c.final` · **Size:** small
**Created:** 2026-10-24 06:53:52 EDT · **Closed:** 2026-10-24 09:18:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-a9][1] | Both touch how Bob spells a reused Pomodoro start/name token; a fix here should keep the short start tokens consistent |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-a9/README.md

<!-- sase:links:end -->

## Description

Scratch vault (BOB_NOW=2026-10-24T10:00, BOB_DAY_FILE pointing at it) whose `## Pomodoros` holds a completed `- [x] (**0920-0950** [t:: 30m]) — DEEP WORK` plus an inbox note with task `^foo1`:

- `bob capture --bob-dir <vault> -d '=#deep-work'` (start form) → `would start … DEEP WORK` (spelling kept; the start path reuses the CompletedOnly entry's name).
- `bob capture --bob-dir <vault> -d '@inbox_t:foo1#deep-work'` (link form) → `Linked under DEEP-WORK · created DEEP-WORK` (spelling lost).

Root cause: `select_named` returns `CompletedOnly(entry)`, and `capture_task_toggle/ledger.rs` routes it to `plan_created_named_entry` → `relocation.rs::insert_named_placeholder`, which names the new entry `canonicalize_pomodoro_name(selector)`, so the slug `deep-work` becomes `DEEP-WORK`. The start path (`capture/pomodoro_start.rs`, the `CompletedOnly(entry)` arm near line 1102) already prefers `entry.name`. The same `canonicalize_pomodoro_name(selector)` pattern also appears in `capture/pomodoro_insert.rs:261` (`insert_named_pomodoro_child_block`) and `capture/pomodoro_link.rs` around line 1085. Audit those for the same CompletedOnly case.

Fix: when the selection is `CompletedOnly(entry)`, name the new entry with the completed entry's canonical name, for every creating path (link, child-block insert, start). Add a regression test per path with a multi-word completed name.

---

\## Bug

- **Location:** `src/native/capture_task_toggle/relocation.rs::insert_named_placeholder (also audit capture/pomodoro_insert.rs:261 and capture/pomodoro_link.rs CompletedOnly arm)`

Scratch vault (BOB_NOW=2026-10-24T10:00, BOB_DAY_FILE pointing at it) whose `## Pomodoros` holds a completed `- [x] (**0920-0950** [t:: 30m]) — DEEP WORK` plus an inbox note with task `^foo1`:

- `bob capture --bob-dir <vault> -d '=#deep-work'` (start form) → `would start … DEEP WORK` (spelling kept; the start path reuses the CompletedOnly entry's name).
- `bob capture --bob-dir <vault> -d '@inbox_t:foo1#deep-work'` (link form) → `Linked under DEEP-WORK · created DEEP-WORK` (spelling lost).

Root cause: `select_named` returns `CompletedOnly(entry)`, and `capture_task_toggle/ledger.rs` routes it to `plan_created_named_entry` → `relocation.rs::insert_named_placeholder`, which names the new entry `canonicalize_pomodoro_name(selector)`, so the slug `deep-work` becomes `DEEP-WORK`. The start path (`capture/pomodoro_start.rs`, the `CompletedOnly(entry)` arm near line 1102) already prefers `entry.name`. The same `canonicalize_pomodoro_name(selector)` pattern also appears in `capture/pomodoro_insert.rs:261` (`insert_named_pomodoro_child_block`) and `capture/pomodoro_link.rs` around line 1085. Audit those for the same CompletedOnly case.

Fix: when the selection is `CompletedOnly(entry)`, name the new entry with the completed entry's canonical name, for every creating path (link, child-block insert, start). Add a regression test per path with a multi-word completed name.


Silently forks a theme into a hyphenated twin the moment a spaced name is reused through the link form. The live vault already shows this: on 2026-10-08 an open `— SASE-V18` placeholder sits below four completed `— SASE V18` sessions. The plan budget then counts two themes, Stats splits the history, and the planned Pomodoro theme catalog would show both spellings. 18 of the vault's 86 distinct Pomodoro names contain spaces.

## Notes

[2026-10-24T13:18:35Z · bob-cli-bc.1] Verified lossless reuse: completed_multiword_reuse_keeps_spelling plus live probes reusing completed deep-work keeps DEEP WORK; CompletedOnly arms in ledger/relocation, pomodoro_insert, pomodoro_link now name the new entry with the completed entry's canonical spelling

[2026-10-24T13:28:19Z · bob-cli-an.6.6.6.5.land] Verified by lander bob-cli-an.6.6.6.5 (2026-10-24). adb9c324 adds completed_only_reuse_name, used on the link, child-block insert, start, and project-note paths. Exact bead repro in an isolated git vault with the fresh build: BOB_NOW='2026-10-24 10:00:00' BOB_DAY_FILE=day.md bob capture '@inbox_t:foo1#deep-work' -> 'Linked under DEEP WORK · created DEEP WORK', and day.md gains '- [ ] () — DEEP WORK' with the link (no DEEP-WORK). The start paths (pomodoro_start.rs CompletedOnly arms) already preferred entry.name. Three CLI regressions in tests/cli/capture/pomodoro_link.rs pass in just check. The live SASE-V18 fork is left as evidence per the plan.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bb: Link-form reuse of a completed multi-word Pomodoro name authors a hyphenated spelling (DEEP WORK → DEEP-WORK) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.3][1] | need task evidence for pomodoro name reuse phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.land][2] | Lander bob-cli-an.6.6.6.5 checking current status before close | 2 |
| read-by | [agent:bob-cli-bc.1][3] | lossless phase needs to check if predecessor fix already landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bc.1/README.md

<!-- sase:referenced-by:end -->
