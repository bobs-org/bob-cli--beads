# Bead: bob-cli-1aq.1.2 — Bead search in every Obsidian task picker

[Bead Pages](../README.md) / [bob-cli-1aq.1](bob-cli-1aq.1.md) / bob-cli-1aq.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.md) · **Assignee:** `bob-cli-1aq.1.2` · **Size:** medium
**Created:** 2026-12-30 01:12:41 EST · **Closed:** 2026-12-30 09:14:02 EST
**Plan:** [202612/bead\_task\_search.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bead_task_search.md)

## Description

obsidian: give block-id-prompt and bob-navigation-hotkeys one shared agent ID index and ranker, use it in all ten task searches, and show the matched ID.

## Notes

[2026-12-30T14:13:45Z · bob-cli-1aq.1.2] PROPOSED FOLLOW-UP: merge offers cannot be found by agent ID — offers built in bob-navigation-hotkeys src/429a-relation-merge-commit.js carry neither blockId nor rawLine, so the successor picker has only their title to search. All rows there are the one merge target, so impact is small.

[2026-12-30T14:13:53Z · bob-cli-1aq.1.2] PROPOSED FOLLOW-UP: already tracked, no new bead needed — scripts/test-ledger-tools-task-tags.cjs:180 in bob-plugins is red without this phase: cargo run timed out at 300 s here (bob-cli-10f), and the installed bob shows the fixture still has the old #agent description (bob-cli-18x, from d536b97c1).

[2026-12-30T14:14:02Z · bob-cli-1aq.1.2] All ten Obsidian task searches in bob-plugins find a task by its agent ID and show the matched ID (block-id-prompt 1.51.0, bob-navigation-hotkeys 2.154.0). Verified: every bob vector passes in both plugins; a table test covers all ten searches with a 400-char title, logged runs, open and closed notes, Closed counts and mid-query agent note changes. Unit suite: 0 failures except test-ledger-tools-task-tags.cjs:180, a known fixture/cargo problem (bob-cli-18x, bob-cli-10f). docs:check and validate pass. Perf under host load: api.taskLinks is on par with base and passes on rerun; synthetic editor updates stays over budget on this host and also fails on the clean base. Rows rendered with the real CSS in light, dark and 340 px in headless Chromium, not in Obsidian itself. bob plugins sync ran. The deployed bundles over a read-only copy of the real vault return sase#^q-queue-4x-cap first for sase-281 in (( and Links to.

## Dependencies

- **Depends on:** [bob-cli-1aq.1.1](bob-cli-1aq.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1aq.1.4](bob-cli-1aq.1.4.md) ◐ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1aq.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.2/README.md) | [bob-cli-1aq.1.2](bob-cli-1aq.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@441694a`](https://github.com/bobs-org/bob-plugins/commit/441694a101f79870c86cbe7094faa9f837ff1110) | feat(pickers): find a task by its agent or bead in every task search | [bob-cli-1aq.1.2](bob-cli-1aq.1.2.md) | 2026-12-30 09:14:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1aq.1.2][1] | Check for changes and notes before closing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.2/README.md

<!-- sase:referenced-by:end -->
