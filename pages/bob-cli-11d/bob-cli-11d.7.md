# Bead: bob-cli-11d.7 — sase-bob: link policy, Related section, locator header, and harvest leak trip

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.7` · **Size:** medium
**Created:** 2026-12-20 11:01:41 EST · **Closed:** 2026-12-20 13:40:10 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

bob-sase-links: implement the link_policy decision across inline link parts and snapshot.relations. That covers display text, vetted https URLs, bead:<id> rewrites, labelled withheld placeholders, a Related section, and the locator plus residence header. Narrow harvest's privacy-leak trip to raw vault syntax and forbidden schemes.

## Notes

[2026-12-20T18:39:47Z · bob-cli-11d.7] PROPOSED FOLLOW-UP: 11d.6 attachment-lane unit tests still expect ProjectedAttachment.mime_type, image_capability, Images-mirrored copy, and resolved video as attachment_unsupported — they fail identically on 47fe0d3 (11d.6 close note: tests not run).

[2026-12-20T18:39:58Z · bob-cli-11d.7] PROPOSED FOLLOW-UP: sase-bob just check needs SASE_PYTHON_PATH+SASE_RUST_CORE_PATH install-venv — PyPI sase-core-rs 0.44.2 lacks validate_task_dispatch and bead_create initial_attachments, so installed-sase contract tests fail in this venv.

[2026-12-20T18:40:10Z · bob-cli-11d.7] Surgical link_policy: display kept, vetted https autolinks, bead:<id> rewrites from ledger, [private link]/[link withheld] placeholders, Related section, locator header, harvest trips only on raw vault syntax and forbidden schemes. BeadDraft writes SASE related links (skips missing/other-store). ruff+mypy green. 221 focused tests passed (mirror/models/draft/harvest/related-link). Remaining just-check pytest failures reproduce on 11d.6 base 47fe0d3; recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [bob-cli-11d.4](bob-cli-11d.4.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [bob-cli-11d.6](bob-cli-11d.6.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11d.8](bob-cli-11d.8.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.7/README.md) | [bob-cli-11d.7](bob-cli-11d.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.7][1] | Need the phase scope, design file, notes, and DECISIONS | 4 |
| read-by | [agent:bob-cli-11d.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
