# Bead: bob-cli-s9.6 — Retirement step for renamed or removed Bob plugins

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.6` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-11-30 11:30:28 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

plugins-retire: add a retired-plugins manifest to bob-plugins and teach bob plugins sync to back up and remove stamped retired plugin folders and their community-plugins.json entries, with dry-run preview, additive JSON, and updated help and docs.

## Notes

[2026-11-30T16:14:06Z · bob-cli-s9.6] PROPOSED FOLLOW-UP: Mac still has stamped leftover /Users/bbugyi/bob/.obsidian/plugins/bob-copy-chips; after bob-cli and bob-plugins land, bob plugins sync on Mac retires it (Bryan checklist item 7 becomes automatic). Athena already has no copy-chips leftover; live dry-run there was a no-op for retirement plus two stamp refusals from bob-cli_17 uncommitted bob-ledger-tools and bob-mail (never -F).

[2026-11-30T16:27:30Z · bob-cli-s9.6--1] PROPOSED FOLLOW-UP: just check fails on clean HEAD via native::meetings::tests::row_badge_decodes_without_a_journal_entry (tests.rs:840, NoMeeting: Google event is not in the vault journal). 2026-11-23 fixture is outside the real-clock 7-day window since 2026-11-30. Already tracked by bob-cli-s7. Plugin retirement work does not touch meetings; reproduced on stashed clean HEAD.

[2026-11-30T16:30:28Z · bob-cli-s9.6--1] Closed by explicit `sase stitch create -B close` after create_commit landed 84f1793a ("feat(plugins): retire stamped leftover plugin folders on sync"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-s9.6` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.6.md) | [bob-cli-s9.6](bob-cli-s9.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`84f1793`](https://github.com/bobs-org/bob-cli/commit/84f1793ac31687fa8417a268647ca0813a28ec43) | feat(plugins): retire stamped leftover plugin folders on sync | [bob-cli-s9.6](bob-cli-s9.6.md) | 2026-11-30 11:29:47 EST |
| bob-plugins | [`bob-plugins@749e4ee`](https://github.com/bobs-org/bob-plugins/commit/749e4eee5cf29f9498e24e155ee8aaa167f453a6) | feat(plugins): list bob-copy-chips in retired-plugins.json | [bob-cli-s9.6](bob-cli-s9.6.md) | 2026-11-30 11:30:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.6--1][1] | Need the phase scope, design file, notes, and DECISIONS before repairing check failure | 1 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.6.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
