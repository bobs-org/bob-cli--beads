# Bead: bob-cli-10j — Preview and repair dead local links in existing bob-rendered reference PDFs with approval

[Bead Pages](../README.md) / bob-cli-10j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.land/README.md) · **Size:** large
**Created:** 2026-12-17 04:25:35 EST

## Description

Proposed by bob-cli-10a.7.4 #1, measured in #2. Read-only bob ref doctor found 878 relative links, 5 GoToR and 7 unknown schemes. Cold 22:08.55 and warm 13:44.85 with a debug build. Re-inventory before planning any change. Preserve existing annotations, identity, markers, original source bytes and catalog consistency. Require Bryan to read the audit and approve the write scope separately before changing any filed PDFs.

---

\## Feature proposal

Plan an approval-gated relink backfill for existing bob-rendered PDFs. Default to a read-only preview with per-reference proposed repairs, unresolved targets, and skips. Recheck current files, keep annotations safe and use coordinated .forMerging writes per decisions:open-pdf-writes-are-coordinated. Verify link health, catalog consistency and annotation preservation, with one scoped vault commit for the approved set.

Parent bob-cli-10a R7 explicitly deferred writes to filed PDFs until Bryan reviews the audit from bob-cli-10a.7.4 and approves a separate plan. No write permission comes from this task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10j: Preview and repair dead local links in existing bob-rendered reference PDFs with approval [open]"]
```
