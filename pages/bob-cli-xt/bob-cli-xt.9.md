# Bead: bob-cli-xt.9 — The Snapshot sheet and every door to it

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.9` · **Size:** medium
**Created:** 2026-12-13 20:24:15 EST · **Closed:** 2026-12-14 06:49:11 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

snapshot_sheet: Build the sheet with its two labelled outcomes, the toasts and retry, and its doors: the `=` editor row, `gs`, the cabinet button, the palette, and a reroute of the old snapshot command. Map `gs` after bob-cli-xs.10.

## Notes

[2026-12-14T11:49:11Z · bob-cli-xt.9] Snapshot sheet lands in bob-plugins: Bob Prose per-note serialized write service (036, api.prose snapshotPreview/snapshotWrite/snapshotBusy, version_kept stderr streaming, plan refresh, api wrapper preserves diffSnapshot), Ledger Tools sheet model+modal+entrypoints (241tr/241ts/241tt: two labelled outcomes, label, task home+change, unchanged handling, toasts, Retry, Shift+Enter, Esc/q/Ctrl-[), doors (= Snapshot row, cabinet +Snapshot button with Retry/Create-reading actions, palette open-prose-snapshot, Command Mode surface row, project-tasks prose reroute, vault vimrc gs next to gb; CodeMirror has no gs of its own). Verified: 201 targeted unit tests pass (10 new), build:check/docs:inventory:check/docs:check (449) pass, e2e self-test passes, bob plugins sync deployed 8 files no -F (ledger-tools 1.187.27, articles 0.6.4, command-mode 0.7.2, project-tasks 1.2.1). Real CLI probe on scratch vault: markdown-only kept in 108ms wall, unchanged rerun writes nothing, note bytes intact. Not run: live Obsidian light/dark screenshots (script scripts/obsidian-prose-snapshots-e2e.cjs ready, needs owned display time). Merged origin/master xt.10 (Changes views) via clean-sync recipe; no -F.

## Dependencies

- **Blocks:** [bob-cli-xt.11](bob-cli-xt.11.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.5](bob-cli-xt.5.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.7](bob-cli-xt.7.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.8](bob-cli-xt.8.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.9/README.md) | [bob-cli-xt.9](bob-cli-xt.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d61306d`](https://github.com/bobs-org/bob-plugins/commit/d61306de7716f61788863816bdfecc5ed4991b0c) | feat(snapshots): add Snapshot sheet with five entry doors and prose reroute | [bob-cli-xt.9](bob-cli-xt.9.md) | 2026-12-14 06:50:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.land][1] | Check follow-ups touching shared Prose Card surfaces | 1 |
| read-by | [agent:bob-cli-xt.9][2] | Need the phase scope and design file | 2 |
| read-by | [agent:ir--code][3] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.9/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
