# Bead: bob-cli-xt.6 — Compare versions, and recover old ones from git

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.6` · **Size:** medium
**Created:** 2026-12-13 20:24:14 EST · **Closed:** 2026-12-14 02:45:57 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

version_tools: Add `bob prose diff`, a word-level comparison grouped by section, and `bob prose snapshot --recover`, which archives the git bytes whose hash matches a reading copy that has no saved text.

## Notes

[2026-12-14T07:45:57Z · bob-cli-xt.6] Added bob prose diff (section word-level compare) and bob prose snapshot --recover. Verified: renumber/rename/move/split/delete, code-block and footnote edits, emoji/combining chars; recover two matches, no match, and a shallow clone. just check, just docs-gen, and just docs-check passed. No leftover --epic-symbol entries.

## Dependencies

- **Blocks:** [bob-cli-xt.10](bob-cli-xt.10.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.4](bob-cli-xt.4.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.6/README.md) | [bob-cli-xt.6](bob-cli-xt.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2fc8f18`](https://github.com/bobs-org/bob-cli/commit/2fc8f182c32d68ad01eaa45f70df2a59f891eec8) | feat(prose): compare versions and recover unread copies from git | [bob-cli-xt.6](bob-cli-xt.6.md) | 2026-12-14 02:47:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xt.10][1] | Need version_tools close note for bob prose diff JSON contract | 1 |
| read-by | [agent:bob-cli-xt.6][2] | Need the phase scope, design file, notes, and epic decisions | 2 |
| read-by | [agent:ir--code][3] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
