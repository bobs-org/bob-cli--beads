# Bead: bob-cli-x9.8 — Overwrite preserves the Markdown it rendered

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.8` · **Size:** small
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 18:05:01 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

overwrite-source-bytes: prepare assets before the overwrite path plans and stores its source bytes (bob-cli-u7).

## Notes

[2026-12-12T23:04:50Z · bob-cli-x9.8] PROPOSED FOLLOW-UP: Name the planned source store in the other store-planning overwrite dry runs — `bob ref create <note> -M -f overwrite -d`, Markdown-file overwrites, and the `--json` book dry run plan a `.bob/ref-sources` path but do not print it; only the projected vault-note route does now (print_dry_run_with_source in src/native/highlights_ref/overwrite/local.rs). Output gap only; the stored bytes are right.

[2026-12-12T23:05:01Z · bob-cli-x9.8] Verified: vault_note_same_day_overwrite_preserves_the_markdown_it_rendered (WebP converted to PNG, one undecodable and one absent image) failed on the old code with a store-hash mismatch and passes now. It checks that create and same-day overwrite store the same bytes, the bytes equal what pandoc read, the note pointer and hash match, the dry run names the same path and writes nothing, and the older store is unchanged. All 82 highlights::overwrite tests (reuse and collision included), just check, and just docs-check pass. Task bead bob-cli-u7 closed.

## Dependencies

- **Depends on:** [bob-cli-x9.7](bob-cli-x9.7.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [bob-cli-x9.9](bob-cli-x9.9.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.8/README.md) | [bob-cli-x9.8](bob-cli-x9.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b2439dd`](https://github.com/bobs-org/bob-cli/commit/b2439dd3ec98349f671b8834b0eac973b94d550f) | fix(ref): save the Markdown a snapshot overwrite rendered | [bob-cli-x9.8](bob-cli-x9.8.md) | 2026-12-12 18:05:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.8][1] | Confirm the phase closed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.8/README.md

<!-- sase:referenced-by:end -->
