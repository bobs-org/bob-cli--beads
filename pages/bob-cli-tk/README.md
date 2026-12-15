# Bead: bob-cli-tk — Return capture Go To to slash and make dot the item-start hash alias

[Bead Pages](../README.md) / bob-cli-tk

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jd](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jd.md) · **Assignee:** `bob-cli-tk.land`
**Created:** 2026-12-03 06:42:52 EST · **Closed:** 2026-12-03 12:11:07 EST
**Plan:** [202612/slash\_goto\_dot\_hash\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/slash_goto_dot_hash_alias.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md

<!-- sase:links:end -->

## Description

A whole-draft `/` opens Go To Tasks and `//` opens Go To Notes again, a `.` at an empty item start types `#` and opens the task-type menu instead of `@`, Bob Mac Capture gives that alias its usual escapes, and the superseded backslash Go To epic bob-cli-sz is closed with its follow-ups triaged.

## Notes

[2026-12-03T11:53:31Z · bob-cli-t6.8.1.land] DISCOVERED ISSUE: plugin npm run docs:check, using bob-cli 9a592c469 and bob-plugins b3d5b357 plus this landing's nav edit, ran the full bob-docs gate and found test_every_capture_token_has_a_literal_query_at_its_heading fails: the #slash-picker and #double-slash-picker search-smoke cases still use the old backslash spellings, leaving '\<query>' and '\\<query>' without literal queries at those anchors (1 failed, 449 passed). This independently reproduces the missing /<query> and //<query> examples already recorded in this epic plan's #5/#7 triage; phase bob-cli-tk.1 owns restoring those examples and smoke cases. The failure is unrelated to the Areas landing.

[2026-12-03T13:46:51Z · 1jf--code] DISCOVERED ISSUE: Reproduced just docs-check and the focused test node on bob-cli HEAD 1b566fd65944fc8fcb46f2116ebc337c38e04ccd. The deterministic failure is the #slash-picker and #double-slash-picker rows: /query and //query lack literal search-smoke queries. This is the same recurrence recorded in the epic plan and belongs to bob-cli-tk.1; the approved gap-notes contract addition did not touch capture docs or search_smoke.yml.

[2026-12-03T14:02:37Z · bob-cli-t1.15.land] DISCOVERED ISSUE: bob-cli-t1.15 landing corroborates t1.15.3 #4: focused docs token-coverage test fails on 8426786c for backslash spellings at slash-picker and double-slash-picker (1 failed, 1 passed). Corroborated bob-cli-fo. Also review completion snapshot Go To probes when restoring slash: bob-mac-capture 22e0d5e2 CapturePanelModel.swift probes (.taskGoto, "/", 0), while current bob-cli still documents backslash; t1.15 remaining-work tale will verify the probe against the then-current bob grammar rather than perpetuate mismatched fixtures.

[2026-12-03T17:11:07Z · bob-cli-tk.land] Verified complete at bob-cli d467a4c4 and bob-mac-capture 2cf367df. bob (2cd09bff, grammar 43), probed with a fresh debug build: capture-complete '/' is task_goto with scope_token '/' and action_continuation_keys ['/']; '//' is note_goto with scope_token '//' and trigger_removal_range 1..2; '\\' is no Go To; capture --dry-run '/fix' and '//cash' exit 2 with T3/T4; '\fix' plans a task. capture-rewrite: '.' gives '#' with alias {hash_item_start, key '.'}, the later-item '.' gives '#', a continuation-line '.' stays literal, '/' and '\' stay unchanged, a later-item '/' stays literal, 'Buy milk /' gives '#' (hash_menu), 'Buy milk .' gives '@' (route_after_text), 'Buy milk \' gives '%'. No route_item_start remains in src, tests, or docs. Tips: '#' at an item start teaches ['.'], mid-line ['/'], and '@' at an item start teaches nothing. Gates at d467a4c4: cargo test capture_language+capture_complete 1247 passed; tests/cli capture:: 2371 passed; just docs-check passed (449 doc tests, search smoke); test_capture_token_coverage 2 passed; test_bench_capture OK. just lint fails only on bob-cli-tf's three collapsible_if sites (pre-existing, +1 recorded). Mac (58b5cfd5): the hash_item_start restore arm keys on bob's echoed alias.key (. or an older bob's \), (.,#) joins the fast-.. openers, the # opener defers Space/Esc/Ctrl+[ to the restore arm, route_item_start is kept for older bob, mounted docs and the compatibility table are accurate, and exact-SHA run 47139700828 is green. Glossary capture-alias, capture-panel, and capture strands were updated per memory_glossary; no decision record (memory_decision_record=no). Integration: post-start commits 93ffd7ad, d467a4c4, b817d49d, 8426786c, 1b566fd6, e8c5aa74, a9739ea0 and Mac 2cf367df do not touch Go To or the aliases; the dated perf-diary '\' Go To mentions are historical measurements; bench_capture still discovers '/' or '\' for grammar-42 bobs; t1.15 already re-pointed its snapshot probe to '/'. Nothing to integrate. Follow-ups: tk.1 #2 and #5 (close sz.2 and sz) are done, both closed superseded with every sz note triaged in their close notes; tk.1 #3 (complete-slash misses the 100 ms first-open budget, pre-existing) is a duplicate, +1 on bob-cli-tg; tk.1 #4 (collapsible_if clippy) is a duplicate, +1 on bob-cli-tf; tk.2 #2's lane-test flake was already recorded on bob-cli-t1.15 by tk.2. Epic notes #1-#3 (missing literal /<query> //<query> smoke cases) were fixed by 2cd09bff. No epic-symbol entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tk.1](bob-cli-tk.1.md) | bob-cli: Go To back on \`/\` and \`//\`, item-start \`.\` types \`#\`, close epic bob-cli-sz | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tk.2](bob-cli-tk.2.md) | Mac Capture: item-start \`.\` opens the type menu with its escapes | ✓ closed | medium | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tk: Return capture Go To to slash and make dot the item-start hash alias [closed]"]
    n1["bob-cli-tk.1: bob-cli: Go To back on `/` and `//`, item-start `.` types `#`, close epic bob-cli-sz [closed]"]
    n2["bob-cli-tk.2: Mac Capture: item-start `.` opens the type menu with its escapes [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tk.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.1/README.md) | [bob-cli-tk.1](bob-cli-tk.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tk.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tk.2.md) | [bob-cli-tk.2](bob-cli-tk.2.md) | 1 |
| [bbugyi200.athena.bob-cli-tk.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md) | [bob-cli-tk](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2cd09bf`](https://github.com/bobs-org/bob-cli/commit/2cd09bffc48ded14bdcef9a0a3e44195ce8c0846) | feat(capture)!: return Go To to slash and type # from an item-start dot | [bob-cli-tk.1](bob-cli-tk.1.md) | 2026-12-03 09:23:27 EST |
| bob-mac-capture | [`bob-mac-capture@58b5cfd`](https://github.com/bobs-org/bob-mac-capture/commit/58b5cfd5e3ede0fda4200cfd650e6e6840d34237) | feat(mac-capture)!: type # from an item-start dot | [bob-cli-tk.2](bob-cli-tk.2.md) | 2026-12-03 10:32:03 EST |
| bob-cli--plans | [`bob-cli--plans@7c8c036`](https://github.com/bobs-org/bob-cli--plans/commit/7c8c03685955b9dac0f48cc55cef9638b45421d6) | chore(plans): mark slash\_goto\_dot\_hash\_alias done after landing epic bob-cli-tk | [bob-cli-tk](README.md) | 2026-12-03 12:12:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1jf--code][1] | Confirm the active slash picker epic owns the capture token coverage failure | 1 |
| read-by | [agent:bob-cli-tk.land][2] | Need the parent link | 3 |
| read-by | [agent:research.68.cld][3] | Research: history and status of capture item-start alias epics | 1 |
| read-by | [agent:research.68.gem][4] | Understand why item-start . was moved to # and Go To returned to / | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jf.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.gem/README.md

<!-- sase:referenced-by:end -->
