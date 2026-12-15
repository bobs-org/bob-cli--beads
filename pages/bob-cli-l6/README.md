# Bead: bob-cli-l6 — docs/capture.md marker table still calls \`Title @dir/stem\` reserved/refused; it is a shipped existing-record update

[Bead Pages](../README.md) / bob-cli-l6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1c3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1c3/README.md) · **Size:** small
**Created:** 2026-11-12 16:44:58 EST

## Description

The marker table near the top of `docs/capture.md` (line 107 at `70f69c23`) still says:

| `Title @dir/stem` | Reserved: refused until capture can append to an existing note |

That has been wrong since `12641768` ("feat(capture): parse existing record updates"): `@dir/stem` without a caret is a working existing-record update (`capture-parse` mode `record_update`). The same file's `### Record notes` section, `docs/reference/capture-syntax.md` (`@dir/` / `@dir/^stem` / `@dir/stem` → "Record create, explicit stem, or existing-record update"), and `docs/records.md` all describe the shipped behavior correctly, so only this one row is stale.

Root cause: the row was written when grammar 20 reserved the spelling and was not updated when updates shipped.

Fix: reword the row to match the Record notes section, e.g. `Title @dir/stem` → "Update an existing Record Note: append notes, change supplied fields (see [Record notes](#record-notes))". Check for any other "Reserved" wording for `@dir/stem` in docs/ while there.

Found while researching why `@album/^stem` needs the caret (research:202611/record_stem_caret_rationale.md).

---

\## Bug

- **Location:** `docs/capture.md:107 (capture marker table)`

grep -n 'Reserved: refused until' docs/capture.md  → row says @dir/stem is refused; but `bob capture-parse 'Revisited @eat/ninja_sushi'` reports mode record_update (and @eat/ninja_suhsi gives record_not_found with a did-you-mean), proving updates ship.

Docs-only: readers (and agents) are told @dir/stem is refused and may avoid record updates or misexplain the ^ in @dir/^stem.

## Notes

[2026-12-13T01:26:59Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Looks fixed: the 'Reserved: refused until' row is gone, and docs/capture.md line 114 now says that a dir/stem route updates an existing Record Note. Re-check: search docs/ for any other text that calls the dir/stem spelling reserved.

## References

- research:202611/record\_stem\_caret\_rationale.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l6: docs/capture.md marker table still calls `Title @dir/stem` reserved/refused; it is a shipped existing-record update [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-my.land][1] | Check for obsolete capture contract report after recent record commits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md

<!-- sase:referenced-by:end -->
