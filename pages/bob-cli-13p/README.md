# Bead: bob-cli-13p — Show and guard unfinished TODOs in Bob tasks

[Bead Pages](../README.md) / bob-cli-13p

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.land`
**Created:** 2026-12-22 16:25:54 EST · **Closed:** 2026-12-23 06:40:08 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_todos_2.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md

<!-- sase:links:end -->

## Description

A task that still has TODOs looks unfinished wherever Bryan sees it, every link to it says how many TODOs it has, and Bob asks before it adds the agent tag to it.

## Notes

[2026-12-23T09:30:17Z · bob-cli-13p.land] LANDING REVIEW (bob-cli-13p.land). All 11 phases are closed and their commits do what the notes say, except for the four gaps below. No child has a NO COMMIT note. `sase bead epic-symbols` lists nothing.

Checked: CI on b3e11428b passes unit, cli, integration, package and scripts. Lint fails there only on an unused `Neighbors` import from d9e410f80 (epic bob-cli-13q.1, noted on that bead). bob-plugins at a9692fd8: 14074 of 14084 unit tests pass; the one failure is the cargo timeout tracked by bob-cli-10f; validate passes. The Rust and JavaScript fixture copies are identical. bob-mac-capture 35aa318b passed CI. sase-bob CI was red before this epic: the same 71 failing test names appear before and after 54fe24c (tracked by bob-cli-11a, 11q, 126, 127).

STILL EPIC WORK, going into the closing tale:
1. `bob bank flag` can create or retitle an #agent task with TODOs without asking, and lacks the signed-agent refusal (13p.7 note 1).
2. `sase bob claim` never tells the agent about the task's TODOs (13p.10 note 2).
3. The acceptance end-to-end test exists only as an attachment (13p.11 note 2).
4. `bob conflicts`, which landed during the epic, warns that restoring a task asks an agent to do it, but not that the task has TODOs.

FOLLOW-UPS FILED: bob-cli-146 (13p.2 note 1), 147 (13p.2 note 2), 148 (13p.3 note 1), 149 (13p.4 note 2), 142 (13p.6 note 3), 143 (13p.6 note 4), 144 (13p.9 note 2), 145 (13p.8 notes 1 and 2; the two unused cycler methods are part of the same fix).
CORROBORATED INSTEAD OF FILED: bob-cli-gi (13p.5 note 1), 10f and 141 (13p.5 note 2), 36 (13p.11 note 3), 12q (13p.7 note 2), 11a (13p.10 note 1), gz (13p.3 note 2), w5 (13p.5, 13p.6, 13p.7), vi (13p.7 note 3), pg (13p.4 note 1, 13p.5, 13p.6).
DECLINED: 13p.6 note 2 (configuration.md over its word cap). Phase 11 reports `just docs-check` passing, so nothing is left to fix. The closing tale runs docs-check again.

[2026-12-23T11:40:08Z · bob-cli-13p.land--code] Landed the four gaps from the landing review, per plan:202612/task_todos_landing.md.

What changed:
1. `just check` passes again. Upstream c96707448 removed the unused `Neighbors` re-export first.
2. `bob bank flag` asks before it arms a task that has TODOs (`-A, --agent-todos DIGEST`; breaking), and refuses a signed agent first with exit 2. The Bank Flag Card asks through the shared TODO card, and declining keeps it open (bob-ledger-tools 1.201.0).
3. `sase bob claim` gives the bead's owner the TODO count in its delivery instructions, exactly once.
4. `bob conflicts` warnings say how many TODOs there are, also on held changes that can be retried.
5. The acceptance test is bob-plugins `scripts/obsidian-agent-todos-e2e.cjs`, with a new Bank Flag Card case.

Checks, on trees merged with upstream:
- bob-cli: `just check` passes (17729 tests) and `just docs-check` passes.
- bob-plugins: build, validate, docs:check pass. 14152 unit tests pass, plus the cargo-backed fixture file (bob-cli-10f) run alone, 17 of 17. test:perf passes 62 of 62. It last ran before the final merge, which touched only bob-conflicts and docs. One timing test failed once under load and passed alone.
- sase-bob: `sase tool run check` still exits 1 on its older failures. Against a source build of sase, the same 52 failed and 44 errored test names as on an unmodified 0f256d0, and 11 more tests pass.
- e2e on athena in a scratch vault, with the final bob and plugins: 16 of 16 cases pass.
- `bob plugins sync` on apollo went through without -F.

Not run: `just check-full` (excluded by the plan), and sase-bob's real-bob `just e2e`. The new held-change warning text has no test of its own. The commits are made after this close.

The follow-up triage is in this epic's landing review note.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-13p.1](bob-cli-13p.1.md) | Find and count a task's TODOs in bob | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.10](bob-cli-13p.10.md) | Tell the agent about TODOs that were left in | ✓ closed | small | 2026-12-22 | 1 | 0 |
| [bob-cli-13p.11](bob-cli-13p.11.md) | Prove the whole flow and publish the guide | ✓ closed | medium | 2026-12-22 | 1 | 2 |
| [bob-cli-13p.2](bob-cli-13p.2.md) | Ask before capture arms a task with TODOs | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.3](bob-cli-13p.3.md) | Guard splits and explicit reopens in bob | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.4](bob-cli-13p.4.md) | Highlight TODOs and count them on the task line | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.5](bob-cli-13p.5.md) | Show the TODO count on every task link | ✓ closed | medium | 2026-12-22 | 1 | 2 |
| [bob-cli-13p.6](bob-cli-13p.6.md) | Ask before Obsidian arms a task with TODOs | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.7](bob-cli-13p.7.md) | Warn when Obsidian turns tagged text into a task | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.8](bob-cli-13p.8.md) | Warn on explicit Obsidian reopens | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13p.9](bob-cli-13p.9.md) | Ask before Mac Capture arms a task with TODOs | ✓ closed | medium | 2026-12-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13p: Show and guard unfinished TODOs in Bob tasks [closed]"]
    n1["bob-cli-13p.1: Find and count a task's TODOs in bob [closed]"]
    n2["bob-cli-13p.10: Tell the agent about TODOs that were left in [closed]"]
    n3["bob-cli-13p.11: Prove the whole flow and publish the guide [closed]"]
    n4["bob-cli-13p.2: Ask before capture arms a task with TODOs [closed]"]
    n5["bob-cli-13p.3: Guard splits and explicit reopens in bob [closed]"]
    n6["bob-cli-13p.4: Highlight TODOs and count them on the task line [closed]"]
    n7["bob-cli-13p.5: Show the TODO count on every task link [closed]"]
    n8["bob-cli-13p.6: Ask before Obsidian arms a task with TODOs [closed]"]
    n9["bob-cli-13p.7: Warn when Obsidian turns tagged text into a task [closed]"]
    n10["bob-cli-13p.8: Warn on explicit Obsidian reopens [closed]"]
    n11["bob-cli-13p.9: Ask before Mac Capture arms a task with TODOs [closed]"]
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
    n0 --> n11
    n1 -.-> n2
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n3
    n4 -.-> n5
    n4 -.-> n8
    n4 -.-> n11
    n5 -.-> n10
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n10
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n3
    n11 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.1/README.md) | [bob-cli-13p.1](bob-cli-13p.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.10/README.md) | [bob-cli-13p.10](bob-cli-13p.10.md) | 0 |
| [bbugyi200.apollo.bob-cli-13p.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md) | [bob-cli-13p.11](bob-cli-13p.11.md) | 2 |
| [bbugyi200.apollo.bob-cli-13p.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.2/README.md) | [bob-cli-13p.2](bob-cli-13p.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.3/README.md) | [bob-cli-13p.3](bob-cli-13p.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.4/README.md) | [bob-cli-13p.4](bob-cli-13p.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.5/README.md) | [bob-cli-13p.5](bob-cli-13p.5.md) | 2 |
| [bbugyi200.apollo.bob-cli-13p.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md) | [bob-cli-13p.6](bob-cli-13p.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.7/README.md) | [bob-cli-13p.7](bob-cli-13p.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md) | [bob-cli-13p.8](bob-cli-13p.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13p.9.md) | [bob-cli-13p.9](bob-cli-13p.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13p.land.md) | [bob-cli-13p](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d28bf06`](https://github.com/bobs-org/bob-cli/commit/d28bf06f25c0870e2f17e8e66db9a29f4df75b07) | feat(agents): count a task's unfinished TODOs in requests | [bob-cli-13p.1](bob-cli-13p.1.md) | 2026-12-22 17:56:58 EST |
| bob-plugins | [`bob-plugins@0561a9c`](https://github.com/bobs-org/bob-plugins/commit/0561a9c960cfa95600bb4a48fc194fafc7930716) | feat(bob-ledger-tools): highlight task TODOs and count them on the task line | [bob-cli-13p.4](bob-cli-13p.4.md) | 2026-12-22 19:17:41 EST |
| bob-cli | [`a60a625`](https://github.com/bobs-org/bob-cli/commit/a60a625724a5c4e5f8f862e9d8ba2c2ae7d93cdf) | docs(task-links): define the TODO pill that follows a task link | [bob-cli-13p.5](bob-cli-13p.5.md) | 2026-12-22 21:37:52 EST |
| bob-plugins | [`bob-plugins@994abc4`](https://github.com/bobs-org/bob-plugins/commit/994abc4dc1f59220e5393d4c86b1fcf6e4d22937) | feat(ledger-tools): show the TODO count on every link to a task | [bob-cli-13p.5](bob-cli-13p.5.md) | 2026-12-22 21:38:44 EST |
| bob-cli | [`2633133`](https://github.com/bobs-org/bob-cli/commit/2633133b0a24b504ae54157dc3beef7778f82fd6) | feat(capture)!: ask before arming a task that has TODOs | [bob-cli-13p.2](bob-cli-13p.2.md) | 2026-12-22 21:45:58 EST |
| bob-plugins | [`bob-plugins@8d758df`](https://github.com/bobs-org/bob-plugins/commit/8d758df88817dfd327b4ce52857148f5243aaddc) | feat(task-card): ask before arming a task that has TODOs | [bob-cli-13p.6](bob-cli-13p.6.md) | 2026-12-22 23:55:47 EST |
| bob-mac-capture | [`bob-mac-capture@35aa318`](https://github.com/bobs-org/bob-mac-capture/commit/35aa318b2c53bfbea8f9ff767dcc75a771c1fca5) | feat(capture): ask before arming a task that has TODOs | [bob-cli-13p.9](bob-cli-13p.9.md) | 2026-12-23 01:04:15 EST |
| bob-plugins | [`bob-plugins@8fee66d`](https://github.com/bobs-org/bob-plugins/commit/8fee66db87c983b6cb5224b9b3ab07c9e725b683) | feat(tasks): ask before tagged text becomes a live agent task | [bob-cli-13p.7](bob-cli-13p.7.md) | 2026-12-23 01:20:43 EST |
| bob-cli | [`f5a6132`](https://github.com/bobs-org/bob-cli/commit/f5a61323080c44c2c070e60004de4eb17db76a26) | feat(tasks)!: ask before a split or reopen arms a task that has TODOs | [bob-cli-13p.3](bob-cli-13p.3.md) | 2026-12-23 01:57:03 EST |
| bob-plugins | [`bob-plugins@80edc3b`](https://github.com/bobs-org/bob-plugins/commit/80edc3bb1c559cff2dcbb343cec856a92ef57112) | feat(tasks): ask before reopening an agent task with TODOs | [bob-cli-13p.8](bob-cli-13p.8.md) | 2026-12-23 02:59:15 EST |
| bob-cli | [`b3e1142`](https://github.com/bobs-org/bob-cli/commit/b3e11428b8daad6c177aa4023489b5d746f205b9) | docs(tasks): show how to finish a task before handing it to an agent | [bob-cli-13p.11](bob-cli-13p.11.md) | 2026-12-23 04:06:20 EST |
| bob-plugins | [`bob-plugins@a9692fd`](https://github.com/bobs-org/bob-plugins/commit/a9692fd8fe5053db12bad69fab2e4634b5c9a234) | fix(tasks): ask before reopening a cancelled agent project with TODOs | [bob-cli-13p.11](bob-cli-13p.11.md) | 2026-12-23 04:07:03 EST |
| bob-cli | [`2152ba1`](https://github.com/bobs-org/bob-cli/commit/2152ba17456fd284d10ee1f629d32815710e5cf8) | feat(bank)!: ask before a flag arms an agent task with TODOs | [bob-cli-13p](README.md) | 2026-12-23 06:41:37 EST |
| bob-plugins | [`bob-plugins@f43c487`](https://github.com/bobs-org/bob-plugins/commit/f43c487ba4b66e446bde39ce0c2c4edab02d278d) | feat(bank): ask on the Bank Flag Card before arming a task with TODOs | [bob-cli-13p](README.md) | 2026-12-23 06:42:36 EST |
| bob-cli--plans | [`bob-cli--plans@b2c861c`](https://github.com/bobs-org/bob-cli--plans/commit/b2c861c40e36848ce4570b4dcc32c69a2f52d8e0) | docs(plans): mark the task TODO epic done | [bob-cli-13p](README.md) | 2026-12-23 06:44:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need epic context, decisions and notes from sibling phases | 1 |
| read-by | [agent:bob-cli-13p.2][2] | Epic context for phase 2 | 1 |
| read-by | [agent:bob-cli-13p.3][3] | Epic context and sibling notes | 1 |
| read-by | [agent:bob-cli-13p.4][4] | Epic notes | 1 |
| read-by | [agent:bob-cli-13p.5][5] | Need epic context and notes | 2 |
| read-by | [agent:bob-cli-13p.6][6] | Need epic notes and sibling phases | 1 |
| read-by | [agent:bob-cli-13p.8][7] | Need epic notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.5/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.8/README.md

<!-- sase:referenced-by:end -->
