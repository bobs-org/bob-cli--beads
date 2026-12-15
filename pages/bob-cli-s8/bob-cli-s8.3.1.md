# Bead: bob-cli-s8.3.1 — Clock-pinned Gap Time fills

[Bead Pages](../README.md) / [bob-cli-s8.3](bob-cli-s8.3.md) / bob-cli-s8.3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-s8.3` · **Assignee:** `bob-cli-s8.3.1.land`
**Created:** 2026-11-30 06:42:08 EST · **Closed:** 2026-11-30 16:19:02 EST
**Plan:** [202611/clock\_pin\_fills.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/clock_pin_fills.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/clock_pin_fills.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/clock_pin_fills.md

<!-- sase:links:end -->

## Description

Complete bob-cli-s8.3 with stable whole-gap clock pins, existing-task off-clock recordings, matching completion, and executable day-span fill tokens.

## Notes

[2026-11-30T20:01:48Z · bob-cli-s8.3.1.land] FOLLOW-UP TRIAGE (all nine entries, before remaining-work proposal): s8.3.1.1 #1 and s8.3.1.2 #1 duplicate meetings task s7; resolved in current source by 0ce0766a adding guard_now(), no new task/+1. s8.3.1.3 #1 duplicates sb and is fixed by dbe9d0c7; #2 duplicates sc and is fixed by ba7339f2 (mounted idle-agenda link); decline new reports for both. s8.3.1.3 #3 optional semicolon-to-colon link-tail alias became sized medium feature bob-cli-sf (searched all-status duplicates, swept recent tasks, reviewed active epics); existing :query completion meets approved scope. s8.3.1.3 #4 is an epic-owned false help promise: links[] has route/block_id/active only and source spans live at top level; retain in remaining-work tale, not a task. s8.3.1.4 #1 alias held_ms flake was fixed by 94dcc0dc; source normalizes timings, confirmed with s9.11.1/.4 notes and recorded supplementary note, so decline new flake. s8.3.1.4 #2 README hash mismatch independently fails focused pytest on 392d62ed; added verified-after-close +1 to duplicate hs and DISCOVERED ISSUE to causally responsible active epic sd (aeb79b84, sd.1). s8.3.1.4 #3 JSON reference has exactly 6000 words; added factual note to existing s2, without alleging an over-budget failure. The narrow compaction and clock-shape documentation required by this epic remain in the tale; no separate headroom task. No proposal is left untriaged. Copy these dispositions into the final epic close note.

[2026-11-30T20:04:19Z · bob-cli-s8.3.1.land] LAND AUDIT at 392d62ed: Read this epic (no prior notes at start), all four closed children and every note, approved clock_pin_fills plan, parent bob-cli-s8.3 and gap_time clock-pin-fills contract, and all governing decisions. Reviewed epic commits 86600313/5f053ae0/e726d467/392d62ed with current parser/editor, shared stretch geometry, timeline layout, explicit-row transactional attachment, close/clock reuse, completion, serializer, vectors, and CLI tests. Source honors offclock_fills=links: fresh clock rows, exact-minute horizon, retained-link clock, no task-free override. Reviewed all 23 non-epic commits since 86600313 through HEAD; origin/master equals HEAD, no separate PR/base drift. Work Log alias/star commits e5cffa40/1f5a298e already share the lexer/editor paths; add explicit linked-fill child-star integration coverage. Relation/MOVED and reconcile additions flow through existing shared helpers; no duplicate engine or new integration branch was found. CANNOT CLOSE YET: capture-parse help falsely promises source spans inside links[]; JSON reference omitted clock segment projection due to exactly 6000-word cap; required linked-past acceptance matrix lacks inherited offclock/offclock_types, genuine alias identity, legacy/index lineup append and selection mapping, guards, late-member whole-vault rollback, and committed log/human-output coverage. No new runtime failure established. Plan only this remaining work as one medium tale, with own-epic plus parent-phase closeout in the coder turn, no commit/CI dependency. The source-based review found prior meetings/lint/docs-link/timing follow-ups fixed by concurrent commits; current README focused pytest still fails as triaged. Installed CLI parse smoke agrees with source links projection, but is not an exact-checkout Rust verification. No fresh just check or full docs gate was run in this planning turn; coder must run just check and just docs-check. Never run just check-full. epic-symbols for s8.3.1 and s8.3 are empty; no symvision recipe. Keep both open pending tale implementation and normal closeout.

[2026-11-30T21:19:02Z · bob-cli-s8.3.1.land] Closeout of bob-cli-s8.3.1 at incoming HEAD 392d62ed. Re-reviewed the four phase commits 86600313, 5f053ae0, e726d467, and 392d62ed, plus all 23 non-epic commits since 86600313 through HEAD; no later integration drift or separate base was present.

Completed the missing linked-recording acceptance matrix through `bob capture`: inherited `offclock: true`, `#on` override, `offclock_types` effective-type selection without retyping, unlinked Worked fills, exact-minute clock rows, and preservation of earlier rows plus authored queued-row children. Covered legacy named and numbered targets, task-alias deduplication by identity, post-append close indexes, complete/park/drop outcomes, dropped off-clock links determining the retained-link clock, zero-retained links, successful local dependency/schedule removal, project guard and ambiguous-ID refusal, and a late second-stack-member refusal with byte-for-byte rollback of every vault file. Human dry-run and committed output identify Worked/off-clock. Linked child Work Logs now use the actual 09:13 write minute while the recorded session stays historical; the `*` child entry logs to both selected tasks. Added linked-past dot-to-star rewrite and parse coverage.

