# Bead: bob-cli-o5 — Command Mode report rows with a preview-first policy refuse Ctrl+Enter and command-chip runs

[Bead Pages](../README.md) / bob-cli-o5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-nu.4.1.land` · **Size:** small
**Created:** 2026-11-20 10:58:05 EST

## Description

Proposed by bob-cli-nu.4.1.1 note #2 (PROPOSED FOLLOW-UP), triaged by the bob-cli-nu.4.1 land agent.

Root cause (bob-plugins, plugin bob-command-mode): the runner's preview-first guard
(`src/060-runner.js:138`, `policy === "preview-first" && usePreview !== true && !opts.skipGuards`
returns "Run the preview first, then apply.") fires for report-presentation rows, because
the sheet report path and the chip engine's `runText`/`openText` report stage call
`runner.run` without `skipGuards`. Non-report run paths pass `skipGuards` when no confirm
guard applies (`src/090-plugin.js:533`, `src/078-api-chip-contract.js:249`,
`src/065-sequence-runner.js:110`), so only the report presentation is affected.

No current bob catalog entry combines a report presentation with a `preview-first`
policy, so nothing is broken today; the first such entry would be un-runnable from
Ctrl+Enter in the Command Mode sheet and from a `run:` command chip click.

Fix: decide whether the report path should pass `skipGuards` when no confirm guard
applies (matching the run path), then add a regression covering a report +
preview-first row through the sheet's Ctrl+Enter and `api.commandMode.runText`.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-command-mode/src/060-runner.js:138 (preview-first guard) via the sheet report path and 078-api-chip-contract.js report stage`

Add a catalog fixture entry with presentation report and policy preview-first; press Ctrl+Enter on it in the Command Mode sheet or call api.commandMode.runText with its text: the runner returns 'Run the preview first, then apply.' and nothing runs.

Latent: no current catalog entry has this combination. The first one would be unrunnable from Ctrl+Enter and from run: chips.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-o5: Command Mode report rows with a preview-first policy refuse Ctrl+Enter and command-chip runs [ready]"]
```
