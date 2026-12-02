# Bead: bob-cli-s9.15.1.3 — Bound requirement, drawer, anatomy, and bank marks

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.3` · **Size:** medium
**Created:** 2026-12-01 16:52:05 EST · **Closed:** 2026-12-01 19:20:15 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

task-structure: reuse structural document facts and line indexes for requirement, drawer, anatomy, and bank renderers, preserving ownership and selection reveal.

## Notes

[2026-12-02T00:19:42Z · bob-cli-s9.15.1.3] Migrated req/drawer/anatomy/bank onto shared editor facts and 015a incremental mapping. Forests/tokens cache by document identity; anatomy skips toString on hit; drawers selectionSensitive=false (CSS .cm-active reveal); structural doc-change rebuilds currently visible lines. Rebased onto 03c68bbe (task-marks 04d79925 + daily-context 4a257f62). After rebase: typing best 11.33 median 12.76 p95 19.39 ms/op; cursor 3.78/4.34/4.85; selection-only 0.99/1.17; viewport-only 4.11/5.73; first-use 85.17 ms; coverage reqs 4, drawer 1, anatomy 5+1, bank-note 361; load 6.8/9.6/10.5; node v22.14.0 sha 03c68bbe. Focused anatomy/bank/drawer-twin/daily-context/CPU 52/52. Unit 10852/10852. validate + docs:inventory:check green. Vault sync copied bob-ledger-tools main.js from this checkout (03c68bb uncommitted). Timed 14ms loop keeps editor-core composition so ceilings stay comparable; drawer/anatomy stay in coverage/first-use/registration.

[2026-12-02T00:19:55Z · bob-cli-s9.15.1.3] PROPOSED FOLLOW-UP: include drawer and anatomy forests in the 14ms typing/cursor timed loop during editor-acceptance — they are registered and covered (reqs 4, drawer 1, anatomy 5+1) but excluded from the timed composition so editor-core 14ms stays comparable; a full-document anatomy+drawer forest on the 2000-line daily fixture was ~26ms typing when included (bob-cli-sq.5 / editor-core 14ms tightness).

[2026-12-02T00:20:03Z · bob-cli-s9.15.1.3] PROPOSED FOLLOW-UP: npm test CPU gate is load-sensitive after the 10852-test unit suite — typing best 19.58ms at load 32.0/16.6/12.2 then 10.39–11.33ms isolated (budget 14). Same tightness editor-core recorded on clean SHA e1922019 citing bob-cli-sq.5; isolated re-runs pass, do not keep this phase open.

[2026-12-02T00:20:15Z · bob-cli-s9.15.1.3] Req, drawer, anatomy, and bank marks reuse cached forests/tokens and incremental visible-line updates. After rebase onto 03c68bbe: CPU typing best 11.33 / cursor 3.78 (budget 14); coverage reqs 4, drawer 1, anatomy 5+1, bank-note 361. Focused 52/52, unit 10852/10852, validate green. Vault synced bob-ledger-tools from this checkout. Twin 138a untouched. Drawer/anatomy stay out of the timed 14ms loop (coverage still asserts them); see PROPOSED FOLLOW-UP notes for acceptance.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.3/README.md) | [bob-cli-s9.15.1.3](bob-cli-s9.15.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@22c3cf6`](https://github.com/bobs-org/bob-plugins/commit/22c3cf62078287fc8e953d3c39341d0d1e048e70) | perf(ledger-tools): incrementally update requirement, drawer, anatomy, and bank marks | [bob-cli-s9.15.1.3](bob-cli-s9.15.1.3.md) | 2026-12-01 19:21:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.3][1] | Need DECISIONS, notes, and remaining close constraints | 6 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.3/README.md

<!-- sase:referenced-by:end -->
