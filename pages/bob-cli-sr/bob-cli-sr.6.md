# Bead: bob-cli-sr.6 — Clips on existing tasks, links, and fan-out

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.6` · **Size:** medium
**Created:** 2026-12-01 12:12:52 EST · **Closed:** 2026-12-02 08:17:25 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-existing-tasks: lift the `multi_note_marker` clip refusal so the screenshot draft, `@route+id#drawer` bullets, a header `%c` with bullets, non-close `@route:id` link notes, `@route+id &dep %c`, and multi-target bullets all place line-owned clips. Uses the shared resolver and the corpus.

## Notes

[2026-12-02T13:16:46Z · bob-cli-sr.6] PROPOSED FOLLOW-UP: just lint is red on clean HEAD 78fea3fa with 8 clippy errors outside this phase — close_log.rs:1655/1658 collapsible_if, editor_parse.rs (let-else → ?, fn apply_editor_parent_close_clip), editor_pomodoro.rs:2837/3058/3783/3985/4141 needless deref; reproduced identically in a clean worktree; bob-cli-ss and bob-cli-sb cover other files, not these.

[2026-12-02T13:16:54Z · bob-cli-sr.6] PROPOSED FOLLOW-UP: just test is red on clean HEAD 78fea3fa with 2 lib failures — alias_tip::sigil_alias_tip_stays_silent_for_the_negative_corpus ("x foo %") and rewrite::rewrite_draft_leaves_backslash_directive_alias_literal ("x foo \\" → ExpandSigilAlias); reproduced identically in a clean worktree; the rewrite failure is already noted on in-progress bob-cli-sz.

[2026-12-02T13:17:01Z · bob-cli-sr.6] PROPOSED FOLLOW-UP: capture-parse is silent on `%f`/`%o` in the multi-note form — `@bob+gap-time %f` + `- a` returns no diagnostics while capture refuses with the fresh/off-clock existing-task sentence; emit the same coded multi_note_marker diagnostic the commit uses (multi_note_marker_message already returns it).

[2026-12-02T13:17:09Z · bob-cli-sr.6] PROPOSED FOLLOW-UP: `@bob:gap-time %z2 %c` execution JSON error carries no `code` while capture-parse reports invalid_snooze — thread the invalid_snooze code through the link-snooze execution refusal so all four surfaces share it.

[2026-12-02T13:17:25Z · bob-cli-sr.6] Lifted the multi_note_marker %c refusal: screenshot draft (@route+id + '- [ ] Fix issue %c') nests the clip under the requirement; notes, nested bullets, drawer bullets ('- **Future Work** %c', '- #future-work %c'), slots, and glued @route+id#drawer place per-line clips; header %c/--clip with bullets files clip notes after authored notes (byte-identical to --clip); non-close @route:id / ^route:id / ^route:id= accept %c (link stages first, then multi-note path; link closes still refuse invalid_pomodoro_link); @route+id &dep %c (and ~ relations) add the relationship then file clip notes; multi-target bullets write identical bytes per target from one read. New corpus tests/cli/capture/clip_surfaces/existing_tasks.rs (16 rows: four-surface agreement + anchors + committed bytes; task_blocks preview shows the clip row at depth 2 under the requirement; multi-line, image attachment, snippet, %c3 history, --dry-run --no-clip not_read, inert checkbox/route/bold escape). clip_surfaces corpus 64/64 green; flipped 9 tests that asserted the lifted refusals. Docs: capture.md clipboard site list, resolver paragraph, multi-note, Clipboard notes, link notes, relationship_needs_text (incl. stale RX10 row); just docs-check passes. just fmt clean; just lint fails only on the same 8 clippy errors as clean HEAD; just test fails only on the 2 alias_tip/rewrite tests that fail identically on clean HEAD (follow-ups recorded).

[2026-12-02T14:13:45Z · bob-cli-sr.6] CLOSED-BEAD LAUNCH: agent bob-cli-sr.6 launched against this closed bead; status left closed.
Launch submitted 2026-12-02T14:12:41.504863Z; run 20261202091243.
Prior close: 2026-12-02T13:17:25Z · done.

[2026-12-02T14:32:05Z · bob-cli-sr.6] PROPOSED FOLLOW-UP: cargo test --lib native::capture is red on HEAD 4cf55774 and identically on its parent 15eadfba with 6 failures — alias_tip negative corpus, move_bullet nested_and_foreign_lines, and rewrite backslash alias (already tracked in epic bob-cli-sr notes); goto::goto_claim_covers_the_backslash_query_rows, goto::goto_claim_leaves_nonclaims_byte_identical, and completion::parent_task_plus_preserves_operator_and_protected_text_boundaries ("\\+bank" picker) belong to the backslash Go To change owned by in-progress bob-cli-sz.

[2026-12-02T14:32:12Z · bob-cli-sr.6] Relaunch verification: the phase work had already landed as 4cf55774 (HEAD of master), so I did not redo it. cargo test --test cli clip_surfaces: 71/71 pass, including every existing_tasks corpus row. The 6 failures in cargo test --lib native::capture reproduce identically on the parent 15eadfba, so 4cf55774 did not cause them (follow-up recorded). sase bead epic-symbols: no entries.

## Dependencies

- **Blocks:** [bob-cli-sr.12](bob-cli-sr.12.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.14](bob-cli-sr.14.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.5](bob-cli-sr.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.6/README.md) | [bob-cli-sr.6](bob-cli-sr.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4cf5577`](https://github.com/bobs-org/bob-cli/commit/4cf55774216110fcf72de3b06d96a1cede7da25f) | feat(capture): place line-owned %c on existing tasks, links, and fan-out | [bob-cli-sr.6](bob-cli-sr.6.md) | 2026-12-02 09:09:59 EST |
