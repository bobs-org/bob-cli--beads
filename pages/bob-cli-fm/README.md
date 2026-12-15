# Bead: bob-cli-fm — Cycler orders successor offers by localeCompare while Rust orders by PathBuf bytes, so mixed-case note paths number differently across engines

[Bead Pages](../README.md) / bob-cli-fm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fb.land` · **Size:** small
**Created:** 2026-11-01 23:16:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-fb][1] | Keep-moving (KM22) reuses the same comparator; the proposal came from bob-cli-fb.4 note #2 |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fb/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-fb.4 (note #2, PROPOSED FOLLOW-UP), routed by the bob-cli-fb land agent.

The cycler's `successorOfferOrderCompare` (bob-plugins `plugins/task-status-cycler/src/085b-successor-offers.js:733`) breaks anchor/bullet ties by `String(notePath).localeCompare(...)` in both the keep_moving branch and the general branch. The Rust engine orders by `OfferOrderKey = (u8, (usize, usize), PathBuf, u8, usize)` (`src/native/task_complete/successors.rs:76`), and `PathBuf` compares raw bytes per component. The two orders disagree whenever the note paths differ only in case or punctuation, so the same close numbers offers differently in Obsidian than in `bob capture` / Bob Mac Capture. That breaks the §12.2 ORDER / KM22 "anchor then path" contract that both engines must share.

Repro (pure ordering, 2026-11-02):

    node -e 'const p=["projects/beta.md","projects/Zeta.md","projects/alpha_x.md","projects/alphaX.md"];
      console.log([...p].sort((a,b)=>a.localeCompare(b)).join(" "));
      console.log([...p].sort((a,b)=>Buffer.compare(Buffer.from(a),Buffer.from(b))).join(" "))'
    # localeCompare: projects/alpha_x.md projects/alphaX.md projects/beta.md projects/Zeta.md
    # bytes:         projects/Zeta.md projects/alphaX.md projects/alpha_x.md projects/beta.md

End to end: two project offer groups (or two keep_moving groups, KM22) sharing one anchor and bullet, from notes named like `Zeta.md` and `beta.md`. The cycler picker lists beta first and Rust lists Zeta first.

Pre-existing since bob-cli-7c.4 (bob-plugins 310739d, 2026-10-13) for every offer group. Keep-moving reused the comparator unchanged.

Fix direction: replace both `localeCompare` calls with a byte/code-unit comparison that matches Rust `PathBuf` ordering. For ASCII paths, a plain `<`/`>` comparison is enough. For non-ASCII paths, compare UTF-8 bytes per `/` component. Then add a mixed-case cross-engine vector to the successor tests in both repos.

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/src/085b-successor-offers.js:733 successorOfferOrderCompare (vs bob-cli src/native/task_complete/successors.rs:76 OfferOrderKey)`

Proposed by bob-cli-fb.4 (note #2, PROPOSED FOLLOW-UP), routed by the bob-cli-fb land agent.

The cycler's `successorOfferOrderCompare` (bob-plugins `plugins/task-status-cycler/src/085b-successor-offers.js:733`) breaks anchor/bullet ties by `String(notePath).localeCompare(...)` in both the keep_moving branch and the general branch. The Rust engine orders by `OfferOrderKey = (u8, (usize, usize), PathBuf, u8, usize)` (`src/native/task_complete/successors.rs:76`), and `PathBuf` compares raw bytes per component. The two orders disagree whenever the note paths differ only in case or punctuation, so the same close numbers offers differently in Obsidian than in `bob capture` / Bob Mac Capture. That breaks the §12.2 ORDER / KM22 "anchor then path" contract that both engines must share.

Repro (pure ordering, 2026-11-02):

    node -e 'const p=["projects/beta.md","projects/Zeta.md","projects/alpha_x.md","projects/alphaX.md"];
      console.log([...p].sort((a,b)=>a.localeCompare(b)).join(" "));
      console.log([...p].sort((a,b)=>Buffer.compare(Buffer.from(a),Buffer.from(b))).join(" "))'
    # localeCompare: projects/alpha_x.md projects/alphaX.md projects/beta.md projects/Zeta.md
    # bytes:         projects/Zeta.md projects/alphaX.md projects/alpha_x.md projects/beta.md

End to end: two project offer groups (or two keep_moving groups, KM22) sharing one anchor and bullet, from notes named like `Zeta.md` and `beta.md`. The cycler picker lists beta first and Rust lists Zeta first.

Pre-existing since bob-cli-7c.4 (bob-plugins 310739d, 2026-10-13) for every offer group. Keep-moving reused the comparator unchanged.

Fix direction: replace both `localeCompare` calls with a byte/code-unit comparison that matches Rust `PathBuf` ordering. For ASCII paths, a plain `<`/`>` comparison is enough. For non-ASCII paths, compare UTF-8 bytes per `/` component. Then add a mixed-case cross-engine vector to the successor tests in both repos.


Obsidian and bob capture/Bob Mac Capture number and order the same close's offers differently when tied groups come from notes whose paths differ in case or punctuation. Every offer group is affected, including keep_moving (KM22).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fm: Cycler orders successor offers by localeCompare while Rust orders by PathBuf bytes, so mixed-case note paths number differently across engines [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.grk][1] | Verify remaining small/medium product-bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
