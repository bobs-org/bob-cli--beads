# Bead: bob-cli-19i.1.4 — Ledger Tools builds and shows the REF group

[Bead Pages](../README.md) / [bob-cli-19i.1](bob-cli-19i.1.md) / bob-cli-19i.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.md) · **Assignee:** `bob-cli-19i.1.4` · **Size:** medium
**Created:** 2026-12-28 11:13:00 EST · **Closed:** 2026-12-28 15:54:14 EST
**Plan:** [202612/ref\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_review_group.md)

## Description

ledger: move due reading tasks into REF in the live queue, keep them current when an agent returns, and paint the footer group with the open book.

## Notes

[2026-12-28T20:53:49Z · bob-cli-19i.1.4] PROPOSED FOLLOW-UP: Fix the n-create checks in bob-plugins scripts/preview-walker-footer.cjs — "next arm contrast is 2.12:1" (light) / 2.64:1 (dark) and "next arm is not a dashed creation target" fail in all 6 theme/width renders, identically on clean master 229b939a, so the preview never exits clean. Fixture or style drift in the n links panel; unrelated to REF.

[2026-12-28T20:54:03Z · bob-cli-19i.1.4] HANDOFF for finish (bob-cli-19i.1.5): bob-ledger-tools 1.230.0 (freshness namespace v17, refTier) is deployed to this host vault only, from an uncommitted checkout until this phase lands. When checked, the bob on PATH here (~/.cargo/bin/bob) was still schema 18; bob-plugins docs:check needs a schema 19 binary via BOB_BIN. Chromium for the footer previews: CHROMIUM_PATH=~/.cache/ms-playwright/chromium_headless_shell-1248/chrome-headless-shell-linux64/chrome-headless-shell.

[2026-12-28T20:54:14Z · bob-cli-19i.1.4] Ledger Tools 1.230.0 gathers due reading tasks in REF after REVIEW (namespace v17: refTier, byTier.ref, refDue), follows agents, tags and closed reports mid-walk, and paints the footer group cyan with the #ref open book. Verified: RF1-RF14 vectors byte-identical to bob-cli and passing, also with the overlay off; 873 focused freshness/review/walk tests pass; full unit suite passes except the task-tags parity test (known bob-cli-18x, fails on clean base); build:check, validate, and docs-check in both repos pass. Walk landing-speed tests pass. Three editor CPU-budget perf tests (taskLinks keystrokes, expanded editor workload, synthetic editor updates) exceed limits on this busy host, on the clean base too; a fourth keystroke p95 check hit its 12.0 ms limit in one of two runs. Footer previews: light, dark and narrow REF renders inspected; the only failed preview checks are the n-create ones that also fail on the base. Deployed with bob plugins sync, no -F.

## Dependencies

- **Depends on:** [bob-cli-19i.1.1](bob-cli-19i.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19i.1.2](bob-cli-19i.1.2.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19i.1.5](bob-cli-19i.1.5.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19i.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.4/README.md) | [bob-cli-19i.1.4](bob-cli-19i.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`512bc9b`](https://github.com/bobs-org/bob-cli/commit/512bc9be93ba002302505f04ec4e3610a5ee58c7) | docs(freshness): describe the REF group in Obsidian | [bob-cli-19i.1.4](bob-cli-19i.1.4.md) | 2026-12-28 15:55:58 EST |
| bob-plugins | [`bob-plugins@c14997c`](https://github.com/bobs-org/bob-plugins/commit/c14997c0e8f1f2c9de6ba6d18c1c5286e2f04990) | feat(ledger-tools): walk due reading tasks in a REF group after REVIEW | [bob-cli-19i.1.4](bob-cli-19i.1.4.md) | 2026-12-28 15:56:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19i.1.4][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.4/README.md

<!-- sase:referenced-by:end -->
