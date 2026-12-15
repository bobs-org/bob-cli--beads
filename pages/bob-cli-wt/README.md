# Bead: bob-cli-wt — Restore word-budget headroom in bob-mac-capture docs/capture-panel.md and docs/keyboard.md

[Bead Pages](../README.md) / bob-cli-wt

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-we.land` · **Size:** small
**Created:** 2026-12-10 13:35:41 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jz][1] | Earlier over-cap trims of the same mounted Mac reference pages |
| related | [bead:bob-cli-rs][2] | Precedent headroom task that set the 300-word docs_headroom target |
| related | [bead:bob-cli-x4][3] | Sibling headroom task for docs/keyboard.md and capture-panel.md; same approach and docs_headroom target |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jz/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rs/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-x4/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Restore at least 300 words of editing room (the `docs_headroom` target from bob-cli-rs, bob-cli-jz, and bob-cli-ob) in bob-mac-capture `docs/capture-panel.md` and `docs/keyboard.md`. bob-cli mounts them as `docs/reference/mac-capture/capture-panel.md` and `keyboard.md` under the 6000-word reference cap. After bob-cli-we.6 (bob-mac-capture 21a9d9b1), `bob_docs.markdown.count_words` puts capture-panel.md at 5996/6000 and keyboard.md at 5997/6000. The route-scope phases fit their additions by tightening nearby prose. bob-cli `just docs-check` passes today, but the next one-line addition to either page will fail it mid-flight in an unrelated feature.

Don't cut prose; move a self-contained family to its own linked reference page. The suggested candidate is the Inline completion section of capture-panel.md, which now holds the type-expansion, route-scope menu, and route-scope expansion rules. Keep every heading anchor that other pages link to, or update the links. Then run the repo's docs generation and check, and bob-cli `just docs-check` with the linked checkout mounted.

Proposed by bob-cli-we.5 note #3 and bob-cli-we.6 note #3. Triaged by the bob-cli-we land agent.


The docs gate passed under the cap at every bob-cli-we phase, so this is general docs maintenance, not unfinished route-scope work. Restructuring the pages spans families the epic does not own (keyboard shortcuts, previews, record capture).

## +1 Evidence

> **+1** by `bob-cli-x0.land` · 2026-12-11 12:52:46 EST
> **Observed since:** 2026-12-11 12:34:11 EST
>
> Independent report from bob-cli-x0.3 (note #3, PROPOSED FOLLOW-UP), triaged by the bob-cli-x0 land agent: bob-mac-capture 06387930 (⌘P scope filter) left docs/keyboard.md at 5999/6000 by docs-check's count. x0.3 had to trim duplicate prose (Settings bullet, NEW/Tabs restatements) just to add one ⌘P row, so the next keyboard.md edit in any feature will fail bob-cli just docs-check. Raw wc -w: 6041 at 442fb6a0, 6043 at 06387930. The page was already at the cap before the epic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wt: Restore word-budget headroom in bob-mac-capture docs/capture-panel.md and docs/keyboard.md [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x0.land][1] | Candidate duplicate for the x0.3 docs word-cap follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x0.land/README.md

<!-- sase:referenced-by:end -->
