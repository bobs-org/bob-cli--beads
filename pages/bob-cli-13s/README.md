# Bead: bob-cli-13s — Agent chips, Agent Card clicks and title cleanup ignore a custom agents.folder

[Bead Pages](../README.md) / bob-cli-13s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12d.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.land/README.md) · **Size:** medium
**Created:** 2026-12-22 20:11:57 EST

## Description

Proposed by bob-cli-12d.1.2 (note 5) and checked by the bob-cli-12d.1 land agent on bob-plugins 0561a9c9. It predates that epic.

`bob` reads agent notes from `agents.folder` in `bob/config.yml`. The agent walk (`api.agentWalk`, `]a`) and the **Open agent card** command honor it. The other agent-link surfaces still hard-code `agents/`, so with a custom folder the `a` count is right but the landed line shows no chip.

`agentLinkTokens(line, folder)` already takes a folder, and `agentWalkFolder()` returns the validated one from memory. The callers below pass nothing or use the default regexes:

- `271j-plugin-agent-chips.js`: `agentChipsRelevantPath`, `AGENT_CHIP_LINE_PREFILTER`, and the Live Preview tokenizer call.
- `271k-plugin-agent-chips-reading.js`: `AGENT_LINK_PATH_RE` on rendered links.
- `271l-plugin-agent-card.js`: the chip click opener, the card title, and the Reading view opener.
- `264a-plugin-task-todos-marks.js` and `284a-plugin-task-link-marks-resolve.js`: `agentLinkTokens(line)`.
- `stripAgentLinks` callers in `014a-agent-links-twin.js` (shared with bob-navigation-hotkeys and task-status-cycler), and the regex fallback in navigation's `319-task-card-delegate-model.js`.

Keep the default folder's behavior and the per-keystroke cost unchanged: no config read while typing. Bryan's vault uses the default folder, so nothing is visibly wrong today.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/142m-agent-chips.js:19 (AGENT_CHIP_LINE_PREFILTER, AGENT_LINK_PATH_RE) and their callers`

Set `agents: {folder: bots}` in `bob/config.yml`, put a valid agent note at `bots/2026/x.md` with `state: review`, and link it from an open `#task` line as `[[bots/2026/x|🤖 x]]`. `bob walks` and `]a` count and land on the task. The line shows no agent chip in Live Preview or Reading view, and the alias stays in titles built by `stripAgentLinks(line)`.


Only a vault with a custom agents.folder. Its agent links show no chip and no clickable card, although the a count and ]a work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13s: Agent chips, Agent Card clicks and title cleanup ignore a custom agents.folder [open]"]
```
