# Bead: bob-cli-kg — Drop #prj and #hide from picker and Task Card display text

[Bead Pages](../README.md) / bob-cli-kg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.dc--code` · **Size:** medium
**Created:** 2026-11-11 15:12:56 EST

## Description

\## Feature proposal

Picker rows and Task Card display text should drop machine-managed `#prj` (the identity partner immediately after `#task`, any case) and exact `#hide` the same way they already drop `#ref`.

`taskWikilinkSearchText` in `plugins/block-id-prompt/src/031-task-wikilink-rules.js` (copied in `bob-navigation-hotkeys/src/256-task-split-plan.js`) skips `#task` plus a following `#ref`. Extend that drop so `#task #prj Ship it #hide ^prj` displays as `Ship it`, matching `📖 Harness Engineering` for `#task #ref`. `#prj_is_blocked` and `#hidden` stay. Vault text is unchanged.

Conformance lives beside `scripts/test-block-id-prompt-ref-picker-text.cjs`. Contract: `docs/task-tag-marks.md` currently lists this as a non-goal deferred from plan:202611/prj_hide_tag_marks.md.

\## Why out of scope

ACE decision `pickers=defer` on plan:202611/prj_hide_tag_marks.md limited that implementation to Live Preview, Reading view, and Tasks-row CSS marks. Picker and Task Card display-text parity was explicitly deferred.

---

\## Feature proposal

Drop `#prj` (identity partner after `#task`) and exact `#hide` from picker and Task Card display text, matching the existing `#ref` drop in `taskWikilinkSearchText`.


ACE decision pickers=defer on plan:202611/prj_hide_tag_marks.md limited this turn to Live Preview, Reading view, and Tasks-row CSS marks.

## References

- [plan:202611/prj\_hide\_tag\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/prj_hide_tag_marks.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kg: Drop #prj and #hide from picker and Task Card display text [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dc--code][1] | Confirm the picker follow-up bead is ready with the plan ref | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dc.md

<!-- sase:referenced-by:end -->
