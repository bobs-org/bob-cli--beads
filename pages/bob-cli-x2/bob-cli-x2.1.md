# Bead: bob-cli-x2.1 — Ledger Tools reads signed record-note leads

[Bead Pages](../README.md) / [bob-cli-x2](README.md) / bob-cli-x2.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.91.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.91.plan.md) · **Assignee:** `bob-cli-x2.1` · **Size:** small
**Created:** 2026-12-11 11:58:27 EST · **Closed:** 2026-12-11 12:17:08 EST
**Plan:** [202612/agent\_signed\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md)

## Description

plugins-reader: in bob-plugins, make the record-links stamp regex accept the optional signer interior, so Links-cabinet neighbour dates and snippets keep working on signed notes. Add fixture tests, rebuild, and deploy with `bob plugins sync`.

## Notes

[2026-12-11T17:16:52Z · bob-cli-x2.1] PROPOSED FOLLOW-UP: npm run docs:check fails on bob-cli docs/reference/glossary.md generated drift even on current origin/master (a6805039) and a clean bob-plugins tree; plugin inventory is current. Not caused by this phase.

[2026-12-11T17:17:08Z · bob-cli-x2.1] Ledger Tools RECORD_LINK_INDEX_ITALIC_STAMP accepts optional · 🤖 NAME interiors. recordLinkIndexStampDate and StripStampLead cover unsigned, signed, signed T/seconds, and reject missing glyph / star-in-name / empty-name interiors. No other record-note italic-lead readers in plugin src/. Docs in record-card.md and cabinets.md name the signed form. npm run build, build:check, and npm test passed. docs:check glossary drift reproduces on clean master (see note). bob plugins sync deployed bob-ledger-tools main.js to the vault.

## Dependencies

- **Blocks:** [bob-cli-x2.5](bob-cli-x2.5.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x2.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.1/README.md) | [bob-cli-x2.1](bob-cli-x2.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@a71680b`](https://github.com/bobs-org/bob-plugins/commit/a71680b5c2704dc81f0a195a1f086c95c7ef3f40) | feat(record-links): read agent-signed italic stamp leads | [bob-cli-x2.1](bob-cli-x2.1.md) | 2026-12-11 12:18:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x2.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.1/README.md

<!-- sase:referenced-by:end -->
