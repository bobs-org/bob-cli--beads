# Bead: bob-cli-152.1.5 — Accept the new destinations after \`\>\`

[Bead Pages](../README.md) / [bob-cli-152.1](bob-cli-152.1.md) / bob-cli-152.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-152.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-152.plan.md) · **Assignee:** `bob-cli-152.1.5` · **Size:** medium
**Created:** 2026-12-23 14:47:57 EST · **Closed:** 2026-12-24 04:32:05 EST
**Plan:** [202612/transfer\_tasks\_into\_notes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md)

## Description

capture: bob-cli feat(capture) parsing `@album/record`, notebook, and prose destinations after `>`, previewing and committing them through the merge engine, with Bob-authored card copy, grammar 60, and docs.

## Notes

[2026-12-24T09:30:56Z · bob-cli-152.1.5] For phase .6 (menus): `> @album/` already lists the album records as record_target rows with next_missing_field false; `@album/record#` and notebook/prose `#` use the ordinary section rows. No row says yet what a merge will do there; Role::Record and Role::DestinationNote in capture_complete/transfer_assist.rs are the places to add it.

[2026-12-24T09:31:12Z · bob-cli-152.1.5] PROPOSED FOLLOW-UP: plain capture `text @ref/note` gives a confusing album error — it says album `ref` is invalid and to "fix the album", but ref/ and done/ can never be albums; `>` now says so plainly (refusals::kept_folder), and plain capture could too.

[2026-12-24T09:31:23Z · bob-cli-152.1.5] PROPOSED FOLLOW-UP: section completion after `>` is empty while a quoted name with a space is still open — `@a+x > @work#"Open th` offers nothing until the closing quote, for areas and records alike; the same on the base tree.

[2026-12-24T09:31:45Z · bob-cli-152.1.5] For phase .7 (Mac): grammar 62. capture-parse adds destination kinds notebook and note_bullet and need record; a bare record is kind section with no section key and mode task_merge. The capture item has transfer_copy {action, preview, committed, unchanged} when the target has note_kind or a source is a reading. section_blocks also covers notebooks (heading is the title) and note_bullet targets (heading is the note text). transfer_pending.forms has 6 rows: the last two are album/record and notebook.

[2026-12-24T09:32:05Z · bob-cli-152.1.5] Capture `>` now merges tasks into records, notebooks, and prose sections, and links readings there. Verified: `sase tool run check` passed (run 04a9a9cbe99ec6108922b7271ba5c684) on the tree fast-forwarded to 47f031278; only docs changed after it, and `bob-docs check` passed on the final text. New CLI tests cover every rule and refusal row, live and dry run, alone and in bulk drafts, and unit tests hold the strict and editor parsers to the same result. Dry runs on a clone of the vault gave the planned wording. Latency p50, base to new, 11 runs: parse-plain 13.8 to 14.3 ms, parse-typed 19.9 to 18.7, parse-transfer 14.3 to 13.3, complete-transfer-route 481 to 441, complete-transfer-section 13.2 to 12.6, dry-run-plain 23.0 to 23.3, dry-run-routed 50.5 to 53.4, dry-run-transfer-section 985 to 1019. Grammar is 62, not the 60 in the description, because 60 and 61 were taken.

## Dependencies

- **Depends on:** [bob-cli-152.1.1](bob-cli-152.1.1.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [bob-cli-152.1.4](bob-cli-152.1.4.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-152.1.6](bob-cli-152.1.6.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-152.1.7](bob-cli-152.1.7.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-152.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.5/README.md) | [bob-cli-152.1.5](bob-cli-152.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2a46f56`](https://github.com/bobs-org/bob-cli/commit/2a46f5689a65c582ddfb79994c0bc879eeac2852) | feat(capture)!: merge tasks into records, notebooks, and prose with \`\>\` | [bob-cli-152.1.5](bob-cli-152.1.5.md) | 2026-12-24 04:33:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.5][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-152.1.6][2] | Learn what phase 5 landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.6/README.md

<!-- sase:referenced-by:end -->
