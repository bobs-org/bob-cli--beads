# Bead: bob-cli-13d.1.2 — Navigation Hotkeys understands GMAIL rows

[Bead Pages](../README.md) / [bob-cli-13d.1](bob-cli-13d.1.md) / bob-cli-13d.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.md) · **Assignee:** `bob-cli-13d.1.2` · **Size:** small
**Created:** 2026-12-22 14:21:38 EST · **Closed:** 2026-12-22 16:15:56 EST
**Plan:** [202612/gmail\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md)

## Description

nav: teach the walk, group jumps, notices and keep rules about gmail rows and their base group, before anything produces such rows.

## Notes

[2026-12-22T21:15:41Z · bob-cli-13d.1.2] For the ledger phase: Navigation Hotkeys 2.122.0 reads these queue-entry fields on GMAIL rows: tier "gmail", baseTier, and mail {who, turnSince, reply} (camelCase; reply false on a never-confirmed Ready row). Export helper reviewEntryAnswerTier(entry) returns baseTier, else tier. When reviewEntryView returns a view, nav prints its detail and actionHint as given, so that view must supply the lane hint for a pending/next base. Nav fallback wording (src/472-review-gmail-rows.js) matches the Rust phrase, including "in NEXT"/"in WIP". The red data-attention-tier="gmail" rule in nav styles.css is NOT added here; the plan gives it to the ledger phase.

[2026-12-22T21:15:48Z · bob-cli-13d.1.2] PROPOSED FOLLOW-UP: scripts/test-ledger-tools-task-tags.cjs in bob-plugins can time out on a cold bob-cli build — it runs "cargo run -- tags -f json" with a 300 s limit; it hit ETIMEDOUT once while docs:check was also compiling bob-cli, then passed on rerun (272 s). Using an installed or prebuilt bob would remove the race.

[2026-12-22T21:15:56Z · bob-cli-13d.1.2] Navigation Hotkeys 2.122.0 handles GMAIL rows: group ring and commitments between PRE and NEW, answers follow baseTier, fallback notice wording, journal records gmail. Verified in bob-plugins: 13 new tests compare Alt+F, Ctrl+Alt+F, Alt+N, Ctrl+Enter, the decay card and Alt+P for all five base groups against the same row outside GMAIL and against rows with no base group; four reverted-code mutants each fail them. Unit suite 13661 tests: 13651 passed, 9 skipped, 1 cargo-build timeout in test-ledger-tools-task-tags that passed on rerun. Perf 57/57, build:check, manifests and docs:check pass. Deployed with bob plugins sync -p bob-navigation-hotkeys, no -F; vault files match the build. Not checked: live Obsidian, since no ledger emits gmail rows yet. bob-sase and bob-snippets also differ from the vault; left alone.

## Dependencies

- **Depends on:** [bob-cli-13d.1.1](bob-cli-13d.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13d.1.4](bob-cli-13d.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13d.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.2/README.md) | [bob-cli-13d.1.2](bob-cli-13d.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@491886b`](https://github.com/bobs-org/bob-plugins/commit/491886b7ed4e30ccde011ccf2db05446aad79371) | feat(navigation): walk GMAIL review rows with their base group's keys | [bob-cli-13d.1.2](bob-cli-13d.1.2.md) | 2026-12-22 16:16:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.land--4][1] | Check the GMAIL rollout order before deploying ledger-tools from master | 1 |
| read-by | [agent:bob-cli-13d.1.2][2] | Confirm the close was recorded | 3 |
| read-by | [agent:bob-cli-13d.1.4][3] | Learn what phase 2 delivered and its notes | 2 |
| read-by | [agent:bob-cli-13d.1.5][4] | Learn what earlier phases landed and any follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-129.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.5/README.md

<!-- sase:referenced-by:end -->
