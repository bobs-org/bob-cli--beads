# Bead: bob-cli-wc.6 — Record H2 section bullets (absorbs bob-cli-wb)

[Bead Pages](../README.md) / [bob-cli-wc](README.md) / bob-cli-wc.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6d.plan.md) · **Assignee:** `bob-cli-wc.6` · **Size:** medium
**Created:** 2026-12-09 12:07:36 EST · **Closed:** 2026-12-09 16:14:29 EST
**Plan:** [202612/record\_ref\_plus\_and\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)

## Description

record-section-bullets: make `- #Section` and `- /` on record items open a record section menu and file nested notes under that H2 at commit, guard duplicate H2s, and fix bob-cli-wb so plain notes after a bold group land stamped in Notes.

## Notes

[2026-12-09T21:14:29Z · bob-cli-wc.6] Implemented record H2 section selection menus and #// routing with current-record-only catalog, selector validation and duplicate/near-miss guards; commit shares the resolver with parse/dry-run, and plain notes after bold record groups stamp under Notes. Updated grammar revision 46 (!), docs, tests, and authorized memory. Verified 74 record CLI tests, 6 focused record-section library tests, near-miss threshold unit test, just docs-check (all gates; 449 passed/1 skipped), and git diff --check. epic-symbols reported none.

## Dependencies

- **Depends on:** [bob-cli-wc.5](bob-cli-wc.5.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wc.7](bob-cli-wc.7.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.6/README.md) | [bob-cli-wc.6](bob-cli-wc.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`309b1a0`](https://github.com/bobs-org/bob-cli/commit/309b1a0d1d67242674d6ded7c30f66499578efd8) | feat(capture)!: route record section bullets to record H2s | [bob-cli-wc.6](bob-cli-wc.6.md) | 2026-12-09 17:07:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.6][1] | Confirm phase scope and notes before closing after implementation | 3 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread descendant notes for full nested closeout review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
