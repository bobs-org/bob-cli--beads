# Bead: bob-cli-xl — Name the planned source store in every overwrite dry run

[Bead Pages](../README.md) / bob-cli-xl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:16:03 EST

## Description

Proposed by bob-cli-x9.8 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-x9 land agent.

b2439dd3 made the dry run of a projected vault-note overwrite print `source_markdown:`, as ordinary create does. Other overwrite routes also plan a `.bob/ref-sources` path and do not print it.

**Fix.** `print_dry_run_with_source` (`src/native/highlights_ref/overwrite/local.rs`) already takes the pointer. Pass it from the `-M` vault-note route and the Markdown-file overwrite, and add the path to the `--json` book dry run as an additive field. Update `docs/highlights-create.md`.

---

\## Feature proposal

`bob ref create <note> -M -f overwrite -d`, Markdown-file overwrites, and the `--json` book dry run should name the source store they plan to write.


Epic bob-cli-x9 fixed which bytes are stored. The bytes on these routes were already right, so this is only a reporting gap.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xl: Name the planned source store in every overwrite dry run [ready]"]
```
