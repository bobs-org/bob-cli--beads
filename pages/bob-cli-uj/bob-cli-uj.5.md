# Bead: bob-cli-uj.5 — Outline order: record walk and \`\[!records\]\` index follow the tree

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.5` · **Size:** medium
**Created:** 2026-12-05 07:53:57 EST · **Closed:** 2026-12-05 11:54:56 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

outline_order: make `walk_by` group records in outline pre-order, and make `index_group_by` render a nested `[!records]` index (inclusive heading counts, own records before child groups, empty subtrees omitted). Held outlines fall back to today's flat declared order. Track members and `bob records show` group stops follow the new order.

## Notes

[2026-12-05T16:54:39Z · bob-cli-uj.5--4] PROPOSED FOLLOW-UP: Fix the existing Pandoc callout conversion so it does not pass the unsupported alerts extension to commonmark_x. The 2026-12-05 full check (monitor 820qp7zwdd6v) had 23 bob-obsidian library failures and one CLI failure; every failure reported “The extension alerts is not supported for commonmark_x”. The same error was reproduced on the clean parent revision before this phase work, so it is outside this phase scope. The track_members_follow_outline_preorder_walk test passed.

[2026-12-05T16:54:56Z · bob-cli-uj.5--4] Verified in just check monitor 820qp7zwdd6v: track_members_follow_outline_preorder_walk passed, and the updated album report capability assertions no longer fail. The only remaining failures were 23 library tests and one CLI test, all reporting the unsupported Pandoc alerts extension for commonmark_x, which had already reproduced on the clean parent revision. epic-symbols reported no entries. Closed this phase only.

## Dependencies

- **Depends on:** [bob-cli-uj.1](bob-cli-uj.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.10](bob-cli-uj.10.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.6](bob-cli-uj.6.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.5.md) | [bob-cli-uj.5](bob-cli-uj.5.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3bc5da9`](https://github.com/bobs-org/bob-cli/commit/3bc5da90dfa76903b0dc73541b7cb65a861bef2d) | feat(albums): order walk and index by choice outline | [bob-cli-uj.5](bob-cli-uj.5.md) | 2026-12-05 10:15:13 EST |
| bob-cli | [`7bd5bee`](https://github.com/bobs-org/bob-cli/commit/7bd5bee9d29e7314be4dd78bcc316eb90d084ac9) | test(albums): fix outline-order membership assertion | [bob-cli-uj.5](bob-cli-uj.5.md) | 2026-12-05 10:55:17 EST |
| bob-cli | [`c0a0c24`](https://github.com/bobs-org/bob-cli/commit/c0a0c24dbfd7ccd112b9f9cd26b7f7abc5b4b436) | fix(albums): pass declaration to track projection test | [bob-cli-uj.5](bob-cli-uj.5.md) | 2026-12-05 11:11:10 EST |
| bob-cli | [`8e2e3e3`](https://github.com/bobs-org/bob-cli/commit/8e2e3e3c1004d9f31866d831eccfbc4ffabf325b) | test(albums): update report capability expectations | [bob-cli-uj.5](bob-cli-uj.5.md) | 2026-12-05 11:33:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.5--1][1] | Need the phase scope and design file, and to determine how to handle the completed repository check | 1 |
| read-by | [agent:bob-cli-uj.5--3][1] | Review assigned phase scope, notes, parent relationship, and completion criteria before documenting verification and closing this phase only. | 1 |
| read-by | [agent:bob-cli-uj.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md

<!-- sase:referenced-by:end -->
