# Bead: bob-cli-r0 — api.commandMode prefill opener so the Reference editor's File name row opens a prefilled bob ref rename

[Bead Pages](../README.md) / bob-cli-r0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qp.land` · **Size:** medium
**Created:** 2026-11-27 08:23:28 EST

## Description

\## Feature proposal

Proposed by bob-cli-qp.6 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-qp land agent.

Add an api.commandMode entry that opens the Bob Command Mode sheet with editable, unresolved text and a caret position, for example `openPrefill(text, {caret})`. Then route the Reference editor's owned File name row (bob-ledger-tools 249v-plugin-ref-note-card-editor-routing.js) through it, so Enter opens the sheet prefilled with `bob ref rename <stem> ` and the cursor where the new name goes.

Today api.commandMode v1 (bob-command-mode main.js) offers only `runText` and `openText`, and both resolve a complete command first: `openText` goes through cmApiResolveForActivation into confirm, review, or output. A rename template with a `<NEW>` placeholder cannot use either. So 249v runs `executeCommandById("bob-command-mode:open")` to open an empty sheet and copies `bob ref rename <stem> <NEW>` to the clipboard for the user to paste (249v:122, :153, :179). The prefill entry needs a version bump and a capability probe, so ledger-tools keeps today's copy fallback on an older Command Mode.


The Ref Cards epic owns the Reference editor, not Bob Command Mode's public API. Adding a new cross-plugin api.commandMode entry point is a separate contract change, so qp.6 shipped the documented copy-and-open fallback instead.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-r0: api.commandMode prefill opener so the Reference editor's File name row opens a prefilled bob ref rename [ready]"]
```
