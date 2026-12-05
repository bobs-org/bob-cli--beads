# Bead: bob-cli-uj.11 — Choice pickers: Record Card breadcrumb and tree picker, Schema Card parent picker

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.11` · **Size:** medium
**Created:** 2026-12-05 07:53:58 EST · **Closed:** 2026-12-05 13:52:22 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

choice_pickers: give Record Card choice chips the breadcrumb and the nested track link, and give the `=` choice picker an indented pre-order tree. The Schema Card shows choices nested and adds a Parent picker (self and descendants excluded) with a bob-previewed reparent confirmation that names the old and new breadcrumb and the pages moved and rewritten.

## Notes

[2026-12-05T17:44:54Z · bob-cli-uk.1] Hand-off from bob-cli-uk (described album choices), for any rebase onto uk.1's contract:

1. RecordChoice gains `description: Option<String>`. Add `description: None` to any new struct literal when you rebase.
2. `description` is a sibling of `label` and `parent` in the choice mapping. The capture `detail` field keeps its exact uj.7 breadcrumb meaning.
3. Clearing a parent keeps every other key. An entry compacts to `key: label` only when `label` is its sole remaining key. This lands in uk.2 (update_ops).
4. `bob albums check` reports `album_choice_description_missing` warnings on every album until the backfill. They are not regressions for "no new findings" or zero-change proofs, and they never reach stored bytes.
5. No `description:` reaches the vault until uj.4 and uj.6 have finished their live-vault zero-change proofs, because backfill waits on stored_pages (uk.5), which waits on them. The blog's description write takes a separate guarded envelope from uj.12's outline write.
6. Capture breadcrumbs become visible in the Mac Record Card when uk.6 (mac_choice_list) lands. uj.12's acceptance should not block on that.

[2026-12-05T18:52:01Z · bob-cli-uj.11] PROPOSED FOLLOW-UP: bob-cli docs-check generated drift on clean tree — `BOB_CLI_DIR` docs-check reports Plugin documentation inventory is up to date, then fails `docs/reference/glossary.md` and `docs/develop/decisions.md` (run just docs-gen). Reproduced on clean bob-cli master 0cf840d2 with no local docs edits.

[2026-12-05T18:52:02Z · bob-cli-uj.11] PROPOSED FOLLOW-UP: writer e2e full --self-test fails on HEAD with current bob — after PostSync, `repaired source must report no issues` fails identically on clean bob-plugins master cd2872d7. Nested reparent assertions pass (`--reparent-only` green); this later assertion is unrelated to choice pickers.

[2026-12-05T18:52:03Z · bob-cli-uj.11] PROPOSED FOLLOW-UP: flaky plugin perf budgets on HEAD — `test-editor-update-cpu-performance` expanded workload fails on clean bob-plugins master (cursor+scroll 37.6 ms/op > 34.5). `test-block-id-prompt-task-links-api-performance` session open flaked 51.6 ms > 50 ms on the dirty tree and passed on HEAD at 37 ms. npm test:unit was 11351 pass / 7 skip / 0 fail.

[2026-12-05T18:52:22Z · bob-cli-uj.11] choice_pickers landed in bob-plugins (ledger-tools 1.187.3). Record chips use ancestor › choice breadcrumbs; `=` picker is indented pre-order with padded codes and filtered ancestor crumbs. Schema Card nests choices (`data-depth` when hasNesting) and adds Parent (`p`) excluding self+descendants plus No parent; pick queues `choice.set {parent}` through the guarded session with a dry-run tracks preview (old→new breadcrumb, pages moved/rewritten); Enter applies, Esc/q/Ctrl+[ close. Fragments 241we/241yh keep 241y/241yc/242i ≤1000. Verified: choice-pickers 9/9; npm test:unit 11351 pass / 7 skip; reparent e2e with workspace bob moved `eat/tracks/status/liked.md` to `eat/tracks/status/to_try/liked.md` then restored on `parent:null`; docs:gen; `bob plugins sync --no-pull` deployed ledger-tools. No --epic-symbol leftovers. Pre-existing follow-ups noted: bob-cli docs-check generated drift; writer e2e later assertion on HEAD; editor perf budget on HEAD.

## Dependencies

- **Depends on:** [bob-cli-uj.10](bob-cli-uj.10.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.12](bob-cli-uj.12.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.2](bob-cli-uj.2.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.8](../bob-cli-uk/bob-cli-uk.8.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.9](../bob-cli-uk/bob-cli-uk.9.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.11/README.md) | [bob-cli-uj.11](bob-cli-uj.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@30e550e`](https://github.com/bobs-org/bob-plugins/commit/30e550e59dbbaeca54c2323c36b37a8a025bb1ef) | feat(album-cards): nest choice pickers with breadcrumbs and Schema Parent | [bob-cli-uj.11](bob-cli-uj.11.md) | 2026-12-05 13:54:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.11][1] | Need the phase scope, notes, design file, and epic DECISIONS | 2 |
| read-by | [agent:bob-cli-uj.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-uk.8][3] | Gate check for record_picker phase | 1 |
| read-by | [agent:bob-cli-uk.9][4] | check gate closed | 1 |
| read-by | [agent:research.7y.cld][5] | Parent researching per-choice descriptions needs to know which in-flight subtrack phases touch Track Card, Album Card, and choice pickers | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.9/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.7y.cld/README.md

<!-- sase:referenced-by:end -->
