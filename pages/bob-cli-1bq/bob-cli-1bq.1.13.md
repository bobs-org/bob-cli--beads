# Bead: bob-cli-1bq.1.13 — The idea note setting

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.13` · **Size:** medium
**Created:** 2026-12-31 13:25:49 EST · **Closed:** 2027-01-01 18:37:06 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

settings: in both repos, add an Idea note row to the = settings editor that previews the moves, then turns the pair on or off through bob ideas.

## Notes

[2027-01-01T23:36:08Z · bob-cli-1bq.1.13] PROPOSED FOLLOW-UP: Two bob-plugins prose task band tests fail since the year changed — scripts/test-navigation-prose-task-band.cjs "scope helpers: empty copy, key label, close badges, done/ paths" and "closed rows wear close badges and Archived, and stay full contrast" expect "Done Dec 14" but get "Done Dec 14, 2026" now that the clock says 2027. Both fail the same way on clean base 5c688987; the tests should pin the clock.

[2027-01-01T23:36:20Z · bob-cli-1bq.1.13] PROPOSED FOLLOW-UP: The bob-plugins task-tags fallback fixture is out of date — scripts/test-ledger-tools-task-tags.cjs "the fallback fixture matches bob-cli output for the three-reserved config" fails because bob tags now describes #agent as "Hand to a SASE agent · links it into today" (bob-cli d536b97c1, 2026-12-27) and the fixture still says "Ask Bob to hand this task to a SASE agent". Not caused by this phase, which touches neither side; update the fixture and any plugin fallback copy.

[2027-01-01T23:36:32Z · bob-cli-1bq.1.13] Flake seen again: scripts/test-task-status-cycler-today-links.cjs:435 "a pane that opens before the vault write takes the edit itself" failed in one full unit run and in 1 of 6 parallel reruns; the plugin is untouched here. Already recorded on bob-cli-1bq.1.9 and bob-cli-19n.1.11.

[2027-01-01T23:36:42Z · bob-cli-1bq.1.13] PROPOSED FOLLOW-UP: Look at the idea note confirm stage in real Obsidian — the = editor stage was tested with the fake DOM and with the built bob on a scratch vault, but this machine (apollo) has no Obsidian or Xvfb, so nobody has seen it drawn. It reuses existing stage CSS classes.

[2027-01-01T23:37:06Z · bob-cli-1bq.1.13] The = editor has an Idea note row in both repos; it previews and then runs bob ideas enable/disable, and is locked with a reason where no task may move. bob-cli: sase tool run check passed, just docs-check passed. bob-plugins: build check, docs:check (against this bob-cli tree) and test:perf passed; test:unit 16046 of 16059 pass with 4 failures, none from this phase: 2 year-rollover tests (same on clean base), 1 stale tags fixture (bob-cli d536b97c1), 1 known flake. Built bob plus the plugin reader checked both directions on a scratch vault. bob plugins sync deployed bob-ledger-tools without -F. Not seen in real Obsidian (none on apollo).

## Dependencies

- **Depends on:** [bob-cli-1bq.1.11](bob-cli-1bq.1.11.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.14](bob-cli-1bq.1.14.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.9](bob-cli-1bq.1.9.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.13/README.md) | [bob-cli-1bq.1.13](bob-cli-1bq.1.13.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4ae435d`](https://github.com/bobs-org/bob-cli/commit/4ae435d3085f506a02ed91249aa19036af4d161f) | feat(idea-notes): report the idea note as a settings row | [bob-cli-1bq.1.13](bob-cli-1bq.1.13.md) | 2027-01-01 18:38:34 EST |
| bob-plugins | [`bob-plugins@9e2d447`](https://github.com/bobs-org/bob-plugins/commit/9e2d44760678d853fde5a8d76e2e848a52f0bccf) | feat(ledger-tools): turn an idea note on or off from the settings editor | [bob-cli-1bq.1.13](bob-cli-1bq.1.13.md) | 2027-01-01 18:46:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.12][1] | See whether the mover fixes group headings and due rule | 1 |
| read-by | [agent:bob-cli-1bq.1.13][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-1bq.1.14][3] | See sibling phase notes before drilling | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
