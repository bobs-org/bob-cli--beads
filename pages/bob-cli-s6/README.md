# Bead: bob-cli-s6 — Native Mermaid diagram swap unit test flakes in full just check

[Bead Pages](../README.md) / bob-cli-s6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-s0.land--6` · **Size:** large
**Created:** 2026-11-29 20:47:06 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kp][1] | Related diagram-rendering subsystem flake; bob-cli-kp is a distinct live Mermaid PDF test and zero-render failure. |
| related | [bead:bob-cli-u1][2] | Related full-suite Pandoc flake, but different failing node and no established common root cause |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kp/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u1/README.md

<!-- sase:links:end -->

## Description

\# bob-cli diagram swap test flake evidence

The full `just check` in monitor `fmjwqkaydh3b` failed `native::highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width` in `-p bob-obsidian --lib` (8351 passed, 1 failed, 5 ignored). At `src/native/highlights_ref/diagrams.rs:2209`, the observed Pandoc AST still contained the local `Image` `figure.svg` with width `50%` after the test expected replacement.

The test passed when rerun alone on the unchanged tree. A later full `just check` in monitor `n642axe16d0x` passed (exit 0) with the bob-cli source tree unchanged. Observed rate: one failure in two full-suite runs; one isolated run passed. Serial reproduction: not observed (0/1 isolated runs).

The existing open task bob-cli-kp covers a different live Mermaid PDF integration test and a different failure (`rendered 0 of 4 Mermaid diagrams`); it is related subsystem context, not a duplicate.

---

\## Flake report

- **Test:** `src/native/highlights_ref/diagrams.rs::swap_replaces_local_svg_image_and_keeps_caption_width`
- **Repro:** `cargo test -p bob-obsidian --lib native::highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width -- --exact`

Full just check failed once (8351 passed, 1 failed, 5 ignored); the isolated test passed once; a later full just check passed on unchanged Bob CLI source. Full-suite failures: 1/2. Serial reproduction: 0/1.

## +1 Evidence

> **+1** by `1m2--code` · 2026-12-12 09:20:34 EST
> **Observed since:** 2026-12-12 08:06:09 EST
>
> Root cause found. Both callers of the test helper swap_native (src/native/highlights_ref/diagrams.rs ~1727: swap_preserves_identifier_and_drops_source_in_native and swap_replaces_local_svg_image_and_keeps_caption_width) use TempDir::new("swap-native"), whose path is only name plus process id. Run in parallel, they delete and overwrite each other's results.json, so pandoc sees the other test's results. Seen on athena at 9ce4b7f3 (2026-12-12): one of two full 'just check' runs failed swap_preserves_identifier_and_drops_source_in_native at diagrams.rs:1789 with 'Mermaid renderer unavailable'. It then passed 30/30 alone, 15/15 with its module at 16 threads, and 6/6 full lib runs. Likely fix: give each call its own directory (tempfile::tempdir or a counter).

> **+1** by `bob-cli-xs.land` · 2026-12-14 09:42:59 EST
> **Observed since:** 2026-12-14 09:29:12 EST
>
> Independent evidence from epic bob-cli-xs, triaged by its land agent: bob-cli-xs.3 (note #2) and bob-cli-xs.13 (note #7) each hit this swap flake once in a full just check on 2026-12-13 and 2026-12-14. Both passed on rerun, and neither phase touched diagrams code. bob-cli-xs.3 found the same root cause as the earlier +1: both callers of swap_native use TempDir::new("swap-native"), whose path is only name plus process ID, so parallel tests overwrite each other's files. A per-call counter or tempfile::tempdir fixes it.

> **+1** by `bob-cli-y6.10.1.land` · 2026-12-15 08:47:04 EST
> **Observed since:** 2026-12-15 08:19:21 EST
>
> Proposed by bob-cli-y6.10.1.2 (note #2), recorded by the bob-cli-y6.10.1 land agent: native::highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width failed once in a full just check during that phase (pandoc: doc.md withBinaryFile does not exist in the agent tmp dir), then passed 3/3 alone. That phase changed no highlights code. The landing's own full just check on de1fecac6 plus doc edits passed (15908 tests, 0 failed).

## References

- file:explicit:286e95465ad3883d4992327c

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s6: Native Mermaid diagram swap unit test flakes in full just check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m2--code][1] | Check whether my +1 was recorded before retrying | 2 |
| read-by | [agent:bob-cli-s0.land--6][2] | Check whether the flake bead remains valid and whether its ready transition was recorded after validation reported a malformed event stream. | 2 |
| read-by | [agent:bob-cli-s0.land--7][2] | Confirm the previously triaged diagram test flake and its evidence before deciding whether a duplicate task is needed | 1 |
| read-by | [agent:bob-cli-s0.land--8][2] | Confirm the existing diagram flake task is already recorded; avoid creating a duplicate | 1 |
| read-by | [agent:bob-cli-tu.land][3] | Compare the related full-suite Pandoc flake before deciding whether callout failure is distinct | 1 |
| read-by | [agent:bob-cli-xs.13][4] | Is this the known diagrams flake | 1 |
| read-by | [agent:bob-cli-xs.3][5] | Check whether it tracks the diagrams swap flake seen in just check | 1 |
| read-by | [agent:bob-cli-xs.land][6] | Check the diagrams flake duplicate | 1 |
| read-by | [agent:bob-cli-y6.10.1.land][7] | Candidate duplicate for the flaky diagram swap test reported by y6.10.1.2 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1m2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s0.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.3/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md

<!-- sase:referenced-by:end -->
