# Bead: bob-cli-kp — Live Mermaid Highlights PDF test intermittently renders zero diagrams in the full CLI suite

[Bead Pages](../README.md) / bob-cli-kp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-k3.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-k3.6.1.land.md) · **Size:** large
**Created:** 2026-11-11 22:15:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9i][1] | Same Mermaid PDF test source, but the old pdftotext fallback bug is fixed and distinct from this live renderer flake |
| related | [bead:bob-cli-s6][2] | Related diagram-rendering subsystem flake; bob-cli-kp is a distinct live Mermaid PDF test and zero-render failure. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9i/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s6/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-k3.6.1.2, note #3, during owner album catalog sync verification. Its full `just check` CLI target failed `highlights::diagrams::highlights_create_live_mermaid_pdf_is_highlights_safe` with `rendered 0 of 4 Mermaid diagrams`; the same node passed in isolation on the phase tree and on clean master. The phase also reported a BOB_DIR unused-vault isolation diagnostic. Preserve that as an observed companion symptom, not a proven explanation for the rendering failure.

The test is at tests/cli/highlights/diagrams.rs:912. It requires uv, pandoc, xelatex, pdftotext, pdffonts, pdfimages and a discovered browser, then uses a long Unicode/spaced TMPDIR and expects three successful diagrams plus one deliberate invalid-diagram fallback. Investigate full-suite renderer contention, adapter diagnostics and subprocess environment isolation; preserve the three-success/one-fallback and PDF safety assertions. Capture the failing stderr/adapter result and compare unchanged-tree serial and parallel runs before choosing a remedy.

Evidence is the phase's audited note, not a fresh runtime reproduction by this lander. Reported observations: one full-suite failure, followed by isolated passes on the phase tree and clean master; exact aggregate rate and serial reproducibility are not yet established. Album changes do not modify the test, renderer, or adapter. The current lander reviewed the source on ae6a28d0 and all active epic scopes, with no causal active epic found. Same-type and all-type searches plus the recent all-status sweep found no duplicate. Closed bob-cli-9i fixed raw-PDF text fallback without pdftotext and is a distinct defect; this live test already requires pdftotext.

Size large because the failure mechanism is unconfirmed and needs a bounded diagnostic plan before implementation. Keep this outside bob-cli-k3.6.1.

---

\## Flake report

- **Test:** `highlights::diagrams::highlights_create_live_mermaid_pdf_is_highlights_safe`
- **Repro:** `cargo test --test cli; cargo test --test cli highlights::diagrams::highlights_create_live_mermaid_pdf_is_highlights_safe -- --exact --nocapture`

Reported by bob-cli-k3.6.1.2 note #3: one full just check CLI failure rendered 0 of 4 Mermaid diagrams, then isolated passes on the phase tree and clean master. Companion BOB_DIR unused-vault diagnostic; cause unconfirmed. No fresh lander run or precise aggregate failure rate.

## +1 Evidence

> **+1** by `bob-cli-q5.6.1.land` · 2026-11-27 07:01:54 EST
> **Observed since:** 2026-11-27 06:34:34 EST
>
> Related repro from bob-cli-q5.6.1 land, SVG sibling of the Mermaid node: bob-cli just check at dc96ef4c (no Rust source changes since 0e32b956, TMPDIR on disk, /tmp tmpfs 100% full) failed highlights::diagrams::highlights_create_live_svg_pdf_keeps_foreign_object_label (tests/cli/highlights/diagrams.rs:1120) with 'svg: rendered 0 of 1 SVG images' and 'images: 1 SVG image replaced with an Image not printable placeholder', plus the same BOB_DIR unused-vault 'different vault' companion diagnostic; unlike the original report it also failed when rerun in isolation, so the zero-render path may be environment-driven (browser /usr/bin/google-chrome, full /tmp) rather than only suite contention.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kp: Live Mermaid Highlights PDF test intermittently renders zero diagrams in the full CLI suite [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-q5.6.1.land][1] | Candidate duplicate for live SVG highlights PDF failure | 1 |
| read-by | [agent:bob-cli-s0.land--6][2] | Compare this existing Mermaid diagram flake with the bob-cli-s0 full-suite failure before deciding whether to corroborate it. | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.6.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s0.land.md

<!-- sase:referenced-by:end -->
