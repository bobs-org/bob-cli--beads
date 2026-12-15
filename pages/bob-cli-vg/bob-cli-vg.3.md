# Bead: bob-cli-vg.3 — bob-cli surfaces, diagnostics, and loud scan reverts

[Bead Pages](../README.md) / [bob-cli-vg](README.md) / bob-cli-vg.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8b.plan` · **Assignee:** `bob-cli-vg.3` · **Size:** medium
**Created:** 2026-12-06 21:46:06 EST · **Closed:** 2026-12-07 02:53:22 EST
**Plan:** [202612/ref\_reparent\_residence\_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)

## Description

cli-surfaces: make the scan report every parent revert with the honoring command, point diagnostics at the new verb, add the Command Mode row, the `props_ref_reparent_v1` capability with a residence-valued Lives under row, and a `parent` field on capture-targets.

## Notes

[2026-12-07T07:53:22Z · bob-cli-vg.3] Verified scan parent_reverts (human line + JSON before held, skip-empty; missing-parent fills quiet; unattended notify via desktop_notify); parent_mismatch/overwrite/doctor/props role name bob ref reparent; Command Mode ref-reparent (REF+PARENT, PreviewFirst+DRY_RUN, invalidates references+tasks, 120s); props_ref_reparent_v1 with residence-valued Lives under and action ref_reparent; capture-targets additive parent (Mac decodeIfPresent tolerates extra field). Tests: scan reverts, catalog 121 entries, capture-targets parent, overwrite hint, ref-library diagnostics, props contract. just docs-check passed. No leftover --epic-symbol. Additive feat only.

## Dependencies

- **Depends on:** [bob-cli-vg.2](bob-cli-vg.2.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-vg.6](bob-cli-vg.6.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-vg.7](bob-cli-vg.7.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.3.md) | [bob-cli-vg.3](bob-cli-vg.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e0af090`](https://github.com/bobs-org/bob-cli/commit/e0af090414e314adfd24b187bdf766e06b3152ad) | feat(ref): surface reparent on scan, catalog, props, and capture-targets | [bob-cli-vg.3](bob-cli-vg.3.md) | 2026-12-07 03:31:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.3--1][1] | Confirm closed phase still complete before host-completion resubmit | 1 |
| read-by | [agent:bob-cli-vg.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vg.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.land/README.md

<!-- sase:referenced-by:end -->
