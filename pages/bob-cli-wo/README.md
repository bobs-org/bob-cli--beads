# Bead: bob-cli-wo — bob ref create dry run on a 600-page local PDF takes ~95 s in release, outside the outline code

[Bead Pages](../README.md) / bob-cli-wo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.land.md) · **Size:** large
**Created:** 2026-12-10 13:02:59 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wn][1] | Same local-PDF create path; the slow large-PDF dry run was measured on the mutool-repaired copy of the PDF this task cannot load |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wn/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-wa.9 (verify phase, note #4) and triaged by the bob-cli-wa land agent.

A dry run of `bob ref create <local.pdf> -t books -W -d` on a 613-page, 25 MB PDF (a `mutool clean`-repaired copy of Designing Data-Intensive Applications) took about 95 s with a release build, and more than 15 minutes with a debug build. `-W` skips chapter-outline work, so the time is spent in the general local-PDF create path (load, metadata, highlight/annotation extraction, or preview rendering), not in the books outline code.

Root cause is not yet known; this needs a profile (for example `perf record` or `cargo flamegraph` on the release binary against a large generated PDF) before choosing a fix. A dry run should not be minutes long for a normal-size book.

---

\## Bug

- **Location:** `bob ref create local-PDF route (src/native/highlights_ref create/local path)`

Generate or pick a ~600-page, ~25 MB PDF, build release (`cargo build --release`), and time `bob ref create big.pdf -t books -W -d -N big_test -P gtd`. Expect tens of seconds; compare with `-t papers -d` and profile the hot path.


Filing a large book PDF (and previewing it with -d) blocks the terminal for minutes; capture jobs and scan intake inherit the same cost.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wo: bob ref create dry run on a 600-page local PDF takes ~95 s in release, outside the outline code [ready]"]
```
