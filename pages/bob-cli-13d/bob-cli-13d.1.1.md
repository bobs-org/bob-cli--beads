# Bead: bob-cli-13d.1.1 — GMAIL contract, Rust evaluator, bob freshness and bob walks

[Bead Pages](../README.md) / [bob-cli-13d.1](bob-cli-13d.1.md) / bob-cli-13d.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.md) · **Assignee:** `bob-cli-13d.1.1` · **Size:** medium
**Created:** 2026-12-22 14:21:38 EST · **Closed:** 2026-12-22 15:45:05 EST
**Plan:** [202612/gmail\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md)

## Description

contract: write the GMAIL rules and shared GM vectors, add the Rust overlay, order, counts and schema 17 output to bob freshness, and teach bob walks and the docs the tenth group.

## Notes

[2026-12-22T20:44:35Z · bob-cli-13d.1.1] PROPOSED FOLLOW-UP: update docs/freshness.md once bob-ledger-tools ships GMAIL — two statements describe the interim state: the §4 namespace paragraph ("Namespace v14 has no GMAIL group") and the 2026-12-22 rollout-log entry ("The Obsidian walk still shows them in their base tiers"). The ledger phase edits only bob-plugins, so the rollout phase or the land agent must change these in bob-cli.

[2026-12-22T20:44:45Z · bob-cli-13d.1.1] PROPOSED FOLLOW-UP: rustc warns that staged_note_index is an ambiguous glob import in src/native/capture/note_graph_facts.rs:195 and will become a hard error in a future Rust release (rust-lang/rust#114095) — this phase did not touch that file; an explicit import in src/native/capture/mod.rs fixes it.

[2026-12-22T20:44:53Z · bob-cli-13d.1.1] For the ledger phase: copy tests/fixtures/freshness_gmail/vectors.json byte-for-byte. On GMAIL rows mail.reply is true only for a row confirmed before that has a newer reply; it is false on a never-confirmed Ready row even when turn is yours, matching gmailTasksClassify. The reply wire, else the first wire, names the row.

[2026-12-22T20:45:05Z · bob-cli-13d.1.1] GMAIL walks between PRE and NEW in bob freshness (schema 17) and bob walks (schema 1). Verified: GM1-GM18 through a real scan; S8/S9 in tests/cli/walks.rs; tests/cli/freshness.rs including a new GMAIL end-to-end test; an overlay-off test proving walk, due, state counts and decide do not change. Full suite 17,229 passed, 0 failed (6 ignored); cargo fmt --check, just lint and just docs-check pass. Read-only on the real vault, old bob vs new build, today and at BOB_NOW 2026-12-29 and 2027-01-20: same rows, base_tier equals the old tier on every row, same decide/state/due_on; 2 stale email tasks move to GMAIL at each future date, none are due today. Not checked: Obsidian, which gets the group in the ledger phase.

## Dependencies

- **Blocks:** [bob-cli-13d.1.2](bob-cli-13d.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13d.1.3](bob-cli-13d.1.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13d.1.4](bob-cli-13d.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13d.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.1/README.md) | [bob-cli-13d.1.1](bob-cli-13d.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`78ffda2`](https://github.com/bobs-org/bob-cli/commit/78ffda25fd1d548aa6214475d60ef2026c3049a3) | feat(freshness)!: walk due email tasks in a GMAIL group before NEW | [bob-cli-13d.1.1](bob-cli-13d.1.1.md) | 2026-12-22 15:46:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.land--4][1] | Check the GMAIL rollout order before deploying ledger-tools from master | 1 |
| read-by | [agent:bob-cli-13d.1.1][2] | Re-check phase notes before closing | 2 |
| read-by | [agent:bob-cli-13d.1.2][3] | See what the contract phase landed and its notes | 1 |
| read-by | [agent:bob-cli-13d.1.4][4] | Learn what phase 1 delivered and its notes | 1 |
| read-by | [agent:bob-cli-13d.1.5][5] | Learn what earlier phases landed and any follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-129.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.5/README.md

<!-- sase:referenced-by:end -->
