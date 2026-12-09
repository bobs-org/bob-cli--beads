# Bead: bob-cli-w0.10 — refs.base books branch, upgrade the filed book, and live smoke

[Bead Pages](../README.md) / [bob-cli-w0](README.md) / bob-cli-w0.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.10` · **Size:** small
**Created:** 2026-12-08 11:50:00 EST · **Closed:** 2026-12-08 19:40:55 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

## Description

rollout: add the refs.base books branch and upgrade the Phase-0 note in place to the real Audible dossier with a freshly built bob, and run the one live smoke.

## Notes

[2026-12-09T00:04:45Z · bob-cli-w0.10] PROPOSED FOLLOW-UP: Unify the audiobook renderer fixture with the epic shared article_json contract (authors/narrators arrays, rating object, chapter role/start_ms) so the live-path normalizer can retire — live overwrite failed until the renderer accepted the Rust payload.

[2026-12-09T00:05:06Z · bob-cli-w0.10] Verified rollout: refs.base /books → 📕 Book committed by vault-sync (ba0b0c2dc). Live smoke with freshly built bob: canonical and share-style URLs both resolve to four_thousand_weeks; author page refuses; bob audible search files the stem. Overwrite upgraded the Phase-0 note in place (id/parent/task kept, 2-page Book Dossier, narrator + duration_minutes 373, audible.json snapshot). Renderer now accepts the epic article_json contract so live create can print. just check-web-clip-adapter ok. No leftover --epic-symbol entries.

[2026-12-09T00:37:28Z · bob-cli-w0.10--1] PROPOSED FOLLOW-UP: just check is red on the clean tree from hide_is_accepted_only_as_a_whole_tag_on_record_note_lines and record_hide_note_tags_are_not_task_type_spans_or_completions (capture_language record #hide tests from 9ca9e2e1 / bob-cli-w1.3); already tracked on epic bob-cli-w1 DISCOVERED ISSUE notes, no task bead. Reproduced on HEAD 7e1de9f5 with renderer stash popped; not caused by this phase.

[2026-12-09T00:40:55Z · bob-cli-w0.10--1] Rollout verified: refs.base /books committed by vault-sync; live overwrite kept four_thousand_weeks under gtd with a 2-page Book Dossier (narrator + duration_minutes 373); canonical and share URLs resolve; author pages refuse; bob audible search files the stem. Renderer now normalizes the epic article_json contract; just fmt and just check-web-clip-adapter passed. just check stays red on the clean tree from bob-cli-w1 capture #hide tests (PROPOSED FOLLOW-UP citing epic bob-cli-w1). No leftover --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-w0.1](bob-cli-w0.1.md) ✓ · ⧖ 2026-12-08
- **Depends on:** [bob-cli-w0.6](bob-cli-w0.6.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.10.md) | [bob-cli-w0.10](bob-cli-w0.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f13b8a9`](https://github.com/bobs-org/bob-cli/commit/f13b8a9af947f7bbc7293a8dbd557dca28114166) | fix(ref): accept live Audible article\_json in the book renderer | [bob-cli-w0.10](bob-cli-w0.10.md) | 2026-12-08 19:42:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w0.10--1][1] | Need the phase scope, design, notes, and current status after just check failed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.10.md

<!-- sase:referenced-by:end -->
