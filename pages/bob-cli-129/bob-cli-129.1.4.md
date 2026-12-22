# Bead: bob-cli-129.1.4 — Verify parity and publish the approved terminology

[Bead Pages](../README.md) / [bob-cli-129.1](bob-cli-129.1.md) / bob-cli-129.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.md) · **Assignee:** `bob-cli-129.1.4` · **Size:** small
**Created:** 2026-12-21 21:58:32 EST · **Closed:** 2026-12-22 07:44:33 EST
**Plan:** [202612/today\_walk\_attention.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk_attention.md)

## Description

reference: Reconcile the final cross-client examples in bob-cli docs, verify fixtures and behavior against both landed clients, apply accepted memory decisions and regenerate the site.

## Notes

[2026-12-22T12:44:16Z · bob-cli-129.1.4] PROPOSED FOLLOW-UP: Deploy bob-navigation-hotkeys to the athena vault; the red t stays dark in Obsidian there until it happens — corroborates bob-cli-129.1.2 note 1. Rechecked 2026-12-22 07:42 EST with a sync dry run from bob-plugins 4ffa0c52 (nav 2.121.0): still refused, because the deployed 2.118.0 is an uncommitted dev_14 build on 36acd18 and no single commit holds its bytes. Not forced. bob-cli-12d.1.3 also has a nav sync pending. The -v text planned for the bob-cli-129 return asks Bryan to look for the red dot in Obsidian, so check the deployed version first.

[2026-12-22T12:44:22Z · bob-cli-129.1.4] Parity evidence. Fixtures: today-attention.json is byte-identical in bob-cli, bob-plugins 4ffa0c52 and bob-mac-capture 16cfba19; agenda-today-over.json, walks-today-over.json and the three old three-family files are byte-identical in bob-cli and bob-mac-capture. Tests: bob-cli walks and pomodoros_agenda 65 passed, whole cli binary 5385 passed; bob-plugins 9 Today, footer, selector and bracket files 297 passed, 0 skipped (T1-T8, with the T5 list-item fence moved to the margin); bob-mac-capture portable walk and agenda filter 103 passed (T1-T7 and the T8 merge). Hosted macOS tests were not rerun: run 51025867326 on 64eb0e17 is green, confirmed with gh. Live CLI on a scratch vault: 11/10, 12/10, 10/10 give excess 1, 2, then calm with the agenda key omitted; T6 is 3/2 with 0 Today tasks; links to closed tasks count; off-clock and exempt PLAN links do not. Not checked: a running Obsidian or the running Mac app.

[2026-12-22T12:44:27Z · bob-cli-129.1.4] For the land agent: just docs-check now exits 0, so the docs-check follow-ups on bob-cli-129.1.1 (note 1) and bob-cli-129.1.2 (note 4) are resolved. The glossary selector text [[ s t w n b ]] was left without a on purpose: bob-cli-12d.1.5 holds the approval for that edit to today-walk and walker-footer, and it also adds its own successor to decisions:idle-capture-mirrors-walk-attention.

[2026-12-22T12:44:33Z · bob-cli-129.1.4] Published the over-limit rule and the red-badge-with-no-stops example in docs/today-marks.md, cross-linked and corrected docs/walks.md, and applied both approved memory decisions (Today Walk, Walker Footer, new today-walk-follows-the-badge record, back-link on idle-capture-mirrors-walk-attention). Verified: T1-T8 agree across bob-cli, bob-plugins and bob-mac-capture on identical fixtures; full cli test binary 5385 passed; just docs-gen current; just docs-check exits 0; no epic symbols. Obsidian navigation plugin is still not deployed to the athena vault (see follow-up).

## Dependencies

- **Depends on:** [bob-cli-129.1.2](bob-cli-129.1.2.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-129.1.3](bob-cli-129.1.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-129.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.4/README.md) | [bob-cli-129.1.4](bob-cli-129.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ff15220`](https://github.com/bobs-org/bob-cli/commit/ff1522085d00066ff9fefecbf3e787aabceca690) | docs(walks): explain the red Today walk mark and record its rule | [bob-cli-129.1.4](bob-cli-129.1.4.md) | 2026-12-22 07:45:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.4][1] | Confirm the bead closed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.4/README.md

<!-- sase:referenced-by:end -->
