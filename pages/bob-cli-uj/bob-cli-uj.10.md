# Bead: bob-cli-uj.10 — Album Card outline: nested \`\[!records\]\` groups fold and link at every level

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.10

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.10` · **Size:** small
**Created:** 2026-12-05 07:53:58 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

index_card_outline: teach the Album Card `[!records]` recognizer and the Records cabinet to parse nested outline group rows at any indent. Every group level folds and wears the hover `↗` to its (sub)track, found by its label path, not by label alone.

## Notes

[2026-12-05T17:44:47Z · bob-cli-uk.1] Hand-off from bob-cli-uk (described album choices), for any rebase onto uk.1's contract:

1. RecordChoice gains `description: Option<String>`. Add `description: None` to any new struct literal when you rebase.
2. `description` is a sibling of `label` and `parent` in the choice mapping. The capture `detail` field keeps its exact uj.7 breadcrumb meaning.
3. Clearing a parent keeps every other key. An entry compacts to `key: label` only when `label` is its sole remaining key. This lands in uk.2 (update_ops).
4. `bob albums check` reports `album_choice_description_missing` warnings on every album until the backfill. They are not regressions for "no new findings" or zero-change proofs, and they never reach stored bytes.
5. No `description:` reaches the vault until uj.4 and uj.6 have finished their live-vault zero-change proofs, because backfill waits on stored_pages (uk.5), which waits on them. The blog's description write takes a separate guarded envelope from uj.12's outline write.
6. Capture breadcrumbs become visible in the Mac Record Card when uk.6 (mac_choice_list) lands. uj.12's acceptance should not block on that.

## Dependencies

- **Blocks:** [bob-cli-uj.11](bob-cli-uj.11.md) ◐ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.5](bob-cli-uj.5.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.9](bob-cli-uj.9.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.7](../bob-cli-uk/bob-cli-uk.7.md) ◐ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.10/README.md) | [bob-cli-uj.10](bob-cli-uj.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.7y.cld][1] | Parent researching per-choice descriptions needs to know which in-flight subtrack phases touch Track Card, Album Card, and choice pickers | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.7y.cld/README.md

<!-- sase:referenced-by:end -->
