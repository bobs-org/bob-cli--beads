# Bead: bob-cli-10a.5 — Bake obsidian://bob-ref links for references

[Bead Pages](../README.md) / [bob-cli-10a](README.md) / bob-cli-10a.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.5` · **Size:** medium
**Created:** 2026-12-16 16:03:07 EST · **Closed:** 2026-12-16 23:46:01 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

## Description

reference: rung 4 unambiguous matching of reference sources by digest, origin/repo path, or stem plus H1, baking bob-ref URIs the gate can validate.

## Notes

[2026-12-17T04:45:46Z · bob-cli-10a.5] PROPOSED FOLLOW-UP: just lint fails on clean master — clippy::collapsible_if in local_links/carry.rs:275 and unused dry_run_line under -D unused in lib-test builds

[2026-12-17T04:45:53Z · bob-cli-10a.5] PROPOSED FOLLOW-UP: just docs-check fails on clean master — word-budget error on docs/reference/plugins/task-status-cycler.md (6044/6000) plus warning on docs/develop/plugins/plugin-apis.md

[2026-12-17T04:46:01Z · bob-cli-10a.5] Rung 4 bakes obsidian://bob-ref for unambiguous reference matches (digest, origin/repo, unique id+H1; lib/*.pdf via source_pdf). Carry only sees leftover Unlinked. Gate class bob_ref resolves from the vault lookup. Verified: digest match drops fragments and skips carry; rename keeps src when stem differs from id; stem collision without matching H1 falls through to carry; lib PDF omits src; live bob-ref kept and dead src/id stripped. 27 local_links/link_gate tests pass. Pre-existing just lint (carry collapsible_if, unused dry_run_line) and docs-check (plugin word budgets) recorded as follow-ups.

## Dependencies

- **Depends on:** [bob-cli-10a.1](bob-cli-10a.1.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-10a.4](bob-cli-10a.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.5/README.md) | [bob-cli-10a.5](bob-cli-10a.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`78f810d`](https://github.com/bobs-org/bob-cli/commit/78f810dc2d10ab88a365203dce37fffc5fe45f4e) | feat(highlights): bake obsidian://bob-ref links for references | [bob-cli-10a.5](bob-cli-10a.5.md) | 2026-12-16 23:47:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.5][1] | Need the phase scope, design file, notes, and DECISIONS before starting work | 4 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-10a.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md

<!-- sase:referenced-by:end -->
