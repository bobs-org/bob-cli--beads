# Bead: bob-cli-108 — Highlights shows "(null):" above bob's PDF marker note because the marker /Text annotation has no /T author

[Bead Pages](../README.md) / bob-cli-108

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.9j.cld/README.md) · **Size:** medium
**Created:** 2026-12-16 14:50:38 EST

## Description

Found while researching `bob#^fix-ref-pdf-links` (report: research:202612/ref_pdf_links_always_land__cld.md, §2.1 R7).

**Root cause.** bob's PDF marker note is a `/Subtype /Text` annotation with `/Contents` (the frontmatter mirror) and `/Rect [0 0 24 24]`, but no `/T` (author) entry. Decompressed object from `lib/chat/claude_reset_support_request.pdf`:

    <</Contents<FEFF…>/Rect[0 0 24 24]/Subtype/Text/Type/Annot>>

Highlights prints a nil author as `(null):`, so the annotations sidebar shows `(null):` above the marker's `- status: … - parent: …` lines. The exported sidecar `lib/chat/<stem>.md` carries the same `##### (null):` heading. Screen recording `~/bob/vid/20261216_141606.mp4` (frame 1) shows it.

**Fix sketch.** Have the marker writer (`src/native/highlights_ref/marker_write.rs` and the create-time stamp) set a stable `/T` such as `bob`. Before changing it, confirm that sidecar parsing (`sidecar.rs`, `sync.rs`) and marker-hash, marker-change detection do not depend on the `(null):` heading or on the exact annotation dictionary. Existing PDFs would keep `(null):` unless a coordinated marker rewrite touches them (decision `open-pdf-writes-are-coordinated`).

---

\## Bug

- **Location:** `src/native/highlights_ref/marker_write.rs (marker /Text annotation dictionary lacks /T)`

Open any bob-created PDF (e.g. lib/chat/claude_reset_support_request.pdf) in Highlights and show the annotations sidebar: the marker note is headed "(null):". `mutool clean -d` shows the marker annotation dictionary has no /T entry.

Cosmetic: every bob reference PDF shows a (null): author label in the Highlights sidebar and the exported sidecar heading.

## References

- [research:202612/ref\_pdf\_links\_always\_land\_\_cld.md](https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/ref_pdf_links_always_land__cld.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-108: Highlights shows \"(null):\" above bob's PDF marker note because the marker /Text annotation has no /T author [open]"]
```
