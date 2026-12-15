# Bead: bob-cli-vk — Trim non-PDF work from the coordinated marker-write critical section

[Bead Pages](../README.md) / bob-cli-vk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-vf.land` · **Size:** large
**Created:** 2026-12-07 08:12:52 EST

## Description

\## Feature proposal

Profile the NSFileCoordinator accessor in src/native/highlights_ref/marker_write.rs::execute_pdf_sync: it currently calls execute_pdf_sync_inner for note/task/asset work as well as the PDF write. Move only safe non-PDF preparation outside the accessor, with measured time before/after and adversarial fresh-byte/rollback tests. Keep the complete PDF mutation, fresh marker recheck, bounded .forMerging coordination, and fail-closed holds inside the coordination required by decisions:open-pdf-writes-are-coordinated. Proposed by bob-cli-vf.3 #3; confirmed by land source review at f159d8e1.

This execution structure predates vf. The accepted epic changes scope and reading holds, and lists critical-section reduction as separate polish. Requires design/profile work; size large.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vk: Trim non-PDF work from the coordinated marker-write critical section [ready]"]
```
