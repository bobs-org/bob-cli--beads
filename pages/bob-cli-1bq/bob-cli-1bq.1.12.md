# Bead: bob-cli-1bq.1.12 — The card row and the idea note's own card

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.12` · **Size:** medium
**Created:** 2026-12-31 13:25:48 EST · **Closed:** 2027-01-01 09:53:33 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

card: in bob-plugins, add the Ideas row with P1 to P4 counts to Area and Project Cards, and a small card for the idea note.

## Notes

[2027-01-01T14:53:33Z · bob-cli-1bq.1.12] Built the Ideas row on Area and Project Cards and the idea note's own small card in bob-plugins Ledger Tools, mounted by the existing home card host as kind idea_note. Synced to the vault. Verified in real Obsidian with the Tasks plugin on a synthetic vault (npm run test:e2e:ideas-row): light and dark, narrow and wide, four, one and no levels, no owner; clicks land on P3 and Due today; the row folds away fully; counts follow an edit to the idea note; only the link shows until Tasks has loaded; repainting starts no bob and writes nothing. 'due' means status [ ], scheduled today, no fresh stamp for today; the drill phase can compare that with bob. Docs gate passes for both repos. Unit suite: only the three failures already in the follow-up on bob-cli-1bq.1.9 remain; the two quick ones reproduce on the clean base, and the third is the 300 s cargo limit. Perf: budget failures under load passed twice when rerun quieter; the clean base failed one of two such runs. Not checked: the real sase notes, since no live idea note exists yet.

## Dependencies

- **Blocks:** [bob-cli-1bq.1.14](bob-cli-1bq.1.14.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.9](bob-cli-1bq.1.9.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.12/README.md) | [bob-cli-1bq.1.12](bob-cli-1bq.1.12.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5f7ead6`](https://github.com/bobs-org/bob-cli/commit/5f7ead6016669bc13f4e87eeef48f70b604a58c5) | docs(idea-notes): describe the Ideas row and the idea note's card | [bob-cli-1bq.1.12](bob-cli-1bq.1.12.md) | 2027-01-01 10:38:16 EST |
| bob-plugins | [`bob-plugins@3ca3b66`](https://github.com/bobs-org/bob-plugins/commit/3ca3b662d0a0a68cb12b59e6abb7b81d5185b4b0) | feat(ledger-tools): show parked tasks on area, project, and idea note cards | [bob-cli-1bq.1.12](bob-cli-1bq.1.12.md) | 2027-01-01 10:40:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.12][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-1bq.1.14][2] | See sibling phase notes before drilling | 1 |
| read-by | [agent:bob-cli-1bq.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
