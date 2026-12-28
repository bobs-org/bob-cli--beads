# Bead: bob-cli-195.1.8 — Turn the label on and check every route

[Bead Pages](../README.md) / [bob-cli-195.1](bob-cli-195.1.md) / bob-cli-195.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.8` · **Size:** small
**Created:** 2026-12-27 23:04:04 EST · **Closed:** 2026-12-28 12:11:21 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

## Description

turn_on: once every machine runs the new bob and plugins, commit the closed after settings to the chezmoi config, describe the label, and check each closing route from end to end.

## Notes

[2026-12-28T15:30:55Z · bob-cli-195.1.8] Progress (2026-12-28 15:31Z): (1) Authored decisions:closed-after-links-close-the-waiting-task, regenerated AGENTS.md/CLAUDE.md/sase/memory/README.md/sase/memory/decisions.md/docs/develop/decisions.md, and passed BOB_BIN=$HOME/.cargo/bin/bob just docs-check (all gates, 449 passed, 1 skipped). Declared for commit in bob-cli with bead_action=keep. (2) Verified all close-after routes in an isolated throwaway vault on athena with bob 0.10.0+333.gd0d1c4a and the real chezmoi bob/config.yml + both new settings (relations describe/list, capture ! dry/live/same-minute/dependent-freed/held-byte-identical, reconcile leaves reopened open, Pomodoro x!1, agents accept dry accept_message + live, task close-after recorded minute + idempotent second run, implemented by replacement hold-then-close, cancel leaves open and names waiting task, ref create -R labels work report and keeps question plain, capture-complete before-adding sentences). Verified bob-plugins 1054c0df (build:check, 172 close-after/label/Agent Card tests, byte-identical vectors across all 3 plugins, byte-identical synced bundles on athena, apollo, and mac) and bob-mac-capture 16060aa9 (4/4 CaptureRelationCloseAfterTests on athena; ~/Applications/Bob Mac Capture.app running commit 16060aa9 on mac). (3) Host currency status: athena is 100% current (bob 0.10.0+333.gd0d1c4a + all 3 plugins); apollo plugins are current, bob is 0.10.0+332.gdfed65d (~/projects/github/bobs-org/bob-cli already at d0d1c4a47, needs env -u CARGO_TARGET_DIR -u CARGO_BUILD_BUILD_DIR just install once apollo has >=13 GiB free RAM); mac plugins are current, bob is 0.10.0+330.g1108674, waiting on Mac build CI run 52320816633 (d0d1c4a47, in Build step). chezmoi config.yml and live vault are untouched until bob-host-currency exits 0 on all three hosts.

[2026-12-28T15:45:32Z · bob-cli-195.1.8--1] Progress (2026-12-28 15:46Z): Mac build CI run 52320816633 succeeded and published d0d1c4a47 to mac-builds; mac is now current (bob 0.10.0+333.gd0d1c4a + all 3 plugins), joining athena (bob 0.10.0+333.gd0d1c4a + all 3 plugins). Only apollo remains behind (bob 0.10.0+332.gdfed65d; all 3 plugins current). apollo currently has ~3.6 GiB MemAvailable (0B swap, earlyoom active) while an unrelated dev-2z.1.1--1 pytest holds ~17 GiB and two bob_cli compiles wait in apollo-rustc-queue for 13 GiB. Staging a weight-0 monitor to wait until apollo has >= 13 GiB MemAvailable and no running rustc (or bob already includes d0d1c4a47), then install bob on apollo, verify bob-host-currency exits 0 on all 3 hosts, enable both settings in chezmoi, apply on all 3 hosts, run bob relations describe, verify bob relations list, and close bob-cli-195.1.8.

[2026-12-28T17:11:21Z · bob-cli-195.1.8--4] Completed turn_on rollout across apollo, athena, and mac: (1) Verified scripts/dev/bob-host-currency exited 0 on all three hosts (athena and apollo on bob 0.10.0+334.g34d1ae7, mac on bob 0.10.0+333.gd0d1c4a; all three plugin markers closeAfterLinkMessage, showCloseAfterMessage, and finishCloseAfter current on all three hosts). (2) Landed decisions:closed-after-links-close-the-waiting-task in bob-cli (34d1ae7c6) and both settings (highlights.report_task_relation: closed after and relations.close_after_labels: [closed after] with plan comments) in chezmoi (6dbaf56c on origin/master), passing YAML validation, just lint-keep-sorted, and bashunit bob_research_capture_test.sh (31/31). (3) Applied chezmoi update -a --force on apollo, athena, and mac; verified both keys live in ~/.config/bob/config.yml with zero warnings on all three hosts. (4) Executed the sole live vault write: bob relations describe "closed after" "It is finished once the other task is." (~/bob/.bob/relations/apollo.jsonl) and verified bob relations list shows closed after with ✓ completes later, ⇄ closes, and "It is finished once the other task is." (0 undescribed) on apollo, athena, and mac. (5) Throwaway-vault end-to-end checks for every close-after route, bob-plugins tests/bundles, and bob-mac-capture tests/app verified in Note #1; existing reports untouched; no --epic-symbol entries for bob-cli-195.1.8.

## Dependencies

- **Depends on:** [bob-cli-195.1.3](bob-cli-195.1.3.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-195.1.6](bob-cli-195.1.6.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-195.1.7](bob-cli-195.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.8.md) | [bob-cli-195.1.8](bob-cli-195.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`34d1ae7`](https://github.com/bobs-org/bob-cli/commit/34d1ae7c62473d23bab4d82a214a1f422655b6f3) | docs(memory): record the close-after rule and its limits | [bob-cli-195.1.8](bob-cli-195.1.8.md) | 2026-12-28 10:33:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-195.1.8--3][1] | Verify full scope, notes, and acceptance criteria for bob-cli-195.1.8 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.8.md

<!-- sase:referenced-by:end -->
