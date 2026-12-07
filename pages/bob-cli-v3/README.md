# Bead: bob-cli-v3 — Empty gap bullets: track every noteworthy gap in ## Gaps

[Bead Pages](../README.md) / bob-cli-v3

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.land`
**Created:** 2026-12-06 13:55:53 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/empty_gap_bullets.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md

<!-- sase:links:end -->

## Description

Every settled gap of at least gaps.note_prompt minutes on today's daily note has a row in ## Gaps — an authored Gap Note or a Bob-owned empty gap bullet `- **HHMM**` that Bob keeps true to the ledger, flags quietly as "needs a note", and that Bryan turns into a Gap Note in place from the card, the CLI, Ctrl+Enter, Alt+G, or by typing.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-v3.1](bob-cli-v3.1.md) | bob-cli empty row kind, read-time join, JSON, and list/check | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.2](bob-cli-v3.2.md) | bob-cli bullet sync planner, gaps.track\_empty, and bob gaps sync | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.3](bob-cli-v3.3.md) | bob-cli capture, reconcile, and gcal sync hooks | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v3.4](bob-cli-v3.4.md) | bob-plugins empty-row paint, flag layers, and ghost dedup | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-v3.5](bob-cli-v3.5.md) | bob-plugins Ctrl+Enter claim, Alt+G gap picker, and card fixes | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-v3.6](bob-cli-v3.6.md) | Bob Mac Capture needs-note count on the idle ribbon | ✓ closed | small | 2026-12-06 | 1 | 0 |
| [bob-cli-v3.7](bob-cli-v3.7.md) | Launch-week backfill and memory records | ✓ closed | small | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v3: Empty gap bullets: track every noteworthy gap in ## Gaps [in_progress]"]
    n1["bob-cli-v3.1: bob-cli empty row kind, read-time join, JSON, and list/check [closed]"]
    n2["bob-cli-v3.2: bob-cli bullet sync planner, gaps.track_empty, and bob gaps sync [closed]"]
    n3["bob-cli-v3.3: bob-cli capture, reconcile, and gcal sync hooks [closed]"]
    n4["bob-cli-v3.4: bob-plugins empty-row paint, flag layers, and ghost dedup [closed]"]
    n5["bob-cli-v3.5: bob-plugins Ctrl+Enter claim, Alt+G gap picker, and card fixes [closed]"]
    n6["bob-cli-v3.6: Bob Mac Capture needs-note count on the idle ribbon [closed]"]
    n7["bob-cli-v3.7: Launch-week backfill and memory records [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n3
    n3 -.-> n7
    n4 -.-> n5
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.1/README.md) | [bob-cli-v3.1](bob-cli-v3.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.2/README.md) | [bob-cli-v3.2](bob-cli-v3.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.3/README.md) | [bob-cli-v3.3](bob-cli-v3.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.4/README.md) | [bob-cli-v3.4](bob-cli-v3.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-v3.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.5/README.md) | [bob-cli-v3.5](bob-cli-v3.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-v3.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-v3.6.md) | [bob-cli-v3.6](bob-cli-v3.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-v3.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.7/README.md) | [bob-cli-v3.7](bob-cli-v3.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-v3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.land/README.md) | [bob-cli-v3](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`34b936c`](https://github.com/bobs-org/bob-cli/commit/34b936ca66d9f3674b9f9f787b8b410ee0802e7c) | feat(gap-notes): handle empty gap rows end to end | [bob-cli-v3.1](bob-cli-v3.1.md) | 2026-12-06 16:04:06 EST |
| bob-cli | [`ca29d5f`](https://github.com/bobs-org/bob-cli/commit/ca29d5f030127953aab34cc72fa7f9bd2b7106d7) | feat(gap-notes): add empty-bullet planner and bob gaps sync | [bob-cli-v3.2](bob-cli-v3.2.md) | 2026-12-06 17:33:25 EST |
| bob-cli | [`93fc009`](https://github.com/bobs-org/bob-cli/commit/93fc009ed220f8ae021e9301198313d313177ac0) | feat(gaps): hook empty-bullet planner into capture, reconcile, and gcal | [bob-cli-v3.3](bob-cli-v3.3.md) | 2026-12-06 18:55:49 EST |
| bob-cli | [`d2c2d05`](https://github.com/bobs-org/bob-cli/commit/d2c2d05368fbabab75e1b1106472d1d0d4f40b38) | docs(gaps): backfill launch week and record empty bullets | [bob-cli-v3.7](bob-cli-v3.7.md) | 2026-12-06 19:28:49 EST |
