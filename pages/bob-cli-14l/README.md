# Bead: bob-cli-14l — Refs hosted test sometimes finds the preview 1 to 2 points off after hide and show

[Bead Pages](../README.md) / bob-cli-14l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md) · **Size:** large
**Created:** 2026-12-23 09:29:47 EST

## Description

Proposed by `bob-cli-133.1.6` (note #4). That phase changes no Refs file. The closed `bob-cli-7h` covered different, repeatable paging failures in the same suite.

---

\## Flake report

- **Test:** `BobMacCaptureTests.RefsInspectorScrollTests::testHostedShowKeepsPreviewOffsetAndMovesFilterCaretToEnd`
- **Repro:** ``

Failed once in a full hosted run on Bryan's Mac on 2026-12-23, and in 1 of 24 repeats alone on the same tree, so it also fails serially. Message: "inspector offset did not settle around 1050.04". The offset stopped between 1051.5 and 1052.5, and the test allows 1 point. The cause is not known. The preview may really come back 1 to 2 points lower after hide and show, so check that before widening the tolerance.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14l: Refs hosted test sometimes finds the preview 1 to 2 points off after hide and show [open]"]
```
