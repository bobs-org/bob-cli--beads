# Bead: bob-cli-9i — Mermaid PDF tests read compressed PDF bytes as text when pdftotext is absent

[Bead Pages](../README.md) / bob-cli-9i

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-99.land` · **Size:** small
**Created:** 2026-10-18 16:08:40 EDT · **Closed:** 2026-10-25 11:01:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9z][1] | Another test that depends on a host tool (pdftotext); fix both together before adding clean-runner CI |
| related | [bead:bob-cli-kp][2] | Same Mermaid PDF test source, but the old pdftotext fallback bug is fixed and distinct from this live renderer flake |
| related | [bead:bob-cli-uq][3] | Same skip-with-reason remediation already applied to the Mermaid diagram pdftotext tests |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9z/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kp/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uq/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `native::highlights_ref::create::tests::diagrams_swap_pdf_error_keeps_note_and_source`

Repeated by phases 99.1, 99.2, 99.4 on unchanged code and independently at 47036193: cargo test --lib diagrams_ reports 8 passed/2 failed in 13.39s. diagrams_swap_pdf_error_keeps_note_and_source searches compressed PDF bytes for visible source text; diagrams_absent_results_match_unhooked_pdf compares different raw PDFs as text. command -v pdftotext finds no binary. Both pdf_haystack helpers (src/native/highlights_ref/create.rs:4549 and tests/cli/highlights/diagrams.rs:56) deliberately fall back to String::from_utf8_lossy on the PDF file when pdftotext is unavailable or fails. That is not a valid text extraction and also allows false passing negative assertions. Require/gate real text extraction for text assertions, or supply an honest supported extractor; keep pure contract tests running. Verify the missing-tool path and the normal extractor path. The same helper explains the five CLI Mermaid failures reported by 99.2; rerun that family and record actual node IDs. These helpers came from closed epic bob-cli-8y, not an active epic. The distinct lifted-link failure stays with active bob-cli-87.

## Notes

[2026-10-25T15:01:42Z · bob-cli-an.6.6.6.5.6.5.5.6.6.land] Fixed by 3eebe47f (batch-10 phase bob-cli-an.6.6.6.5.6.5.5.6.6.4) and ba523746 (lander). The String::from_utf8_lossy raw-PDF fallback is gone from all three pdf_haystack helpers (create.rs, note_snapshot/profile.rs, tests/cli/highlights/diagrams.rs). Text assertions now require pdftotext and skip with a reason when it is missing. skip_real_diagram_render gained the pdftotext gate. ba523746 resolves the +1's remaining point: only the text-asserting CLI tests are pdftotext-gated, and the render-only no-Mermaid and scale-warning tests run without it. pandoc_maps_every_contract_construct_to_tex needs only pandoc. Lander verification with pdftotext hidden from PATH: lib diagrams_/tall_/short_diagram 19/19 and CLI highlights::diagrams 12/12 pass. With pdftotext present, just check passes: 18 suites, 5657 passed, 0 failed.

## +1 Evidence

> **+1** by `bob-cli-9j.land` · 2026-10-18 19:49:44 EDT
> **Observed since:** 2026-10-18 19:34:17 EDT
>
> Relayed by bob-cli-9j.land from bob-cli-9j.1 note 2: just check at 5ec1390e showed the same clean-base Mermaid PDF text failures, with pdftotext absent on apollo. Later, b9788c45 (bob-cli-9j.2) gated both skip_pandoc_xelatex helpers (src/native/highlights_ref/create.rs and tests/cli/highlights/diagrams.rs) on pdftotext, so on 930b3495 'cargo test --lib -- diagrams_ lifted pandoc_maps_every_contract_construct_to_tex' passes 11/11 by skipping. The String::from_utf8_lossy fallback in pdf_haystack (create.rs:4552) is still present, and pure contract tests now skip with the extractor tests, so the remedy described here (gate only the text assertions and drop the lossy fallback) is still open.

## References

- file:explicit:2ad4163e19db21052bd615c2

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9i: Mermaid PDF tests read compressed PDF bytes as text when pdftotext is absent [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.4][1] | Need task bead baseline for mermaid pdftotext phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][2] | Confirm landing status | 2 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
