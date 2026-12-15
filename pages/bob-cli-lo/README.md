# Bead: bob-cli-lo — docs-check lychee: bank.md Bank walk link escapes docs/

[Bead Pages](../README.md) / bob-cli-lo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-lk.3.1.land` · **Size:** small
**Created:** 2026-11-14 20:15:03 EST · **Closed:** 2026-11-14 21:41:51 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-l7][1] | Separate docs-root relative-path defects; fixing gcal-notes does not fix the bank-walk target |
| related | file:explicit:755288a4b63f0c4483ea2fd7 | Land audit contains the bank link source and blame evidence plus proposing phase |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-l7/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-lk.3.1.4 note #1 during Gmail reopen docs verification. Offline lychee fails on docs/bank.md:210 because the root-level page links ../reference/plugins/bob-navigation-hotkeys.md#bank-walk, escaping docs/. The phase reproduced the failure on the clean base as well. Land audit on ff272bc6758d643caebe1fa607fd1ecc14fabb0c independently confirms the literal path and git blame: commit 643b3697, phase bob-cli-lm.5; origin epic bob-cli-lm is closed. No active epic from the full in-progress sweep owns this defect. Fix the target to reference/plugins/bob-navigation-hotkeys.md#bank-walk and verify the built link with bob-docs build/links or just docs-check. Read docs.md first. This is distinct from bob-cli-l7 (gcal-notes.md to Mac event-notes); fixing l7 will not repair bank.md. Searches across task types and the recent CI/bug sweeps found no bank-walk target duplicate. Size small: one known relative-path correction and focused docs gate. No Gmail changes are required.

---

\## CI failure

- **Node:** `bob-docs links: bank/index.html -> reference/plugins/bob-navigation-hotkeys#bank-walk`

The source has a deterministic ../ path escape from a docs-root page, introduced by 643b3697. Phase bob-cli-lk.3.1.4 reproduced offline lychee on its unchanged clean base; landing independently confirmed the source path and blame.

## Notes

[2026-11-15T02:41:51Z · bob-cli-lk.3.1.land--1] Corrected docs/bank.md to use the docs-root-relative reference/plugins/bob-navigation-hotkeys.md#bank-walk target. Verified just docs-check passes through strict build, offline lychee, tutorial, and all documentation tests (447 passed, 1 skipped). This remains an independent Bank follow-up, not Gmail work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-lo: docs-check lychee: bank.md Bank walk link escapes docs/ [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-lk.3.1.land--1][1] | Confirm the unrelated Bank documentation follow-up was verified and closed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lk.3.1.land.md

<!-- sase:referenced-by:end -->
