# Bead: bob-cli-13q.1.6 — Build the Conflict Card, \]c and the red footer chip

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.6` · **Size:** medium
**Created:** 2026-12-22 18:33:40 EST · **Closed:** 2026-12-23 04:44:49 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

card: In bob-plugins, add a small bob-conflicts plugin with the footer alarm, the ]c and [c keys, the Conflict Card and an Obsidian URI, all drawn from Bob's report.

## Notes

[2026-12-23T09:44:40Z · bob-cli-13q.1.6] Handoff to later phases (bob-plugins, plugins/bob-conflicts).

For the note phase: ConflictSource (src/040-source.js) is the only place that runs bob. source.subscribe(listener) returns an unsubscribe function, and source.report.items has the decoded conflicts (path, line, insert, rows, choices). plugin.open({ id }) opens the card on one conflict, and conflictsWhen() formats times. scripts/bob-conflicts-harness.cjs loads the plugin for unit tests. scripts/obsidian-conflicts-e2e.cjs makes real conflicts from two scratch clones.

For the prove phase:
1. Add bob-conflicts to the real plugins.sync allowlist. `bob plugins sync` reports it as not_configured today, so it is not in the live vault yet.
2. Turn it on once per machine under Community plugins.
3. The installed bob (0.10.0+174) has no `bob conflicts`. With it the plugin stays quiet by design, so update bob first.
4. The stopped-sync state is covered by unit tests and the preview, not in a real Obsidian.
5. bob-cli docs/conflicts.md does not link the plugin page yet. Its URL will be https://bobs-org.github.io/reference/plugins/bob-conflicts/ once bob-plugins has landed.

[2026-12-23T09:44:49Z · bob-cli-13q.1.6] Added plugins/bob-conflicts to bob-plugins: footer chip, ]c and [c, Conflict Card, palette commands, obsidian://bob-conflicts link, docs page. Verified: 41 new unit tests; the full unit suite (14117 pass, 0 fail) after catching up with upstream, and the performance suite (62 pass) just before that; build, validate and the full docs gate; preview of 84 pictures in light, dark and forced colors, wide and narrow, with no contrast or overflow faults; a real Obsidian run with real bob in scratch clones (restore, undo byte for byte, restore all, previewed competing edit, stale refusal, keep, recently removed, link, unload). Synced to the vault without force; bob-conflicts itself is skipped until prove adds it to the allowlist. Not run in real Obsidian: the stopped-sync state. One earlier full unit run failed the known CPU guard flake bob-cli-rh; its file then passed 5 of 5 alone.

## Dependencies

- **Depends on:** [bob-cli-13q.1.5](bob-cli-13q.1.5.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.7](bob-cli-13q.1.7.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.8](bob-cli-13q.1.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.6/README.md) | [bob-cli-13q.1.6](bob-cli-13q.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@aa14b61`](https://github.com/bobs-org/bob-plugins/commit/aa14b6147c76b72a07994655ade1d8aaacc999e8) | feat(bob-conflicts): show what sync set aside and answer it with one key | [bob-cli-13q.1.6](bob-cli-13q.1.6.md) | 2026-12-23 04:46:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.12][1] | Need the notes earlier phases left for the drill | 1 |
| read-by | [agent:bob-cli-13q.1.5][2] | Sibling phase notes for the resolve contract | 1 |
| read-by | [agent:bob-cli-13q.1.6][3] | Check the notes before adding mine | 2 |
| read-by | [agent:bob-cli-13q.1.7][4] | See what the previous phase built and noted for the Conflict Card | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.7/README.md

<!-- sase:referenced-by:end -->
