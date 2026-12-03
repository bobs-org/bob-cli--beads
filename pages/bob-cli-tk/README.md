# Bead: bob-cli-tk — Return capture Go To to slash and make dot the item-start hash alias

[Bead Pages](../README.md) / bob-cli-tk

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jd](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jd.md) · **Assignee:** `bob-cli-tk.land`
**Created:** 2026-12-03 06:42:52 EST
**Plan:** [202612/slash\_goto\_dot\_hash\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/slash_goto_dot_hash_alias.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md

<!-- sase:links:end -->

## Description

A whole-draft `/` opens Go To Tasks and `//` opens Go To Notes again, a `.` at an empty item start types `#` and opens the task-type menu instead of `@`, Bob Mac Capture gives that alias its usual escapes, and the superseded backslash Go To epic bob-cli-sz is closed with its follow-ups triaged.

## Notes

[2026-12-03T11:53:31Z · bob-cli-t6.8.1.land] DISCOVERED ISSUE: plugin npm run docs:check, using bob-cli 9a592c469 and bob-plugins b3d5b357 plus this landing's nav edit, ran the full bob-docs gate and found test_every_capture_token_has_a_literal_query_at_its_heading fails: the #slash-picker and #double-slash-picker search-smoke cases still use the old backslash spellings, leaving '\<query>' and '\\<query>' without literal queries at those anchors (1 failed, 449 passed). This independently reproduces the missing /<query> and //<query> examples already recorded in this epic plan's #5/#7 triage; phase bob-cli-tk.1 owns restoring those examples and smoke cases. The failure is unrelated to the Areas landing.

[2026-12-03T13:46:51Z · 1jf--code] DISCOVERED ISSUE: Reproduced just docs-check and the focused test node on bob-cli HEAD 1b566fd65944fc8fcb46f2116ebc337c38e04ccd. The deterministic failure is the #slash-picker and #double-slash-picker rows: /query and //query lack literal search-smoke queries. This is the same recurrence recorded in the epic plan and belongs to bob-cli-tk.1; the approved gap-notes contract addition did not touch capture docs or search_smoke.yml.

[2026-12-03T14:02:37Z · bob-cli-t1.15.land] DISCOVERED ISSUE: bob-cli-t1.15 landing corroborates t1.15.3 #4: focused docs token-coverage test fails on 8426786c for backslash spellings at slash-picker and double-slash-picker (1 failed, 1 passed). Corroborated bob-cli-fo. Also review completion snapshot Go To probes when restoring slash: bob-mac-capture 22e0d5e2 CapturePanelModel.swift probes (.taskGoto, "/", 0), while current bob-cli still documents backslash; t1.15 remaining-work tale will verify the probe against the then-current bob grammar rather than perpetuate mismatched fixtures.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tk.1](bob-cli-tk.1.md) | bob-cli: Go To back on \`/\` and \`//\`, item-start \`.\` types \`#\`, close epic bob-cli-sz | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tk.2](bob-cli-tk.2.md) | Mac Capture: item-start \`.\` opens the type menu with its escapes | ◐ in_progress | medium | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tk: Return capture Go To to slash and make dot the item-start hash alias [in_progress]"]
    n1["bob-cli-tk.1: bob-cli: Go To back on `/` and `//`, item-start `.` types `#`, close epic bob-cli-sz [closed]"]
    n2["bob-cli-tk.2: Mac Capture: item-start `.` opens the type menu with its escapes [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tk.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.1/README.md) | [bob-cli-tk.1](bob-cli-tk.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tk.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tk.2.md) | [bob-cli-tk.2](bob-cli-tk.2.md) | 1 |
| [bbugyi200.athena.bob-cli-tk.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md) | [bob-cli-tk](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2cd09bf`](https://github.com/bobs-org/bob-cli/commit/2cd09bffc48ded14bdcef9a0a3e44195ce8c0846) | feat(capture)!: return Go To to slash and type # from an item-start dot | [bob-cli-tk.1](bob-cli-tk.1.md) | 2026-12-03 09:23:27 EST |
| bob-mac-capture | [`bob-mac-capture@58b5cfd`](https://github.com/bobs-org/bob-mac-capture/commit/58b5cfd5e3ede0fda4200cfd650e6e6840d34237) | feat(mac-capture)!: type # from an item-start dot | [bob-cli-tk.2](bob-cli-tk.2.md) | 2026-12-03 10:32:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1jf--code][1] | Confirm the active slash picker epic owns the capture token coverage failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jf.md

<!-- sase:referenced-by:end -->
