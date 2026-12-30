# Bead: bob-cli-1ay — capture-parse calls an unfinished %o:, # or ~ ready when the route comes from @@route

[Bead Pages](../README.md) / bob-cli-1ay

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1av](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1av/README.md) · **Size:** small
**Created:** 2026-12-30 09:25:16 EST

## Description

In a draft with a plain `@@route`, `bob capture-parse` reports some unfinished items as
ready. `inherit_editor_global_destination` in
`src/native/capture_language/editor_parse.rs` sets `item.needs = global.needs.clone()`
and puts back only the dependency needs. An unfinished tag, type or relation loses its
need, so the parse says `mode: task` with `needs: []` while `bob capture` refuses the
same draft. The same item with `@route` reports the need correctly.

| Item text | `@work` needs | `@@work` needs |
| --- | --- | --- |
| `Two … %o:` | `task_tag` | none |
| `Two … #` | `task_type` | none |
| `Two … ~` | `relation_target` | none |
| `Two … ~foo:bar\|` | `relation_label` | none |

Measured with bob 0.10.0+372.gf815557. The three SASE needs (`sase_block`,
`sase_payload`, `sase_block_close`) are lost at the same line, and `bob-cli-1av` fixes
those, because they stop `%sa` and `%o:a` from opening a recipe. Do this after it lands,
and extend its tests: every unfinished marker should give the same `mode` and `needs`
under `@@work` as under `@work`.

---

\## Bug

- **Location:** `src/native/capture_language/editor_parse.rs, inherit_editor_global_destination`

Run bob capture-parse -f json -- 'Two @@work %o:' and compare mode and needs with 'Two @work %o:'. The first says task and [], the second says incomplete and [task_tag]. bob capture --dry-run refuses both.

Bob Mac Capture treats the draft as ready and shows a refused preview instead of the hint for the unfinished marker. Nothing wrong is written.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ay: capture-parse calls an unfinished %o:, # or ~ ready when the route comes from @@route [open]"]
```
