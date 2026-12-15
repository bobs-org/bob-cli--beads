# Bead: bob-cli-uj.10 — Album Card outline: nested \`\[!records\]\` groups fold and link at every level

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.7r.final.w0` · **Assignee:** `bob-cli-uj.10` · **Size:** small
**Created:** 2026-12-05 07:53:58 EST · **Closed:** 2026-12-05 13:12:09 EST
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

[2026-12-05T18:11:47Z · bob-cli-uj.10] PROPOSED FOLLOW-UP: Reconcile generated docs drift so npm run docs:check passes; docs/reference/glossary.md and docs/develop/decisions.md are unmodified from base (same as bob-cli-uj.9).

[2026-12-05T18:11:54Z · bob-cli-uj.10] PROPOSED FOLLOW-UP: test-editor-update-cpu-performance expanded cursor+scroll exceeds 34.5 ms/op on this host; reproduced identically on the clean bob-plugins master tree (36.63 ms/op).

[2026-12-05T18:12:09Z · bob-cli-uj.10] Album Card [!records] recognizer and Records cabinet now fold nested outline groups at every indent and resolve hover ↗ by label path within the group field (index_by subgroups fold without a track jump). Verified: npm run build, build:check, 14 album-records tests, 18 cabinet-tracks tests, 12 cabinets-records tests, 11346 unit tests pass; plugin sync deployed ledger-tools 1.187.2. docs:check still blocked by unchanged generated glossary/decision drift; editor CPU expanded cursor+scroll exceeds 34.5 ms on clean master too; both recorded as follow-ups.

## Dependencies

- **Blocks:** [bob-cli-uj.11](bob-cli-uj.11.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.5](bob-cli-uj.5.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.9](bob-cli-uj.9.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.7](../bob-cli-uk/bob-cli-uk.7.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.10/README.md) | [bob-cli-uj.10](bob-cli-uj.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cd2872d`](https://github.com/bobs-org/bob-plugins/commit/cd2872d7696a922768f3cf21dead34944449178c) | feat(album-cards): fold nested \[!records\] outline groups at every level | [bob-cli-uj.10](bob-cli-uj.10.md) | 2026-12-05 13:13:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.10][1] | Need the phase scope, design file, notes, and DECISIONS before planning | 1 |
| read-by | [agent:bob-cli-uj.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-uk.7][3] | Gate check: Album Card nested records outline must be closed before track_card | 1 |
| read-by | [agent:research.7y.cld][4] | Parent researching per-choice descriptions needs to know which in-flight subtrack phases touch Track Card, Album Card, and choice pickers | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uk.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7y.cld/README.md

<!-- sase:referenced-by:end -->
