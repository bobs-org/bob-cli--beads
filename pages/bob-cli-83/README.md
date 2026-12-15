# Bead: bob-cli-83 — Bob Mac Capture 'Expand template' editor action backed by bob capture -E

[Bead Pages](../README.md) / bob-cli-83

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-7w.land` · **Size:** medium
**Created:** 2026-10-15 17:30:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7w][1] | Source epic; phase bob-cli-7w.5 proposed this action (mac_expand_action=no auto-decision) |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7w/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add an "Expand template" editor action to Bob Mac Capture. It replaces a bulk-template
draft with its expansion as one undoable edit, using `bob capture -E -f json` (shipped
by bob-cli-7w.1; JSON `{"ok": true, "expanded": "<text>", "template": {...}}`, errors
`{"ok": false, "error": "..."}` with exit 2):

- Bind it to a key that is unbound today, per the README keyboard table, and document
  it there.
- Enable it only when the latest `capture-parse` has a `template` object
  (`CapturePanelModel.parsedTemplate`).
- On error, show bob's message and leave the draft unchanged.
- Apply the edit through the native `NSTextView` (`insertText(_:replacementRange:)`) so
  undo, IME, and accessibility stay AppKit-owned, like the Ctrl-J and Ctrl-Shift-O edits.

Proposed by bob-cli-7w.5 (note #1). The spec is plan:202610/bulk_capture_templates.md,
phase `mac`, step 7. Per bob-mac-capture AGENTS.md, compile on the mac
(`bundle.sh` + `just typecheck-tests`) and run `just portable-check`.


Epic bob-cli-7w's auto decision `mac_expand_action = no` deliberately kept v1 small,
because `bob capture -E` ships now and the action is a cheap later add-on. It is a new
capability, not a gap in the shipped template presentation.

## Notes

[2026-10-16T15:17:17Z · bob-cli-8b.5] PROPOSED FOLLOW-UP: Control-T is used by the saved-template shelf; Expand produces a fresh parse without a template and naturally releases checkout, so it needs no checkout handling.

[2026-11-01T00:29:52Z · bob-cli-ey.1.1.5] bob-cli-ey.1.1.5 (cli-directives): the old template header form is gone. The `%t` directive on the draft's first item replaced it (`template_directive_misplaced` replaced `template_header_misplaced`; the `template_header` span is now a `directive` span with directive=template). Shelf content IDs are unchanged (canonical text already excluded the header), and `bob capture-templates show` / the `draft` field now render the definition with " %t" appended to its first line, then a blank line. Reword any text here that still says "@template:" to "%t".

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-83: Bob Mac Capture 'Expand template' editor action backed by bob capture -E [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-8b.5][1] | Check the existing Expand-template work before recording the planned checkout follow-up | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-ey.1.1.5][3] | Check whether this open bead still names @@template: before noting that %t replaced it | 3 |
| read-by | [agent:research.1n.cld][4] | Check status of the Expand template Mac action, which interacts with saved-template pop semantics | 1 |
| read-by | [agent:research.1n.final][5] | Check Expand-template interaction and epic context for saved-templates design | 1 |
| read-by | [agent:research.1n.grk][6] | Need the expand-template Mac action follow-up | 1 |
| read-by | [agent:research.3b.cld][7] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-8b.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ey.1.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.1n.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.1n.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.1n.grk/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
