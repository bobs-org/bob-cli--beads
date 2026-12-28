# Bead: bob-cli-19i.1.2 — The walk keys understand REF and pass reports about to close

[Bead Pages](../README.md) / [bob-cli-19i.1](bob-cli-19i.1.md) / bob-cli-19i.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.md) · **Assignee:** `bob-cli-19i.1.2` · **Size:** medium
**Created:** 2026-12-28 11:12:57 EST · **Closed:** 2026-12-28 12:38:18 EST
**Plan:** [202612/ref\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_review_group.md)

## Description

nav: teach Navigation Hotkeys the ref tier before Ledger Tools sends it, and stop an answer from landing on a likely closing report when another landing is available.

## Notes

[2026-12-28T17:37:52Z · bob-cli-19i.1.2] PROPOSED FOLLOW-UP: bob-plugins task-tags parity test fails on the clean base — scripts/test-ledger-tools-task-tags.cjs expects the old #agent description; already tracked by bob-cli-18x

[2026-12-28T17:38:05Z · bob-cli-19i.1.2] HANDOFF for ledger (bob-cli-19i.1.4): nav accepts tier "ref" with baseTier; its fallback landing words live in 472b-review-ref-rows.js (TICKLER keeps its older "back since Dec 20" wording, used only when reviewEntryView is missing). closeAfter.closing(tasks) returns [{path, blockId}] and closeAfter stays v1 (feature-detect). The nav bundle is about 5 KB under its size ceiling, and docs/bob-navigation-hotkeys.md is at its 6000-word cap. Run docs:check with BOB_BIN=$(which bob) when cargo is queued.

[2026-12-28T17:38:18Z · bob-cli-19i.1.2] Navigation Hotkeys knows the ref tier (recognition, commitments, [S/]S ring after REVIEW, cyan s mark, fallback words) and a Done answer passes over likely closing reports once, using the new closeAfter.closing hint. Verified in bob-plugins: npm run validate, docs:check, build:check, 43 new REF and pass-over tests, close-after tests, walk-landing tests, bundle budgets. Full unit suite passes except the task-tags parity test, which predates this work (bob-cli-18x). Two timing suites (taskLinks and editor-update CPU) exceed their limits on this busy host on the clean base too. Deployed both plugins with bob plugins sync.

## Dependencies

- **Blocks:** [bob-cli-19i.1.4](bob-cli-19i.1.4.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19i.1.5](bob-cli-19i.1.5.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19i.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.2/README.md) | [bob-cli-19i.1.2](bob-cli-19i.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@229b939`](https://github.com/bobs-org/bob-plugins/commit/229b939a4aa36e1b15720901ea2666c63a760e8e) | feat(navigation): walk the REF group and pass over reports about to close | [bob-cli-19i.1.2](bob-cli-19i.1.2.md) | 2026-12-28 12:39:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19i.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-19i.1.4][2] | Need prior phase notes for the ledger phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.4/README.md

<!-- sase:referenced-by:end -->