The close planner now accepts separate historical close time and Work Log write time; ordinary closes retain their previous same-time behavior. Corrected `capture-parse` help to say link identities are in `links[]` and ranges are in top-level semantic `spans`, with no wire change. Regenerated `docs/reference/cli/capture-parse.md`. Added the parsed clock segment fields (`raw`, `kind: clock`, `edge`, `clock`) to JSON reference docs, distinguished lexical pin data from execution-resolved geometry/window, and compacted the page under its 6000-word cap. `just docs-gen` completed successfully.

Focused verification passed: `capture::pomodoro_past` 59; `capture::rewrite` 71; `capture::pomodoro_clock` 19; `capture::parse_pomodoro_past` 6; `capture::complete_past_fills` 7; `capture::day_span_fills` 3; `capture::pomodoro_close_log` 16; `capture::pomodoro_link` 32. `cargo fmt --all` completed. `just check` stops in Clippy at the unused `std::collections::BTreeSet` import in `src/native/task_dependencies/moved_tests.rs:11`; I reproduced the same error with `cargo clippy --workspace --all-targets --all-features -- -D unused` in a clean detached checkout of 392d62ed, and that file is unchanged. `just docs-check` now reports only `docs/reference/mac-capture/capture-panel.md` at 6010/6000 words; the JSON outputs page passes, and the identical Mac Capture budget failure reproduces on clean 392d62ed. The full workspace test step therefore did not run under `just check`; no `just check-full` was run. No `just symvision` recipe is available. `sase bead epic-symbols` reports no entries for this tale or parent phase.

Follow-up dispositions retained from triage: s8.3.1.1 #1 and s8.3.1.2 #1 duplicate bob-cli-s7's meeting date issue; 0ce0766a already adds `guard_now()`, so no new task or +1. s8.3.1.3 #1 duplicates bob-cli-sb and was fixed by dbe9d0c7; #2 duplicates bob-cli-sc and was fixed by ba7339f2's mounted idle-agenda URL; decline new reports for both. #3's optional semicolon alias is filed as bob-cli-sf (medium, ready), independent of required `:query` completion. #4's false `links[]` help promise is fixed here. s8.3.1.4 #1's `held_ms` timing flake was fixed by 94dcc0dc, confirmed against s9.11.1/.4, and noted on s9.11.1; no new flake. #2's README contract-table hash mismatch on 392d62ed is independent (actual b312ee997621c35207ee87fef793c1b911cc5959ee1c56b0456df809bd187b55, expected cdb8f61718143f1225f9b30927e8b6347fea00620b67f32a6be024ba1c9e3b2c); a verified-after-close +1 was added to duplicate bob-cli-hs and a DISCOVERED ISSUE to active bob-cli-sd. #3's JSON page was exactly at 6000 words on base; s2 has the factual note, this tale made the required narrow compaction, and no separate headroom task was filed. No follow-up was refiled.

The linked plan is ready to mark done after this close. Parent phase bob-cli-s8.3 owns the next nested closeout; leave outer epic bob-cli-s8 and `202611/gap_time.md` open for its land agent.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.3.1.land.md) | [bob-cli-s8.3.1](bob-cli-s8.3.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`07e03f7`](https://github.com/bobs-org/bob-cli/commit/07e03f79c97c3b03f381453932e00db582c5c91e) | fix(capture): complete clock-pinned past fill contract | [bob-cli-s8.3.1](bob-cli-s8.3.1.md) | 2026-11-30 16:28:27 EST |
| bob-cli--plans | [`bob-cli--plans@6f8e387`](https://github.com/bobs-org/bob-cli--plans/commit/6f8e387be7ca45925bd75924a559f14f932a6afd) | docs(plans): mark clock-pin fill plan complete | [bob-cli-s8.3.1](bob-cli-s8.3.1.md) | 2026-11-30 16:29:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.3.1.1][1] | Need parent epic DECISIONS, design, and phase breakdown for clock-pin-placement | 1 |
| read-by | [agent:bob-cli-s8.3.1.4][2] | Need the epic notes and sibling state | 1 |
| read-by | [agent:bob-cli-s8.land][3] | Need the nested child epic scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.3.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.3.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
