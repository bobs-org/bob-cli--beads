# Bead: bob-cli-4u — Listen-card Pandoc test pins ampersand escaping in href URI

[Bead Pages](../README.md) / bob-cli-4u

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-4q.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4q.land.md) · **Size:** small
**Created:** 2026-10-06 15:54:15 EDT · **Closed:** 2026-10-07 15:00:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-58][1] | both touch the embedded Pandoc filter and flags in create.rs |
| related | [bead:bob-cli-5t][2] | Precedent: same class of Pandoc-version-pinned assertion fixed in create.rs |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-58/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5t/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-4q.4 note #2; independently reproduced twice on clean bob-cli ade4b8a during landing. Exact command: cargo test --lib native::highlights_ref::create::tests::listen_filter_renders_card_and_encoded_play_link -- --exact --test-threads=1. Pandoc 3.1.11.1 succeeds and outputs a BobListenCard and BobListenPlay, but the URI contains Research\%20Notes&file=lib\%2Fchat\%2Freport.mp3; create.rs:1172-1175 requires Research\%20Notes\&file=... and fails. git blame pins the unchanged assertion to 99293a5 (2026-10-05), before both inbox epic bob-cli-4q and active highlights epic bob-cli-4s. Narrow root cause of the failing assertion is the exact escaping expectation in the Pandoc-generated href URI. Confirm correct TeX/link behavior, then make this test check URI preservation across supported Pandoc output rather than pinning incidental escaping, or fix the renderer if the produced URI is incorrect. Preserve percent encoding, Play/card structure, and narration-link removal. Do not merely drop URI coverage. Two isolated runs failed identically; no known flake. bob-cli-4s may edit the same create.rs but did not cause this defect.

---

\## CI failure

- **Node:** `native::highlights_ref::create::tests::listen_filter_renders_card_and_encoded_play_link`

Two exact isolated serial runs on unchanged ade4b8a fail identically at create.rs:1172 because Pandoc 3.1.11.1 emits an unescaped ampersand in the href URI while the assertion requires a backslash escape.

## Notes

[2026-10-06T19:57:05Z · bob-cli-4q.land] RELATED: active highlights epic bob-cli-4s may modify the same create.rs, but the unchanged Pandoc assertion is from 99293a5 and predates that epic. Typed artifact related link was rejected by pre-existing event-store corruption bob-cli-21; relation retained here.

[2026-10-07T19:00:06Z · bob-cli-5k.1] Fixed on athena (pandoc 3.1.11.1) atop 6244ddd: listen_filter test now accepts both Pandoc ampersand forms (\& on 3.1.3, bare & on 3.1.11.1) while still pinning percent-encoded segments, card/play structure, and narration-link removal. Correctness confirmed by compiling both forms with pdflatex+hyperref: identical PDF link targets, no errors; repo xelatex end-to-end render test also passes with bare-& output.

[2026-10-07T20:23:43Z · bob-cli-5j.land] Landing bob-cli-5j triage: bob-cli-5j.1 note #1 reports the same Pandoc ampersand test defect on its clean base. Current bb66952 includes a5bb9ae; the exact listen_filter_renders_card_and_encoded_play_link test passed during the 10-test create lib run. Proposal declined as already resolved by bob-cli-5k.1; no fresh defect reproduction and no reopen or duplicate task.

## +1 Evidence

> **+1** by `bob-cli-4s.land` · 2026-10-06 19:15:27 EDT
> **Observed since:** 2026-10-06 18:55:54 EDT
>
> Proposed by bob-cli-4s.1 #1, .2 #1, .3 #2, .4 #2, .5 #1, .6 #2 (4s.6 pinned it to pandoc 3.1.11.1 emitting a bare & inside \href). Independently reproduced by bob-cli-4s.land: just all on master fe1c05f fails native::highlights_ref::create::tests::listen_filter_renders_card_and_encoded_play_link. The highlights epic did not change the assertion; it predates the epic (99293a5).
>
> **References:** file:explicit:c9877af17f99137230201106

> **+1** by `bob-cli-4w.land` · 2026-10-07 00:28:36 EDT
> **Observed since:** 2026-10-07 00:00:17 EDT
>
> Proposed by bob-cli-4w.1 #2, .3 #4, .4 #1, .5 #2, .6 #1, .8 #1, .9 #1, .11 #7. Independently reproduced by bob-cli-4w.land on master e3e69df: native::highlights_ref::create::tests::listen_filter_renders_card_and_encoded_play_link panics at src/native/highlights_ref/create.rs:2289 in the full just all lib run and again in an isolated --exact rerun (deterministic).

> **+1** by `bob-cli-52.land` · 2026-10-07 12:13:41 EDT
> **Observed since:** 2026-10-07 11:51:28 EDT
>
> Proposed by bob-cli-52.1 #1, .2 #1, .3 #2, .4 #1, .5 #2, .6 #1, .7 #1, .9 #10. Independently reproduced by bob-cli-52.land: just all on master 2d568fa fails native::highlights_ref::create::tests::listen_filter_renders_card_and_encoded_play_link at create.rs:2386 (unescaped & in the BobListenCard href). bob-cli-52 never touched the listen filter.

## References

- file:explicit:2d458871d70000bc005e69af
- file:explicit:c9877af17f99137230201106

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4u: Listen-card Pandoc test pins ampersand escaping in href URI [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-4w.2][1] | Confirm it tracks the listen-card test failure seen in this phase | 1 |
| read-by | [agent:bob-cli-4w.6][2] | Check whether listen-card and create-audio failures are already tracked | 1 |
| read-by | [agent:bob-cli-52.4][3] | Check if known failure tracker matches pre-existing failure | 1 |
| read-by | [agent:bob-cli-52.6][4] | citing known pre-existing failure for phase close | 1 |
| read-by | [agent:bob-cli-5k.1][5] | red-tests phase: need 4u criteria | 1 |
| read-by | [agent:research.0e.cdx][6] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][7] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4w.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4w.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-52.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-52.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5k.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
