# Bead: bob-cli-xt.4 — \`bob prose snapshot\`, keeping the text

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.4` · **Size:** medium
**Created:** 2026-12-13 20:24:14 EST · **Closed:** 2026-12-14 01:56:04 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

snapshot_write: Add `bob prose snapshot NOTE` with preview, `-w`, label, the Markdown-only mode, the unchanged and stale guards, versioned JSON and a scoped local commit. Add the two vault git lines the store needs.

## Notes

[2026-12-14T06:55:58Z · bob-cli-xt.4] PROPOSED FOLLOW-UP: docs/reference/json-outputs.md sits at its 6000-word reference cap — adding one table row failed `just docs-check` (6019 words) until two rows were merged; split or trim the page before the next JSON contract lands (xt.6 adds `bob prose diff`).

[2026-12-14T06:56:04Z · bob-cli-xt.4] Added `bob prose snapshot NOTE` (-m, -w, -l, -e, -f, -b) with preview, unchanged and stale guards, versioned JSON, the version_kept stderr line and a two-file local commit; without -m it exits 2 (reading-unavailable); prose_snapshot_write_v1 NOT published. Added the two rules to ~/bob/.gitignore and .gitattributes (left for vault sync to commit; check-ignore/check-attr confirm them). Verified: just check green (9682 lib, 4977 CLI tests), just docs-check passed (449 passed, 1 skipped). Budgets on a scratch clone of the vault (1542 ref notes), 40 writes of sase_blog_contents: text verified median 84 ms, p95 89-93 ms (budget 100); whole command median 166-168 ms, p95 174-175 ms (budget 250). Catalog: listed as excluded (like prose extract/inline), not a Command Mode entry. FIXES to the xt.2 store, made before anything was published: version ids are now `YYYY-MM-DD_HHMM--sha12` as the plan shows (no stem prefix); manifest `captured` now has seconds; the store lock is an OS lock (a killed process no longer leaves it held); a copy of a note sharing `created:` no longer takes over the original history. For xt.5/xt.6/xt.9: use snapshots::lock_note + publish + scan_note(rows/rows_with); JSON adds version.unchanged, version.captured, version.previous{id,ordinal,captured} and top-level error{code,message}; a preview of new text has version.id and captured null.

## Dependencies

- **Depends on:** [bob-cli-xt.2](bob-cli-xt.2.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xt.5](bob-cli-xt.5.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xt.6](bob-cli-xt.6.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.4/README.md) | [bob-cli-xt.4](bob-cli-xt.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2d8f27e`](https://github.com/bobs-org/bob-cli/commit/2d8f27eb1241b0492172412ba844b635a8921f6b) | feat(prose): keep a prose note's text with \`bob prose snapshot\` | [bob-cli-xt.4](bob-cli-xt.4.md) | 2026-12-14 01:57:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xt.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:ir--code][2] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
