# Bead: bob-cli-py — Debounced hand-edit mirror reads a different note after the \]s walk switches files, writing bogus cross-note LINKED FROM mentions

[Bead Pages](../README.md) / bob-cli-py

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.66.cld` · **Size:** medium
**Created:** 2026-11-25 07:44:38 EST · **Closed:** 2026-11-25 09:06:02 EST

## Description

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/600-plugin-dependency-mirror.js:913 fireDependencyHandEditMirror → 594a-relation-hand-edit.js:314 mirrorMentionHandEdit`

Seen in the vault history (not yet reproduced live in Obsidian):

1. **11-25 06:04, commit `af3064251`.** A walk Ctrl+Enter closed `abby.md#^songs-abby-playlist`. The same commit changed **bob.md**:
   `- 🪢 **LINKED FROM:** [[#^ranked-task-links]] (💬 mentions)` became
   `… • [[abby#^ranked-task-links]] (💬 mentions)`. The same thing happened to `[[abby#^foo]]` on `^fix-task-reqs`.
   `^ranked-task-links` lives in bob.md, not abby.md.
2. **11-25, commit `8546b29eb`.** A keep on `bob.md#^intention-rollovers` added `[[bob#^wait-for-load]]` to a LINKED FROM line in **sase.md**.
3. Later walk steps that crossed into sase.md and dev.md added `[[sase#^…]]` and `[[dev#^…]]` copies to the same lines.
4. `bob task reconcile` strips each bogus entry on its next tick.

How the evidence was gathered: every vault commit on the 11-23, 11-24 and 11-25 mornings was replayed through `bob task reconcile --dry-run -f json`, with `BOB_NOW` set to the commit time, against a `git archive` snapshot. That gave 19 `linked_from_line_updates` that review gestures introduced. See research `research:202611/better_o_and_reconcile_clean_gestures__cld.md` §2.5.

**Likely cause, from reading the code.**
- `fireDependencyHandEditMirror` (`600-plugin-dependency-mirror.js:913`) runs on a 400 ms debounce (`DEPENDENCY_MIRROR_DEBOUNCE_MS`).
- When it fires, it calls `snapshot.editor.getValue()` and `getEditorCursor(snapshot.editor)`. It never checks that the editor still shows `snapshot.parentPath`.
- The ]s walk lands its next row by switching the **same** editor to another note. The re-arm check (`cursor.line === snapshot.editedLine`) then compares line numbers in the wrong file.
- So `mirrorMentionHandEdit(editor, parentPath, oldContent)` (`594a-relation-hand-edit.js:314`) scans the new note's text with the old path. Its mention pairs get the old note as their source path, and it writes them cross-note through `applyRelationFollowUps`.
- `mirrorDependencyHandEdit` receives the same mismatched editor and path, so BLOCKS and Depends-On mirrors are exposed too.

**Suggested fix.**
- Record the file path (and TFile) when the debounce is armed.
- When it fires, check whether the editor's view file is still `parentPath`. If it is not, either read `parentPath` from the vault and use that as "after", or drop the pass. The code comment already says "reconcile heals".
- Do this for both the dependency and mention mirrors.
- Add a regression test that edits in note A, switches the editor to note B inside the debounce window, then fires the timer. It must leave B and every other note unchanged.

**Live repro to try.** With bob-navigation-hotkeys 2.107.x, start the ]s walk. Do Ctrl+Enter (or Alt+F keep) on a walk row in note A, where the next walk row is in note B and B contains a task that mentions another task. Within a second, LINKED FROM lines in B's mention targets gain `[[A#^…]]` entries.


- **Wrong data, written across notes.** This is not just stale data: the bogus entries point at block ids that don't exist in the named note, and they land in notes the gesture never targeted.
- **Churn.** About 19 bogus entries over three morning reviews. Each one is a cross-note write during the walk, plus a reconcile rewrite 0–15 minutes later.
- **More exposure.** The same mismatch reaches the dependency/BLOCKS mirror, so worse writes are possible.
- **Blocks a goal.** It works directly against `^all-ops-reconcile-tasks`, whose goal is for gestures to leave nothing for reconcile to fix.

## Notes

[2026-11-25T14:06:02Z · bob-cli-q4.1] Fixed by mirror-guard: 600a-dependency-mirror-guard.js adds editor-path guard (drop pass when editor no longer shows parentPath, no baseline poisoning), lifecycle cancels pending pass on active-leaf-change/file-open, guards in mirrorDependencyHandEdit/mirrorMentionHandEdit/mirrorRelationHandEdit; nav 2.107.4; 5 new regression tests pass, build:check and docs inventory clean

## +1 Evidence

> **+1** by `research.66.final` · 2026-11-25 08:01:09 EST
> **Observed since:** 2026-11-25 07:49:59 EST
>
> Independently corroborated twice in the same swarm: gem's 7-day vault autopsy (Nov 18-25) attributes 49 file rewrites (~9.3% of all reconcile churn) to stripping these phantom mentions, naming commits 435132736→fb3d0a357 and 718fc075f; and the lead's direct code read confirms fireDependencyHandEditMirror checks only the cursor line, never that the view still shows snapshot.parentPath, while both the re-arm path and the finally block cache snapshot.editor.getValue() under parentPath — so the per-path baseline is poisoned with the other note's bytes, exposing mirrorDependencyHandEdit (BLOCKS lines) to the same mix-up on later edits.

## References

- file:explicit:1a50a8ef5dfc23ee1d6654a8

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-py: Debounced hand-edit mirror reads a different note after the ]s walk switches files, writing bogus cross-note LINKED FROM mentions [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-q4.1][1] | Need mirror bug details for mirror-guard phase | 1 |
| read-by | [agent:research.66.cld][2] | Verify bug bead state after link/update | 1 |
| read-by | [agent:research.66.final][3] | Check whether the mention-mirror bug report matches the swarm findings before corroborating | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q4.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.66.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.66.final/README.md

<!-- sase:referenced-by:end -->
