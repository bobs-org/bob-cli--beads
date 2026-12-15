# Bead: bob-cli-x4 — Restore word-budget headroom in bob-mac-capture docs/refs.md (5993/6000 after ⌘P scope filter)

[Bead Pages](../README.md) / bob-cli-x4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-x0.land` · **Size:** small
**Created:** 2026-12-11 12:53:02 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wt][1] | Sibling headroom task for docs/keyboard.md and capture-panel.md; same approach and docs_headroom target |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wt/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Restore at least 300 words of editing room (the docs_headroom target set in bob-cli-rs, bob-cli-jz, and bob-cli-ob) in bob-mac-capture docs/refs.md. bob-cli mounts this page under the 6000-word reference cap as docs/reference/mac-capture/refs.md. After bob-mac-capture 06387930 (bob-cli-x0.3, the ⌘P scope filter), docs-check puts refs.md at 5993/6000, and raw `wc -w` gives 6020 at 442fb6a0 and 6019 at 06387930. The phase fit its additions to "The panel", "Data", "Updates", and "Tabs" by trimming duplicate prose. bob-cli `just docs-check` passes today, but the next Bob Refs feature that documents itself will fail it mid-flight. Don't cut prose. Move a self-contained family to its own linked reference page. Candidates are the Tabs (Highlights tabs) section and the Highlights-save/scan material. Keep every heading anchor other pages link to, or update the links. Then run the repo's `just docs-check`, and bob-cli `just docs-check` with the linked checkout mounted. Proposed by bob-cli-x0.3 note #3 and triaged by the bob-cli-x0 land agent. docs/keyboard.md, which that note also named, is already covered by bob-cli-wt and was corroborated there.


The page was already at the cap before bob-cli-x0. The epic's net change was about -1 raw word, and its docs gate passed. This is general docs maintenance for the Bob Refs reference page, not unfinished scope-filter work, and the restructuring spans sections the epic did not own (Highlights tabs, saves, scans).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x4: Restore word-budget headroom in bob-mac-capture docs/refs.md (5993/6000 after ⌘P scope filter) [ready]"]
```
