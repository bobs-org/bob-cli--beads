# Bead: bob-cli-10k.4 — Make the producer a readable, accessible Ref Card byline

[Bead Pages](../README.md) / [bob-cli-10k](README.md) / bob-cli-10k.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.4` · **Size:** medium
**Created:** 2026-12-17 10:21:31 EST · **Closed:** 2026-12-17 11:54:47 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

## Description

card: Update the bob-plugins model, DOM, styles, Managed drawer, fixtures and mounted documentation.

## Notes

[2026-12-17T16:54:26Z · bob-cli-10k.4] PROPOSED FOLLOW-UP: Full bob-plugins test:unit shows two pre-existing failures on clean base — test-prose-field-roles (took-card-modal bob-text role assertion) and test-ledger-tools-task-tags fallback (cargo run ETIMEDOUT spawning bob tags); ref-card kit plus cabinet/editor/readout suites pass.

[2026-12-17T16:54:47Z · bob-cli-10k.4] Ref Card producer byline done in bob-plugins: validated name/URL model with safe name-only degrade, linked anchor with Open SASE agent accessible name plus tooltip and robot glyph, name-only muted span, Managed agent/agent_url with byline drawer placement, styles with chip-independent glyph, focus ring, forced-colors and narrow elision, new linked-agent fixture, kit tests updated plus two new producer suites (20/20 pass), editor/readout/cabinet suites pass (98/98), docs/ref-card updated, build and docs-check green; two full-suite failures (prose-field-roles, task-tags cargo timeout) reproduce on clean base and are filed as follow-up; generated bundle included, vault deploy pending land.

## Dependencies

- **Depends on:** [bob-cli-10k.1](bob-cli-10k.1.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [bob-cli-10k.7](bob-cli-10k.7.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.4/README.md) | [bob-cli-10k.4](bob-cli-10k.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@36cff79`](https://github.com/bobs-org/bob-plugins/commit/36cff7906f581327a2afcb8dd178ec3933294c74) | feat(ref-card): render producer as readable accessible byline | [bob-cli-10k.4](bob-cli-10k.4.md) | 2026-12-17 11:56:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10k.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-10k.7][2] | Review completed earlier phases and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md

<!-- sase:referenced-by:end -->
