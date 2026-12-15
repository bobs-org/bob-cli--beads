# Bead: bob-cli-vc — code\_catalog\_preserves\_source\_and\_maps\_rendered\_pages maps block 4 to page 1, PDF shows page 2 (apollo; CI skips it)

[Bead Pages](../README.md) / bob-cli-vc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-v3.land` · **Size:** large
**Created:** 2026-12-06 20:03:03 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ul][1] | Same host toolchain (apollo pandoc/xelatex); ul covers the commonmark_x+alerts failures, this one persists after pandoc 3.1.11.1 |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ul/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-v3.7 (note #1, PROPOSED FOLLOW-UP) and first observed by bob-cli-va.1 (note #1) on clean master 01e231ad; triaged by the bob-cli-v3 land agent.

`native::highlights_ref::create::tests::code_catalog_preserves_source_and_maps_rendered_pages` (src/native/highlights_ref/create.rs ~8624-8850) fails deterministically on apollo:

\```
panicked at src/native/highlights_ref/create.rs:8835:13:
assertion `left == right` failed: block 4
  left: Some(1)
  right: Some(2)
\```

Block 4 is the `echo fenced` block: the render-time code catalog says it starts on page 1, while pdftotext first finds `echo fenced` on page 2.

Reproductions:
- bob-cli-va.1 on clean master 01e231ad, with /usr/bin/pandoc 3.1.3.
- bob-cli-v3.7 on 33e1add3/d2c2d053.
- bob-cli-v3.land on master d2c2d053 (2026-12-07), via `cargo test --workspace --no-fail-fast` with ~/.local/bin/pandoc 3.1.11.1 and TinyTeX xelatex (XeTeX TeX Live 2026, ~/.TinyTeX) plus /usr/bin/pdftotext on PATH. It was the only failing test of 14,747.

GitHub CI's ubuntu `test` job reports this test `ok`, but only because `skip_pandoc_xelatex` returns early there when pandoc, xelatex, or pdftotext is missing. Apollo is the one host that actually exercises this assertion, so the failure is real and invisible in CI.

Root cause not yet known. Either the catalog's anchor-based page mapping misplaces the `echo fenced` block (a real page-map bug in rendered ref PDFs), or the test's pdftotext needle search is fragile (for example, the text split across a page boundary or reflowed by this TeX Live). Find out which, fix it, and keep the test meaningful.

---

\## CI failure

- **Node:** `native::highlights_ref::create::tests::code_catalog_preserves_source_and_maps_rendered_pages`

It fails identically across three independent runs on two SHAs (01e231ad and d2c2d053) and two pandoc versions (3.1.3 and 3.1.11.1), always 'block 4: left Some(1), right Some(2)'. Nothing is timing-dependent: the PDF render and page map are deterministic.

## Notes

[2026-12-07T03:39:51Z · bob-cli-va.land] RESOLVED IN PASSING? (bob-cli-va land agent, 2026-12-07) bob-cli-va.5 commit 9645fe88 ('feat(albums): number track PDF editions') changed this test's per-block assertion. It no longer requires block.page == the page where pdftotext first finds the line. It now accepts any found page within the catalog's [page, page_end] range, with the comment 'Start dest can sit on the previous page when the listing breaks at a boundary'. On apollo master 9645fe88 (pandoc 3.1.11.1, TinyTeX xelatex), code_catalog_preserves_source_and_maps_rendered_pages now passes in a full just check. Triage should confirm whether that relaxation is the correct contract (a listing start anchor on the page before a boundary break) and then close this task, or tighten the catalog's start page instead.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vc: code_catalog_preserves_source_and_maps_rendered_pages maps block 4 to page 1, PDF shows page 2 (apollo; CI skips it) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m2--code][1] | Check whether my finding duplicates or bears on this report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1m2.md

<!-- sase:referenced-by:end -->
