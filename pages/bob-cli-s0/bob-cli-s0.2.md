# Bead: bob-cli-s0.2 — Retire the blank-draft Go To alias and adopt hash\_item\_start

[Bead Pages](../README.md) / [bob-cli-s0](README.md) / bob-cli-s0.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.gd` · **Assignee:** `bob-cli-s0.2` · **Size:** medium
**Created:** 2026-11-29 11:33:09 EST · **Closed:** 2026-11-29 15:02:17 EST
**Plan:** [202611/backslash\_hash\_item\_start\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/backslash_hash_item_start_alias.md)

## Description

mac_capture: route blank-draft backslash through bob's alias path, drop the Go To arm, add the lesson, fixtures, tests, docs, and macOS CI.

## Notes

[2026-11-29T18:14:18Z · bob-cli-s0.2] PROPOSED FOLLOW-UP: trim bob-cli docs/reference/json-outputs.md below its 6000-word cap — docs-check reports 6012 words on this phase and reproduces identically with Mac docs restored to HEAD; tracked by bob-cli-s2 (also proposed on bob-cli-s1.4).

[2026-11-29T20:02:17Z · bob-cli-s0.2--4] Verification: Athena Swift 6.0.3 `swift build --build-tests && swift test` passed (2,930 tests, 1 skipped). Exact-SHA macOS CI passed for snapshot b47e08abceb7660b736729ea3db449f11a85c844 (run 46301091018), including formatter lint, build/tests, launch smoke test, and install/reinstall. `sase bead epic-symbols bob-cli-s0.2` reported no entries. Preserved the recorded bob-cli-s2 docs-check 6012/6000 clean-base issue.

## Dependencies

- **Depends on:** [bob-cli-s0.1](bob-cli-s0.1.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s0.2.md) | [bob-cli-s0.2](bob-cli-s0.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5858e60`](https://github.com/bobs-org/bob-cli/commit/5858e607e01f86d0fcec86b714ab87558149f04b) | docs(capture): describe item-start backslash hash alias | [bob-cli-s0.2](bob-cli-s0.2.md) | 2026-11-29 14:13:10 EST |
| bob-mac-capture | [`bob-mac-capture@f3f21d6`](https://github.com/bobs-org/bob-mac-capture/commit/f3f21d67aa6bdb40db03ba1cfd7eb929a5e509b2) | feat(capture): retire blank-draft Go To backslash arm | [bob-cli-s0.2](bob-cli-s0.2.md) | 2026-11-29 14:13:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s0.2--1][1] | Need the phase scope, notes, status, and linked design to finish the assigned work | 1 |
| read-by | [agent:bob-cli-s0.land--2][2] | Re-read the closed Mac restoration phase and the historical s0.2 budget proposal note before epic closure | 1 |
| read-by | [agent:bob-cli-s0.land--3][2] | Review both closed phase records and every phase note before epic closeout | 1 |
| read-by | [agent:bob-cli-s0.land--4][2] | Review the second closed phase and every note for epic closeout | 1 |
| read-by | [agent:bob-cli-s0.land--5][2] | Review second closed phase and all its notes before epic closeout | 1 |
| read-by | [agent:bob-cli-s0.land--6][2] | Re-read the epic, all direct descendants, and bob-cli-s2 with their notes before closure | 1 |
| read-by | [agent:bob-cli-s0.land--7][2] | Review the second closed phase, all notes, and deferred docs-budget proposal | 1 |
| read-by | [agent:bob-cli-s0.land--8][2] | Re-read the epic, both closed descendants with all notes, and the resolved budget proposal before closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s0.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s0.land.md

<!-- sase:referenced-by:end -->
