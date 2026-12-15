# Bead: bob-cli-4e — BulletPropertyPickerModal onClose never runs the Task Card cleanup (shadowed duplicate onClose)

[Bead Pages](../README.md) / bob-cli-4e

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-47.land` · **Size:** small
**Created:** 2026-10-04 10:17:15 EDT · **Closed:** 2026-10-26 08:21:56 EDT

## Description

Proposed by bob-cli-47.3 (PROPOSED FOLLOW-UP note #1) and triaged by the bob-cli-47 land agent.

Repo: bob-plugins (linked). Before the bob-cli-47 split, `BulletPropertyPickerModal` in
`plugins/bob-navigation-hotkeys/main.js` defined `onClose()` twice (main.js at c3349aa /
c1762af^, about lines 27575 and 30051). In a class body the later definition wins, so the
first one has been dead since c0ff974 ("render compact Task Card view", 2026-10-03). The
dead body was the Task Card cleanup:

\```js
onClose() {
  if (this.modalEl) {
    this.modalEl.removeClass("bob-task-card-modal");
    this.modalEl.removeClass("bob-task-card-wide");
  }
  this.linkResolving = false;
  this.taskCardDispatching = false;
  if (this.plugin && this.plugin.activeBulletPropertyPicker === this) {
    this.plugin.activeBulletPropertyPicker = null;
  }
  super.onClose();
}
\```

The split (c1762af) kept behavior byte-identical: it kept only the live body, which now
sits in `plugins/bob-navigation-hotkeys/src/350-picker-task-card.js` (`onClose`, about
line 608). That body clears `activeBulletPropertyPicker`, sets `vaultStageRefreshId = -1`,
calls `clearPendingBatch()`, then `super.onClose()`. It never removes the
`bob-task-card-modal` / `bob-task-card-wide` classes and never resets `linkResolving` or
`taskCardDispatching`.

Root cause: the Task Card cleanup was added as a second `onClose` method instead of being
merged into the existing one. Likely fix: fold the dead body's class removal and flag
resets into the live `onClose` in the 350 fragment, run `npm run build`, add a focused
test, and patch-bump the plugin.

---

\## Bug

- **Location:** `plugins/bob-navigation-hotkeys/src/350-picker-task-card.js BulletPropertyPickerModal.prototype.onClose (bob-plugins)`

`git show c1762af^:plugins/bob-navigation-hotkeys/main.js | sed -n '/^class BulletPropertyPickerModal/,$p' | grep -n '^  onClose()'` prints two matches (class-relative lines 680 and 3156). On the current tree, the live `BulletPropertyPickerModal.prototype.onClose` (src/350-picker-task-card.js) contains no `removeClass("bob-task-card-modal")`, `linkResolving = false`, or `taskCardDispatching = false`. Behavioral repro: open the Task Card (Ctrl+Shift+P), close it, and inspect `picker.modalEl.classList` / `picker.linkResolving` on the same instance. The task-card classes and flags are still set.


Probably low. Each Ctrl+Shift+P builds a new modal instance, so stale classes or flags only matter if a closed instance is reopened or keeps receiving async callbacks, for example a link resolution that finishes after close. The dead code is misleading, though: it looks like close-time cleanup that never runs.

## Notes

[2026-10-26T12:21:56Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.land] Fixed in bob-plugins c07b125 (batch 11 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.2): the live BulletPropertyPickerModal onClose in plugins/bob-navigation-hotkeys/src/350-picker-task-card.js now removes bob-task-card-modal/bob-task-card-wide and resets linkResolving/taskCardDispatching before super.onClose(), without reordering route-cancel or review-settle; no duplicate onClose remains. Lander verified the source on master 04c61c7, re-ran scripts/test-navigation-hotkeys-picker-lifecycle.cjs (18/18 pass, including the new open/close cleanup test), and confirmed vault bob-navigation-hotkeys 2.56.4 main.js is byte-identical to the repo.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4e: BulletPropertyPickerModal onClose never runs the Task Card cleanup (shadowed duplicate onClose) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.2][1] | Need bug details for task-card-close-cleanup phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][2] | Confirm close status | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][3] | Batch-11 phase scope and baseline for the successor epic plan | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
