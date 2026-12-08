# Bead: bob-cli-vt.3 — B names a bare note bullet, then copies

[Bead Pages](../README.md) / [bob-cli-vt](README.md) / bob-cli-vt.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1l6.md) · **Assignee:** `bob-cli-vt.3` · **Size:** small
**Created:** 2026-12-08 06:53:33 EST · **Closed:** 2026-12-08 08:29:24 EST
**Plan:** [202612/copy\_card\_bullet\_link.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/copy_card_bullet_link.md)

## Description

bullet-name-and-copy: make the no-id bullet row actionable when api.blockIdNaming v1 exists, closing the card, naming through the prompt, and copying the resulting link, with fallback, tests, e2e, and docs.

## Notes

[2026-12-08T13:28:48Z · bob-cli-vt.3] PROPOSED FOLLOW-UP: Bring the two existing generated docs pages under their configured word caps — npm run docs:check fails on Cross-plugin APIs (8,166/8,000 words) and Bob Navigation Hotkeys reference (6,026/6,000); neither source page was changed in this phase.

[2026-12-08T13:29:24Z · bob-cli-vt.3] Implemented no-ID Bullet name-and-copy with API feature detection, close-before-prompt flow, cancellation/refusal handling, canonical link copy, UI, docs, and e2e. Verified npm test and real Obsidian e2e pass; build and plugin sync completed. docs:check remains red only on the two existing page word caps recorded as a proposed follow-up; epic-symbols reports no leftovers.

## Dependencies

- **Depends on:** [bob-cli-vt.1](bob-cli-vt.1.md) ✓ · ⧖ 2026-12-08
- **Depends on:** [bob-cli-vt.2](bob-cli-vt.2.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vt.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.3/README.md) | [bob-cli-vt.3](bob-cli-vt.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@632c54e`](https://github.com/bobs-org/bob-plugins/commit/632c54e9cbd7d32a9edbfac9b1e76fafdef607bc) | feat(copy-card): name bare note bullets before copying links | [bob-cli-vt.3](bob-cli-vt.3.md) | 2026-12-08 08:30:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vt.3][1] | Need the phase scope, design file, and prior work before continuing the reserved bead | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.3/README.md

<!-- sase:referenced-by:end -->
