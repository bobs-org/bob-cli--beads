# Bead: bob-cli-95 — Counted same-note Depends-On add fails to plan when the prerequisite sits above the sources and BLOCKS mirroring is on

[Bead Pages](../README.md) / bob-cli-95

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.8u` · **Size:** medium
**Created:** 2026-10-18 08:06:09 EDT · **Closed:** 2026-10-24 12:10:28 EDT

## Description

Found while fixing the Ctrl+Shift+B cursor/viewport jump (bob-navigation-hotkeys 2.45.2). Repo: bob-plugins (linked); pre-existing, not caused by that change.

`planCountedLocalTaskDependency` (`plugins/bob-navigation-hotkeys/src/270-counted-batches.js`) processes the counted sources bottom-to-top and assumes "edits only shift lines below the current parent, so every still-pending source retains its snapshot index". That stopped being true once Depends-On writes mirror a generated `🧱 BLOCKS:` line under a same-note prerequisite: when the prerequisite is *above* the sources, planning the lowest source inserts a BLOCKS line above the remaining sources and shifts them down, so their snapshot `target.line` now points at the wrong line.

Reproduction (Node, `scripts/navigation-dependencies-stage-harness.cjs` helpers):

\```js
const content = ["- [ ] #task Target ^target", "- [ ] #task First ^first", "- [ ] #task Second ^second"].join("\n");
const session = { explicit: true, targets: [
  { line: 1, rawLine: "- [ ] #task First ^first" },
  { line: 2, rawLine: "- [ ] #task Second ^second" } ] };
helpers.planCountedLocalTaskDependency(content, session,
  { line: 0, rawLine: "- [ ] #task Target ^target", existingIdField: null, existingBlockId: "target" },
  "Tasks.md", { blocksLinesEnabled: true, vaultFiles: ["Tasks.md"], resolveLinkpath: () => "Tasks.md" });
// -> { valid: false, error: "Could not plan dependency navigation for every source task" }
// with blocksLinesEnabled: false the same call succeeds and links both sources.
\```

In the real gesture (`N<Ctrl+Shift+B>` on two sources below one same-note prerequisite, `dependencies.blocks_lines` on, the default) the user sees "Could not plan dependency navigation for every source task" and nothing is written.

The vault/cross-note counted writers in `src/420-picker-counted-dependency.js` (~l.333 and ~l.603) have the same class of problem for the freshness stamp: they call `stampDependencyParentLine(nextWorking, target.line)` at the pre-write line even though the plan may have shifted the dependent (`plan.parentLineNext` is the post-plan line; `applyDependencyEdit` in `580-plugin-properties-and-dependency-edit.js` already uses it).

Fix direction: thread each pending source's line through the accumulated line edits (`mapLineThroughLineEdits` / `plan.parentLineNext`) instead of reusing snapshot indexes, stamp at `plan.parentLineNext`, and add counted tests with the prerequisite above the sources.

---

\## Bug

- **Location:** `plugins/bob-navigation-hotkeys/src/270-counted-batches.js: planCountedLocalTaskDependency; src/420-picker-counted-dependency.js stampDependencyParentLine(target.line)`

planCountedLocalTaskDependency with Target above two same-note sources and blocksLinesEnabled: true returns valid:false ("Could not plan dependency navigation for every source task"); the same call with blocksLinesEnabled: false links both sources. Script is in the description.

N<Ctrl+Shift+B> on several tasks below a same-note prerequisite refuses and writes nothing under the default blocks_lines setting; counted vault paths can stamp [fresh::] on the wrong line.

## Notes

[2026-10-24T14:16:54Z · bob-cli-an.6.6.6.5.6.2] Evidence for blocks-shift fix: counted planners now map every tracked source through plan.lineEdits (270 pure planner, 420 remove + vault loops) with parentLineNext stamping and mapped cursorLine; writer maps cursor through Pomodoro cleanup. Baseline fixture now plans valid:true with both sources, reverse BLOCKS row lists both, cursor on First (line2) not BLOCKS. Covered by hotkeys-dependencies + stage-stale-guards vault tests (same-note add/remove, cross-note control, one undo). Plugin 2.56.3 deployed and synced; leaving open for parent lander.

[2026-10-24T16:10:28Z · bob-cli-an.6.6.6.5.6.land--1] Verified in batch-6 landing: phase .2 source/commits and regression confirm counted same-note dependency planning maps pending source lines through accumulated edits when a prerequisite above gains BLOCKS; freshness stamps use post-plan parentLineNext, including cross-note writers. BLOCKS on/off and cross-note coverage pass in focused 91/91 and full plugin 3560/3560 suite; validate 7/7, deployment recorded by phase. No remaining integration defect.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-95: Counted same-note Depends-On add fails to plan when the prerequisite sits above the sources and BLOCKS mirroring is on [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.land][1] | Batch 6 successor planning by bob-cli-an.6.6.6.5 lander: rank candidate | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
