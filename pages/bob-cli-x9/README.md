# Bead: bob-cli-x9 — Fix ten verified bug beads, one phase at a time

[Bead Pages](../README.md) / bob-cli-x9

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.land`
**Created:** 2026-12-12 10:11:58 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ten_bug_beads.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md

<!-- sase:links:end -->

## Description

Ten confirmed bug beads are fixed in order by one agent at a time. Each fix starts from a failing regression test, master CI and the daily release train are green again, and every bead is closed with evidence from the fix that resolved it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-x9.1](bob-cli-x9.1.md) | Turn master CI green again | ✓ closed | small | 2026-12-12 | 1 | 1 |
| [bob-cli-x9.10](bob-cli-x9.10.md) | Today tomatoes appear in Reading view | ✓ closed | medium | 2026-12-12 | 1 | 2 |
| [bob-cli-x9.2](bob-cli-x9.2.md) | Reconcile keeps authored notes under a cancelled task's link | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [bob-cli-x9.3](bob-cli-x9.3.md) | Period briefs read only the Rotten Log, newest entry first | ✓ closed | small | 2026-12-12 | 1 | 1 |
| [bob-cli-x9.4](bob-cli-x9.4.md) | A lone notebook route asks for its note instead of erroring | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [bob-cli-x9.5](bob-cli-x9.5.md) | Pickers open on child lines under task-list items | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [bob-cli-x9.6](bob-cli-x9.6.md) | One unreadable thread no longer blanks the Gmail list | ✓ closed | small | 2026-12-12 | 1 | 1 |
| [bob-cli-x9.7](bob-cli-x9.7.md) | Log Recall follows Bob's clock and cache rules | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [bob-cli-x9.8](bob-cli-x9.8.md) | Overwrite preserves the Markdown it rendered | ✓ closed | small | 2026-12-12 | 1 | 1 |
| [bob-cli-x9.9](bob-cli-x9.9.md) | Subscription suggestions match every payment | ✓ closed | medium | 2026-12-12 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x9: Fix ten verified bug beads, one phase at a time [in_progress]"]
    n1["bob-cli-x9.1: Turn master CI green again [closed]"]
    n2["bob-cli-x9.10: Today tomatoes appear in Reading view [closed]"]
    n3["bob-cli-x9.2: Reconcile keeps authored notes under a cancelled task's link [closed]"]
    n4["bob-cli-x9.3: Period briefs read only the Rotten Log, newest entry first [closed]"]
    n5["bob-cli-x9.4: A lone notebook route asks for its note instead of erroring [closed]"]
    n6["bob-cli-x9.5: Pickers open on child lines under task-list items [closed]"]
    n7["bob-cli-x9.6: One unreadable thread no longer blanks the Gmail list [closed]"]
    n8["bob-cli-x9.7: Log Recall follows Bob's clock and cache rules [closed]"]
    n9["bob-cli-x9.8: Overwrite preserves the Markdown it rendered [closed]"]
    n10["bob-cli-x9.9: Subscription suggestions match every payment [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.1/README.md) | [bob-cli-x9.1](bob-cli-x9.1.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.10/README.md) | [bob-cli-x9.10](bob-cli-x9.10.md) | 2 |
| [bbugyi200.athena.bob-cli-x9.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.2/README.md) | [bob-cli-x9.2](bob-cli-x9.2.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.3/README.md) | [bob-cli-x9.3](bob-cli-x9.3.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.4.md) | [bob-cli-x9.4](bob-cli-x9.4.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md) | [bob-cli-x9.5](bob-cli-x9.5.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.6/README.md) | [bob-cli-x9.6](bob-cli-x9.6.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.7/README.md) | [bob-cli-x9.7](bob-cli-x9.7.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.8/README.md) | [bob-cli-x9.8](bob-cli-x9.8.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.9/README.md) | [bob-cli-x9.9](bob-cli-x9.9.md) | 1 |
| [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.land/README.md) | [bob-cli-x9](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2e0f8ce`](https://github.com/bobs-org/bob-cli/commit/2e0f8cef3e3d1cb1b4b3f5c9236ca752a13d66f1) | test(books): expect the titled born ^prj line | [bob-cli-x9.1](bob-cli-x9.1.md) | 2026-12-12 10:49:20 EST |
| bob-cli | [`c137627`](https://github.com/bobs-org/bob-cli/commit/c137627bdd496ca0d8363116491c50d1fa3f9a65) | fix(reconcile): keep notes under a canceled task's Pomodoro link | [bob-cli-x9.2](bob-cli-x9.2.md) | 2026-12-12 11:26:13 EST |
| bob-cli | [`9a68035`](https://github.com/bobs-org/bob-cli/commit/9a68035d77861c19a384e2d39f55e204a61598a8) | fix(periods): read only the Rotten Log for kept tasks in briefs | [bob-cli-x9.3](bob-cli-x9.3.md) | 2026-12-12 12:02:53 EST |
| bob-cli | [`a3a3be0`](https://github.com/bobs-org/bob-cli/commit/a3a3be0911f282e64a5516cc58451cb1e6e9a296) | fix(capture): ask for the note on a lone notebook header | [bob-cli-x9.4](bob-cli-x9.4.md) | 2026-12-12 13:26:25 EST |
| bob-cli | [`46e6f9b`](https://github.com/bobs-org/bob-cli/commit/46e6f9bfb300fc7c08281a51eee4b026d92c82f5) | fix(capture): open pickers on child lines under task-list items | [bob-cli-x9.5](bob-cli-x9.5.md) | 2026-12-12 15:06:34 EST |
| bob-cli | [`bb2cbef`](https://github.com/bobs-org/bob-cli/commit/bb2cbef65c6fb271e33b242e5720b4b16b2d0284) | fix(gmail): keep healthy rows when one thread cannot be read | [bob-cli-x9.6](bob-cli-x9.6.md) | 2026-12-12 15:35:31 EST |
| bob-cli | [`8633a80`](https://github.com/bobs-org/bob-cli/commit/8633a80566052ba8cdb51679332d36e1008455b4) | fix(logs): follow Bob's clock and cache rules in Log Recall | [bob-cli-x9.7](bob-cli-x9.7.md) | 2026-12-12 17:38:13 EST |
| bob-cli | [`b2439dd`](https://github.com/bobs-org/bob-cli/commit/b2439dd3ec98349f671b8834b0eac973b94d550f) | fix(ref): save the Markdown a snapshot overwrite rendered | [bob-cli-x9.8](bob-cli-x9.8.md) | 2026-12-12 18:05:58 EST |
| bob-cli | [`7b47613`](https://github.com/bobs-org/bob-cli/commit/7b4761352ea29558e88d76e9bdd33989b522acc7) | fix(bank): suggest match text that survives payment codes | [bob-cli-x9.9](bob-cli-x9.9.md) | 2026-12-12 19:38:34 EST |
| bob-cli | [`e697024`](https://github.com/bobs-org/bob-cli/commit/e697024aa65ba8f33c4d0900a2e058eb8508bf9e) | docs(today-marks): document Reading-view Tasks replacement refresh | [bob-cli-x9.10](bob-cli-x9.10.md) | 2026-12-12 19:57:04 EST |
| bob-plugins | [`bob-plugins@2366b3b`](https://github.com/bobs-org/bob-plugins/commit/2366b3bb518279063a28dec8ff5476f704d8591d) | fix(today-marks): repaint Reading tomatoes after Tasks replaces rows | [bob-cli-x9.10](bob-cli-x9.10.md) | 2026-12-12 19:57:38 EST |
