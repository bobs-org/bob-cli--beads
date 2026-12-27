# Bead: bob-cli-18q — athena's live Bob config is still one line of test JSON

[Bead Pages](../README.md) / bob-cli-18q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-183.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.land/README.md) · **Size:** xsmall
**Created:** 2026-12-27 06:33:57 EST

## Description

Since 2026-12-26 22:34:24, `~/.config/bob/config.yml` on athena holds one line of test JSON (251 bytes, only `relations` labels) instead of the 480-line managed file. Reported by `bob-cli-183.1.6` (note #2) and `bob-cli-183.1.7` (note #1); still true at 2026-12-27 06:10, when `chezmoi diff` on the file showed 487 lines.

Every `bob` on athena runs without its settings until it is restored: no `timezone`, no `agents.writer`, no `notes.servers`, no `plugins.sync`. So athena no longer counts as a server, whose changes to notes must go through the queue.

Fix, for Bryan to run on athena, because it is his own dotfile:

`chezmoi diff ~/.config/bob/config.yml`, then `chezmoi apply ~/.config/bob/config.yml`

Likely cause: a direct run of bob-plugins' `scripts/agent-waits-harness.cjs` before `5e007792` (22:40 the same evening), which writes that config. It loads `hermetic-bob-env.cjs` first now, so it uses a scratch config folder. Check that no other script can write the real file.

---

\## Bug

- **Location:** `~/.config/bob/config.yml on athena`

wc -c ~/.config/bob/config.yml prints 251; chezmoi diff ~/.config/bob/config.yml shows the 480-line managed file missing

athena's bob has no timezone, agents.writer, notes.servers or plugins.sync, so agent dispatch, server note queueing and plugin sync do not follow Bryan's settings.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18q: athena's live Bob config is still one line of test JSON [open]"]
```
