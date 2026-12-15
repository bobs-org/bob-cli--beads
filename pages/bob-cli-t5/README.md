# Bead: bob-cli-t5 — bob-mac-capture Scripts/generate-directive-fixtures.sh cannot complete against bob master (%c\<N\> history agreement, completion-token assertion)

[Bead Pages](../README.md) / bob-cli-t5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sr.land` · **Size:** large
**Created:** 2026-12-02 15:35:06 EST

## Description

Proposed by bob-cli-sr.13 (note #2, PROPOSED FOLLOW-UP), triaged by the bob-cli-sr land agent.

\## Bug

`Scripts/generate-directive-fixtures.sh` in bob-mac-capture cannot run to completion
against current bob master:

- On Linux, the `%c<N>` history cases fail Bob's clipboard history agreement check. The
  script's mock (`set_history`, ~line 451) prints a history array whose newest entry does
  not match the mocked live clipboard, so Bob's existing agreement wait/refusal fires.
- Its completion-token assertions (~line 560-578, e.g.
  `tokens("directive-complete-bare.json") == ["%c", "%n", "%t"]`) were reported failing;
  which assertion and why is not yet confirmed.

bob-cli-sr.13 worked around it by generating its new clip fixtures in a scratch copy
without the history cases and splicing `clips` / `clip_sha256` into existing fixtures.
Until fixed, real-Bob fixtures cannot be regenerated wholesale.

Related to but distinct from bob-cli-ge (stale grammar values inside fixtures); this task
is about the generator itself failing.

---

\## Bug

- **Location:** `bob-mac-capture Scripts/generate-directive-fixtures.sh (set_history mock ~L451; tokens() assertions ~L560-578)`

Run Scripts/generate-directive-fixtures.sh against a bob built from bob-cli master on Linux; the %c3 history captures fail the history agreement check and a completion-token assertion fails

Mac fixtures drift from real Bob output; agents must hand-edit fixture JSON

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t5: bob-mac-capture Scripts/generate-directive-fixtures.sh cannot complete against bob master (%c&lt;N&gt; history agreement, completion-token assertion) [ready]"]
```
