# Bead: bob-cli-p3 — records tidy member about and group long help omit redundant-H1 removal

[Bead Pages](../README.md) / bob-cli-p3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-o6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.land/README.md) · **Size:** small
**Created:** 2026-11-21 19:22:10 EST

## Description

Proposed by bob-cli-o6.3 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-o6 land agent. src/runner.rs RECORDS_MEMBERS 'tidy' about says 'Remove empty `## Notes` sections from Record Notes' while the clap about (and docs/records.md) also cover redundant-H1 removal; the bob records group long help likewise says only 'tidy removes empty ## Notes sections'. Pre-existing from the records-tidy epic (bob-cli-ms), not caused by bob-cli-o6. Align both strings with the clap about per cli_rules.md.

---

\## Bug

- **Location:** `src/runner.rs RECORDS_MEMBERS 'tidy' about and the bob records group long help`

Compare 'bob records --help' / the runner catalog entry with 'bob records tidy --help' and docs/records.md: only the latter two mention redundant-H1 removal

Catalog and group help under-describe what tidy rewrites, so a user consenting from that text does not expect H1 deletions

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p3: records tidy member about and group long help omit redundant-H1 removal [ready]"]
```
