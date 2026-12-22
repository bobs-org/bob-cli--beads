# Bead: bob-cli-129.1.2 — Light the Obsidian t selector from the live TODAY budget

[Bead Pages](../README.md) / [bob-cli-129.1](bob-cli-129.1.md) / bob-cli-129.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.md) · **Assignee:** `bob-cli-129.1.2` · **Size:** medium
**Created:** 2026-12-21 21:58:32 EST · **Closed:** 2026-12-21 23:34:21 EST
**Plan:** [202612/today\_walk\_attention.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk_attention.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-12r][1] | Phase note 2 identifies the existing T5 list-item fence discrepancy and the temporary fixture substitution |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12r/README.md

<!-- sase:links:end -->

## Description

selector: Implement walkMode v9 and the cached red-only Today push in bob-plugins. Prove refresh, accessibility and light/dark selector layout, update plugin docs, build, verify and sync.

## Notes

[2026-12-22T04:33:51Z · bob-cli-129.1.2] PROPOSED FOLLOW-UP: Deploy bob-navigation-hotkeys 2.120.0 to the vault — the red Today mark stays dark in Obsidian until this happens. bob plugins sync refused without force: the deployed 2.118.0 came from an uncommitted dev_14 build on 36acd18. That work has landed as 913e9ca8 (checked: 36acd18 plus the change in 913e9ca8 equals the deployed bytes for main.js, styles.css and manifest.json), but it landed rebased, so no single commit holds those bytes and the guard keeps refusing. docs/develop/deployment.md allows a forced sync in this case only from a clean commit that contains the work; I did not force it. bob-ledger-tools 1.190.0 is deployed and sends nothing to the older walkMode v8.

[2026-12-22T04:33:57Z · bob-cli-129.1.2] PROPOSED FOLLOW-UP: The TODAY badge in Obsidian counts a Task Link inside a fence opened on a list item; Bob does not — planFenceMarker/planFencedLines in bob-ledger-tools src/050-plan-budget.js only see a fence within three columns, while markdown::fenced_lines in bob-cli also sees "  - ```markdown". On vector T5 of today-attention.json the plugin badge reads 3/2 where bob walks reads 2/2. The t mark follows its own badge, so scripts/test-ledger-tools-today-attention.cjs moves that one fence to the margin for T5 and separately checks t against the badge on the verbatim text. planFencedLines has other callers, so the fix needs its own review.

[2026-12-22T04:34:02Z · bob-cli-129.1.2] PROPOSED FOLLOW-UP: bob-plugins npm test is red on the clean base 58aabc22 in two places — (1) scripts/test-plugin-bundle-budgets.cjs: bob-sase is 93150 bytes against a ceiling of 81958; (2) scripts/test-editor-update-cpu-performance.cjs, "task-structure providers cache forests and update only dirty visible lines": assert.ok(anatomyRoles.has("link")) fails every time, so it is not a timing flake. Both reproduce unchanged without this phase.

[2026-12-22T04:34:08Z · bob-cli-129.1.2] PROPOSED FOLLOW-UP: bob-plugins npm run docs:check stops at the published-URL step — bob-cli docs/develop/decisions.md:7094 names docs/block-id-prompt.md, which resolves to /block-id-prompt/ and has no built page. It also fails on the clean base once the word-cap errors are out of the way. This phase cleared those two errors (bob-ledger-tools.md is now 5995 words, bob-navigation-hotkeys.md 5991, cap 6000).

[2026-12-22T04:34:14Z · bob-cli-129.1.2] The walker-footer preview still reports 12 n-create failures, identical on the clean base and already tracked by bob-cli-sh. Every new red and calm Today check in it passes.

[2026-12-22T04:34:21Z · bob-cli-129.1.2] Implemented in bob-plugins (bob-ledger-tools 1.190.0, bob-navigation-hotkeys 2.120.0): walkMode v9 accepts t attention and still refuses n; Ledger Tools pushes the red-only TODAY label from the cached budget before every early return and clears it on rollover, invalidation and unload; cap, exemption, clock and unresolved-link changes repaint through the existing debounces with no Tasks reload; a red budget with no walkable task keeps its meter and says No walkable tasks. Verified: build and validate pass; unit suite 13402 tests, 3 failures, of which 2 were old v8 literals now fixed and passing on rerun of their files, and 1 is the bob-sase ceiling that also fails on the clean base; perf suite 55 of 56, the one failure also on the clean base; T1-T8 pass through the live cache and real nav API, with T5 list-item fence moved to the margin (see follow-up); light and dark previews inspected at 460 and 1100 px, with selector bounds, dots, titles and aria-labels also checked at 700 px; isolated Obsidian startup smoke check passes with both builds. docs:check passes lint, drift and strict build, then fails on a published URL that also fails on the clean base. Deployed: bob-ledger-tools only. bob-navigation-hotkeys was refused by the sync guard and not forced, so the mark is not live in the vault yet (see follow-up).

## Dependencies

- **Depends on:** [bob-cli-129.1.1](bob-cli-129.1.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-129.1.4](bob-cli-129.1.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-129.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.2/README.md) | [bob-cli-129.1.2](bob-cli-129.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d4fd1e0`](https://github.com/bobs-org/bob-plugins/commit/d4fd1e04cfe1f2e4ae518c0bbe16cc7b466c0cff) | feat(walks): light the Today walk while the TODAY badge is red | [bob-cli-129.1.2](bob-cli-129.1.2.md) | 2026-12-21 23:35:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.2][1] | Confirm the phase closed with its notes | 3 |
| read-by | [agent:bob-cli-129.1.4][2] | Need the notes and results of the earlier phases to verify parity | 1 |
| read-by | [agent:bob-cli-12d.1.2][3] | Check its follow-up about an unfinished plugin deploy before syncing bob-ledger-tools | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-12d.1.2/README.md

<!-- sase:referenced-by:end -->
