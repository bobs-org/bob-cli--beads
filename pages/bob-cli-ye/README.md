# Bead: bob-cli-ye — Same-note Task Split always rolls back: staged task text keeps its newline, so the anchor never resolves

[Bead Pages](../README.md) / bob-cli-ye

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md) · **Size:** small
**Created:** 2026-12-15 02:46:05 EST

## Description

Proposed by bob-cli-y6.11.1.1 (PROPOSED FOLLOW-UP note #1); confirmed and filed by the bob-cli-y6.11.1 land agent at bob-plugins be303867.

Root cause: `applyTaskSplitSameNote` (bob-navigation-hotkeys/src/653-plugin-task-split.js:833-841, unchanged since 0e8c70b7f on 2026-11-25) takes `stagedTaskText` from `taskSplitLines(after)` (256-task-split-plan.js:453), which keeps each line's trailing `\n`. `navTaskSettleLineBlockId(stagedTaskText)` -> `getTrailingBlockId` then returns null (its trailing-ID regex does not allow the newline), and `navResolveSettledTaskAnchor` gets no blockId plus a `text` that never equals any settled line. The anchor is null, so the gesture restores the source and shows "Split task anchor could not be resolved; the split was rolled back".

Repro (node, bob-plugins root, harness helpers):
  const after = "- [ ] #task Upgrade the build [created:: 2026-12-15] ^upgrade\n  - Ping Alice\n- [ ] #task Ping Alice [created:: 2026-12-15] ^ping-alice\n";
  helpers.navResolveSettledTaskAnchor(after, {path:"x.md", line:3, blockId:"", text:"- [ ] #task Ping Alice [created:: 2026-12-15] ^ping-alice\n"})  -> null
  same call with the text's "\n" stripped and blockId "ping-alice" -> line 3
The phase worker also reproduced the full gesture on clean base 0e1378b8 with a passthrough applyNavSettledEditorWrite (`- [ ] #task Upgrade … ^upgrade` / `  - Ping Alice …`, cursor on line 1).

Fix: strip the ending (`taskSplitStripEnding`) before the block-ID lookup and the identity text, add a gesture test that runs the same-note split through a settled write, and confirm live in Obsidian.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/653-plugin-task-split.js applyTaskSplitSameNote (stagedTaskText from taskSplitLines)`

Run navResolveSettledTaskAnchor on the planned contents with text = taskSplitLines(after)[taskLine] (newline kept): null; strip the newline: resolves. Live: Task Split a bullet into a task in the same note; the notice says the split was rolled back.

Every same-note Task Split gesture in Obsidian rolls back its write, so splitting a bullet into a task in the same note does nothing but show an error notice.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ye: Same-note Task Split always rolls back: staged task text keeps its newline, so the anchor never resolves [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.9.1.land][1] | Check whether this Task Split rollback was caused by epic bob-cli-y6.9.1's stamp_birth change | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md

<!-- sase:referenced-by:end -->
