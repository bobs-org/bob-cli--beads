# Bead: bob-cli-13d.1.4 — Ledger Tools evaluator, live mail facts and review footer

[Bead Pages](../README.md) / [bob-cli-13d.1](bob-cli-13d.1.md) / bob-cli-13d.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.md) · **Assignee:** `bob-cli-13d.1.4` · **Size:** medium
**Created:** 2026-12-22 14:21:40 EST · **Closed:** 2026-12-22 17:22:10 EST
**Plan:** [202612/gmail\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md)

## Description

ledger: apply the GMAIL overlay in the Obsidian queue, keep it current as mail changes, paint the footer group, and publish freshness namespace v15.

## Notes

[2026-12-22T22:21:47Z · bob-cli-13d.1.4] PROPOSED FOLLOW-UP: bob-plugins scripts/preview-walker-footer.cjs fails 12 n-create checks on the clean base — at 491886b7, before this phase, every width and theme reports "n-create next arm contrast is 2.12:1 / 2.64:1" and "n-create next arm is not a dashed creation target". Same 12 failures after this phase, none new. Either the links-panel creation arm lost its dashed style or the fixture is out of date.

[2026-12-22T22:21:54Z · bob-cli-13d.1.4] PROPOSED FOLLOW-UP: bob-plugins docs:check can fail on a busy Apollo without any docs problem — tools/docs/bob_docs/sandbox.py in bob-cli gives cargo build --bin bob 600 s, and the time spent waiting for the host-wide compile slot counts against it (failed twice here; passed with BOB_CLI_DIR set to a checkout that already had bob built). Also docs/bob-ledger-tools.md now sits just under its 6000-word cap, so the next addition needs a split.

[2026-12-22T22:22:02Z · bob-cli-13d.1.4] For rollout: already deployed from the uncommitted bob-cli_17 build with bob plugins sync, no -F (2026-12-22T22:04Z): bob-ledger-tools 1.194.0 and bob-navigation-hotkeys 2.122.1, plus bob-sase and bob-snippets, whose vault copies were behind the repo. Every overwritten file matches a commit in history; backups are in ~/.local/state/bob-cli/plugin-backups/20261222-170403. Reload Obsidian before the live check; nothing was checked in a live Obsidian in this phase. api.freshness.rank follows the walk, so rotten.md sections sorted by rank list email tasks earlier; section membership is unchanged. Known gap: creating a second note with the same name as a bare [[name]] mail link is noticed only at the next queue rebuild.

[2026-12-22T22:22:10Z · bob-cli-13d.1.4] GMAIL overlay, live mail updates, footer group and freshness v15 are done in bob-plugins (bob-ledger-tools 1.194.0, bob-navigation-hotkeys 2.122.1). Verified: GM1-GM18 through the real memo from a byte-equal fixture copy, S8/S9, overlay off and failed lookup, reply mid-walk without re-evaluating notes, child bullets added/kept/removed, unread and failed reads, mobile and hidden pill, projected counts, answer chip, count fallbacks. test:unit passed except the known cold-cargo timeout in test-ledger-tools-task-tags.cjs, which passed 17/17 on a warm rerun; test:perf 57/57; validate and docs:check pass (docs:check with BOB_CLI_DIR set, see follow-up). Footer looked at in Chromium in light and dark at 1100, 700 and 460 px. Deployed without -F; vault files match the build. Not checked in a live Obsidian: that is the rollout phase.

## Dependencies

- **Depends on:** [bob-cli-13d.1.1](bob-cli-13d.1.1.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13d.1.2](bob-cli-13d.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13d.1.5](bob-cli-13d.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13d.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.4/README.md) | [bob-cli-13d.1.4](bob-cli-13d.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@0d00aef`](https://github.com/bobs-org/bob-plugins/commit/0d00aeff8dbd6b05328029439c7a9c1dcc4c9f9f) | feat(bob-ledger-tools): walk due email tasks in a GMAIL group before NEW | [bob-cli-13d.1.4](bob-cli-13d.1.4.md) | 2026-12-22 17:23:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.land--4][1] | Check the GMAIL rollout order before deploying ledger-tools from master | 1 |
| read-by | [agent:bob-cli-13d.1.4][2] | Check notes and status before closing | 3 |
| read-by | [agent:bob-cli-13d.1.5][3] | Learn what earlier phases landed and any follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-129.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.5/README.md

<!-- sase:referenced-by:end -->
