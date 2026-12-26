# Bead: bob-cli-17r — Obsidian's main process wrote 8.6 GB in about three hours on the Mac

[Bead Pages](../README.md) / bob-cli-17r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.final](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.bob-cli-17p.final/README.md) · **Size:** large
**Created:** 2026-12-26 07:46:12 EST

## Description

macOS disk-write reports from 2026-12-22 name Obsidian's main process. One covers 2.1 GB in 31 minutes (about 1.1 MB per second), the next 8.6 GB in 3.1 hours (about 0.8 MB per second). Its IndexedDB folder is only about 100 MB, so the same data is probably being rewritten, but that is a guess. Find which store is written and which plugin or event drives it. Obsidian's own metadata cache and Dataview's index are the first places to look. Neither has been checked.

---

\## Bug

- **Location:** `Obsidian 1.14.4 installer main process on the Mac; writer unknown`

On the Mac, read Event, Writes and Duration in /Library/Logs/DiagnosticReports/Obsidian_2026-12-22-161413_*.diag and Obsidian_2026-12-22-192006_*.diag. A live rate has not been measured.

SSD wear and disk contention on the 8 GB Mac, which was already swapping heavily. Effect on responsiveness is unmeasured.

## References

- file:explicit:945592abaeeb2013faa8fbf8

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17r: Obsidian's main process wrote 8.6 GB in about three hours on the Mac [open]"]
```
