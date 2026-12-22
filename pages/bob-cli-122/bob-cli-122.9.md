# Bead: bob-cli-122.9 — Follow and answer apollo runs from Obsidian

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.9` · **Size:** medium
**Created:** 2026-12-21 16:10:20 EST · **Closed:** 2026-12-21 20:01:56 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

agent_card: name the machine on agent chips and the Agent Card, and send gate answers to that machine's gateway with one pairing per gateway.

## Notes

[2026-12-22T01:01:01Z · bob-cli-122.9] PROPOSED FOLLOW-UP: finish the bob-ledger-tools 1.189.0 deploy to the apollo vault — bob plugins sync refuses it because ~/bob holds the uncommitted phase .4 build from bob-cli_11 (stamp 0afb53a, 2026-12-21T23:41:27Z), whose bytes are in no commit. I compared that build with bob-plugins HEAD minus f2efd950 and they match, so HEAD already contains all of its work. No -F was used. After this phase is committed, sync from a clean checkout; docs/develop/deployment.md allows -F for a clean commit when the deployed bytes are in no commit. Until then apollo shows the old chips and card. bob-sase 0.2.1 and bob-navigation-hotkeys 2.119.1 are deployed there.

[2026-12-22T01:01:09Z · bob-cli-122.9] PROPOSED FOLLOW-UP: bob-plugins scripts/test-plugin-bundle-budgets.cjs fails for bob-sase — bundle is 93,150 bytes against a ceiling of 81,958; clean HEAD d838d338 already fails at 93,002 bytes. Shrink the bundle or re-baseline the ceiling.

[2026-12-22T01:01:16Z · bob-cli-122.9] PROPOSED FOLLOW-UP: bob-plugins scripts/test-editor-update-cpu-performance.cjs case "task-structure providers cache forests and update only dirty visible lines" fails at line 1872, assert.ok(anatomyRoles.has("link")) — same failure on clean HEAD d838d338. It is an assertion on roles, not a timing miss.

[2026-12-22T01:01:24Z · bob-cli-122.9] PROPOSED FOLLOW-UP: bob-docs gen --check reports docs/reference/glossary.md and docs/develop/decisions.md out of date in bob-cli — sase/memory changed in 203dbe4ad without a matching docs-gen; run just docs-gen. docs-check stops earlier on word budgets: capture-panel.md 6022 (bob-cli-wt), bob-navigation-hotkeys.md 6026 (bob-cli-rs) and bob-ledger-tools.md 6029 (bob-cli-zb); this phase changed only version cells in the two plugin pages.

[2026-12-22T01:01:35Z · bob-cli-122.9] PROPOSED FOLLOW-UP: on mobile, gate text for a run on a non-default machine still points at Telegram — mobile cannot read the Bob config, so agents.machines is unavailable and the card keeps its old wording. Decide whether to carry the machine list into the vault.

[2026-12-22T01:01:56Z · bob-cli-122.9] Agent chips, the Agent Card header, the agents dash and task-link mark tooltips name the assigned machine (dispatch_host; missing means the default machine). host stays the observed machine. Stale sightings read "Checking apollo · seen 4m ago". Gate reads and answers go to agents.machines[].gateway_url; agent_card.gateway_url is a fallback for the default machine only, and an unknown or unconfigured machine fails closed with a message naming it. Credentials are stored one per gateway URL in device-local storage; the old single credential becomes the default machine pairing on first read and is cleared only after the new record reads back. The Pair command lists every machine with its status.

Also fixed a phase .4 bug in the shared machine pill fragment: parseYaml shadowed itself and threw, so the bob-sase recipe card never showed a machine pill. Corrected a broken task-link-marks link in docs/agent-chips.md.

Verified: gateway, card, chips, dash, task-link marks and bob-sase suites pass. Full bob-plugins unit suite (783 files) passes except the bob-sase bundle ceiling, which also fails on clean HEAD, and test-ledger-tools-task-tags.cjs, which timed out here on a cold cargo compile; in a standalone copy its other 16 cases passed, and I compared the parity output by hand with the installed bob. Perf suite: 13 of 14 files pass; the other fails the same way on clean HEAD. build-plugins --check, manifest validation, docs inventory, strict docs build and link check pass; docs-check as a whole stops on word budgets that this phase did not change. Rendered in headless Chrome with the real bundle and CSS. NOT exercised: a live gateway, a real pairing or migration, or real Obsidian; that is for bob-cli-122.11.

Rollout markers: bob-ledger-tools 1.189.0, bob-sase 0.2.1, bob-navigation-hotkeys 2.119.1. The last two are deployed to the apollo vault. bob-ledger-tools is NOT deployed: sync refused to replace the uncommitted phase .4 build, and -F was not used (see follow-up note).

Overlap: this covers the plugin side of the open ^configure-sase-gateway task. Bryan still needs to set gateway_url for apollo under agents.machines and pair it once per device.

## Dependencies

- **Blocks:** [bob-cli-122.11](bob-cli-122.11.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.2](bob-cli-122.2.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.4](bob-cli-122.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md) | [bob-cli-122.9](bob-cli-122.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ab73836`](https://github.com/bobs-org/bob-plugins/commit/ab73836a049fa041f970edf959daf94c113e123b) | feat(agents): name the machine on agent chips and route gate answers to it | [bob-cli-122.9](bob-cli-122.9.md) | 2026-12-21 20:02:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.11][1] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.7][2] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][3] | Confirm closed state | 4 |
| read-by | [agent:bob-cli-12d.1.2][4] | Check its follow-up about an unfinished plugin deploy before syncing bob-ledger-tools | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.2/README.md

<!-- sase:referenced-by:end -->
