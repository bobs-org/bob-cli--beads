# Bead: bob-cli-15t.1.4 — Teach navigation notices and task cards about REVIEW

[Bead Pages](../README.md) / [bob-cli-15t.1](bob-cli-15t.1.md) / bob-cli-15t.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-15t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-15t.plan.md) · **Assignee:** `bob-cli-15t.1.4` · **Size:** small
**Created:** 2026-12-24 11:17:32 EST · **Closed:** 2026-12-24 15:05:38 EST
**Plan:** [202612/needs\_review\_lane\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/needs_review_lane_1.md)

## Description

review_notices: keep PENDING and REVIEW counts right in release and pause notices, and show REVIEW on the task card's lane chip.

## Notes

[2026-12-24T20:05:08Z · bob-cli-15t.1.4] PROPOSED FOLLOW-UP: two known test failures seen again on apollo, both already tracked, neither from this phase — (1) bob-cli-12q: "a pane that opens before the vault write takes the edit itself" failed 9 of 50 runs with this change and 10 of 50 on clean bob-plugins 858d5ba2, run side by side, so it is a more frequent flake than the bead says; the test loads only task-status-cycler. (2) bob-cli-10f: the task-tags parity test hit its 300 s cargo limit because bob-cli was not built in this workspace and the host compile queue was full.

[2026-12-24T20:05:18Z · bob-cli-15t.1.4] HANDOFF: bob-navigation-hotkeys 2.129.0 is deployed to the vault. Code: src/229-review-lane.js; readLaneBudgets(app, targets, path) now reads the counts and the REVIEW membership in one step, before any prompt or write. A notice reads, for example, "→ Ready · 1 task · NEXT 12/15 · REVIEW 40/8 · 🔴 · walk them with ]a · PENDING 7/10". The Task Card REVIEW chip has a light blue tint because READY is also blue in this vault. NOT CHECKED: nothing ran in a real Obsidian (apollo has none); the chip colors were looked at only in a Chromium render of the plugin CSS with stand-in light and dark theme colors. npm run docs:check passed lint through search smoke, but its last three gates (tutorial, CLI media, docs unit tests) need a bob build that never got a compile slot.

[2026-12-24T20:05:38Z · bob-cli-15t.1.4] Release, start, and pause notices now adjust PENDING and REVIEW separately, naming REVIEW only when one of its tasks moved, and the Task Card's lane chip says REVIEW for a returned [/] task. With an older or missing ledger-tools API they behave as before. bob-navigation-hotkeys 2.129.0 is deployed with bob plugins sync (no force; vault bytes match the build). Verified on bob-plugins 858d5ba2: build check and validate 15/15 pass; perf suite 66/66; unit suite 14,455 pass, 9 skipped, 2 fail, both already tracked (bob-cli-12q, which fails as often on the clean base, and bob-cli-10f, a cargo timeout). 17 new tests cover releasing one returned task, mixed selections, Task Links, the Task Card, start, pause, an older API, and an unavailable count; one more checks the helpers against the real ledger-tools API. docs:check passed lint through search smoke; its last three gates need a bob build that never got a compile slot. Not checked in a real Obsidian.

[2026-12-24T20:06:12Z · bob-cli-15t.1.4] CORRECTION to the close note: the new file scripts/test-navigation-review-lane.cjs has 15 tests, not 17, plus the one added to scripts/test-ledger-tools-review-lane.cjs.

## Dependencies

- **Depends on:** [bob-cli-15t.1.2](bob-cli-15t.1.2.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15t.1.5](bob-cli-15t.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-15t.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.4/README.md) | [bob-cli-15t.1.4](bob-cli-15t.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b5b60dc`](https://github.com/bobs-org/bob-plugins/commit/b5b60dc40a97a5dcfdb0bbed95408d0cd76b3a51) | feat(nav): count returned tasks in REVIEW in lane notices | [bob-cli-15t.1.4](bob-cli-15t.1.4.md) | 2026-12-24 15:07:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15t.1.3][1] | See whether phase .4 overlaps my files | 1 |
| read-by | [agent:bob-cli-15t.1.4][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-15t.1.5][3] | Need notes and outcome of the earlier phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.5/README.md

<!-- sase:referenced-by:end -->
