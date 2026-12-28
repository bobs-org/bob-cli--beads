# Bead: bob-cli-195.1.4 — Say what the label does before it is added

[Bead Pages](../README.md) / [bob-cli-195.1](bob-cli-195.1.md) / bob-cli-195.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.4` · **Size:** small
**Created:** 2026-12-27 23:04:03 EST · **Closed:** 2026-12-28 03:43:58 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

## Description

words: send the completes-later badge and the before-you-add sentences through capture-complete, relation_updates, and bob relations list, so every picker can show them without its own copy of the rule.

## Notes

[2026-12-28T08:43:58Z · bob-cli-195.1.4--1] Verified the completes-later badge and count, optional closes_after fields, and shared open, replaced and already-closed sentences in both directions for capture-complete, capture and task relate. Unchanged links omit the message. CLI smoke tests covered chains, missing and ambiguous replacements, and unchanged JSON with close-after off. sase tool run check f678c91bca76fbf02802e6a94284e6f0 passed (18,679 tests, 6 ignored), docs-check passed (449 tests, 1 skipped), all 26 benchmark-script tests passed, and epic-symbols returned no entries. Apollo synthetic vault, optimized d149711e7 vs this change, 3 warmups then 40 runs per binary, p50/p95 in ms. Label completion with close-after on 12.2/15.2 to 12.6/15.9, off 11.9/14.2 to 11.6/12.4. Configured draft parse 10.0/12.5 to 10.2/12.7 and dry run 32.5/41.5 to 38.9/46.9.

## Dependencies

- **Depends on:** [bob-cli-195.1.1](bob-cli-195.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.6](bob-cli-195.1.6.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.7](bob-cli-195.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.4.md) | [bob-cli-195.1.4](bob-cli-195.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7b36150`](https://github.com/bobs-org/bob-cli/commit/7b361508f99dc1bbeff6f3f61f00bbf269ac4055) | feat(relations): explain close-after labels in pickers and previews | [bob-cli-195.1.4](bob-cli-195.1.4.md) | 2026-12-28 03:45:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-195.1.4--1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.4.md

<!-- sase:referenced-by:end -->
