# Bead: bob-cli-106.3 — Ledger Tools api.taskTags catalog cache and clock resolver

[Bead Pages](../README.md) / [bob-cli-106](README.md) / bob-cli-106.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6z.plan.md) · **Assignee:** `bob-cli-106.3` · **Size:** small
**Created:** 2026-12-16 12:30:31 EST · **Closed:** 2026-12-16 14:10:15 EST
**Plan:** [202612/task\_card\_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)

## Description

ledger-tags-api: Add the additive `api.taskTags` v1 in bob-ledger-tools. It fetches `bob tags -f json` stale-while-revalidate, persists the last good report, falls back to the reserved five, and exposes the effective-clock resolver for nav.

## Notes

[2026-12-16T19:09:56Z · bob-cli-106.3] PROPOSED FOLLOW-UP: docs-check generated drift on docs/develop/decisions.md is unrelated to this phase and reproduces without it; triage the stale generated decisions page

[2026-12-16T19:10:15Z · bob-cli-106.3] api.taskTags v1 shipped in bob-ledger-tools: 279c fragment (fetch SWR + persist + fallback + effectiveClock), wired into api, exported, 15-test harness incl. live bob-cli parity, docs row + section, build:check + neighbor suites green, vault deploy byte-identical. docs-check fails only on pre-existing decisions.md generated drift (recorded as follow-up).

## Dependencies

- **Depends on:** [bob-cli-106.1](bob-cli-106.1.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-106.7](bob-cli-106.7.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-106.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.3/README.md) | [bob-cli-106.3](bob-cli-106.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@89983f4`](https://github.com/bobs-org/bob-plugins/commit/89983f4113a603150e80238657da885d90801373) | feat(ledger-tools): add api.taskTags catalog cache and clock resolver | [bob-cli-106.3](bob-cli-106.3.md) | 2026-12-16 14:11:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-106.3][1] | check notes and attachments for earlier work | 2 |
| read-by | [agent:bob-cli-106.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md

<!-- sase:referenced-by:end -->
