# Bead: bob-cli-1bq.1.9 — Labels, pickers, and a tolerant settings reader

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.9` · **Size:** medium
**Created:** 2026-12-31 13:25:47 EST · **Closed:** 2027-01-01 06:12:25 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

plugin_labels: in bob-plugins, show owner › ideas in walk chips and pickers, read owner settings, and accept a settings report with or without the new idea_note row.

## Notes

[2027-01-01T11:11:48Z · bob-cli-1bq.1.9] PROPOSED FOLLOW-UP: Flaky bob-plugins test under load — "a pane that opens before the vault write takes the edit itself" (scripts/test-task-status-cycler-today-links.cjs). Run 12 at a time it fails 23/120 on a clean export of ad97b492 and 19/120 with this phase; alone it passes. Its fake pane write uses a real 5 ms setTimeout that races the gesture.

[2027-01-01T11:11:57Z · bob-cli-1bq.1.9] PROPOSED FOLLOW-UP: bob-plugins unit failures that predate this phase (phase bob-cli-1bq.1.6 noted them too) — "scope helpers: empty copy, key label, close badges, done/ paths" and "closed rows wear close badges and Archived, and stay full contrast" fail the same on a clean export of ad97b492; "the fallback fixture matches bob-cli output for the three-reserved config" hits its 300 s limit on the cargo command it runs.

[2027-01-01T11:12:04Z · bob-cli-1bq.1.9] PROPOSED FOLLOW-UP: Ledger Tools "↗ note" chips still name the real note — chips on dependency, BLOCKS and relation lines show sase_ideas, not "sase › ideas". The phase named walk chips, task search and link pickers only; ideaNoteLabel is already in that plugin if the chips should match.

[2027-01-01T11:12:25Z · bob-cli-1bq.1.9] Lane and Today walk toasts, the (( picker, and the Depends on, Blocks and link pickers call an idea note 'sase › ideas', and its pair's tasks rank right after this note's. task_refresh and the question close guard's task_type come from the owner. idea_note is a known note type. The settings reader takes agent_instructions and idea_note rows in any subset, in order; tested on captured output of the installed bob and with the new row added. npm run validate and docs:check pass (docs gate run against this bob-cli checkout). Unit suite: 15996 pass, 4 fail. Two of the four fail the same on a clean export, one is a flake that fails as often there, and one is a 300 s cargo time limit that was not reproduced on the clean export. Perf suite: 73 pass, 2 fail on timing while the machine was busy; that file then passed 14/14 twice on both trees. bob plugins sync deployed the four plugins with no refusal. Not tried in a live Obsidian.

## Dependencies

- **Blocks:** [bob-cli-1bq.1.11](bob-cli-1bq.1.11.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.12](bob-cli-1bq.1.12.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.13](bob-cli-1bq.1.13.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.6](bob-cli-1bq.1.6.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.9/README.md) | [bob-cli-1bq.1.9](bob-cli-1bq.1.9.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9ad2b73`](https://github.com/bobs-org/bob-cli/commit/9ad2b73933a6dbcca4b9f1d5264586913c9ef406) | docs(idea-notes): say how the plugins label parked tasks | [bob-cli-1bq.1.9](bob-cli-1bq.1.9.md) | 2027-01-01 06:13:49 EST |
| bob-plugins | [`bob-plugins@d5729b6`](https://github.com/bobs-org/bob-plugins/commit/d5729b692bf0f35b327c2a544aa8a6db156d935c) | feat(idea-notes): label parked tasks as their owner's ideas | [bob-cli-1bq.1.9](bob-cli-1bq.1.9.md) | 2027-01-01 06:14:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.12][1] | See what labels phase landed for card to build on | 2 |
| read-by | [agent:bob-cli-1bq.1.14][2] | See sibling phase notes before drilling | 2 |
| read-by | [agent:bob-cli-1bq.1.8][3] | What label text did the plugins phase choose | 1 |
| read-by | [agent:bob-cli-1bq.1.9][4] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-1bq.1.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.9/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
