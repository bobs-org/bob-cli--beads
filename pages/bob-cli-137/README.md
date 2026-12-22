# Bead: bob-cli-137 — Answer gates from apollo's agents on the phone (Telegram delivery or the mobile Agent Card)

[Bead Pages](../README.md) / bob-cli-137

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-122.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.land/README.md) · **Size:** large
**Created:** 2026-12-22 11:46:16 EST

## Description

Proposed by `bob-cli-122.11` (note 1) and `bob-cli-122.9` (note 5); the bob-cli-122 plan
put it out of scope. Triaged by the bob-cli-122 land agent.

An `#agent` task can now run on apollo, but a gate it raises cannot be answered from the
phone:

- Telegram delivers only athena's gates. Apollo's are answered in the desktop Agent Card
  or in `sase tui` on apollo.
- On mobile the Agent Card cannot read the Bob config, so it does not know
  `agents.machines`. It says "Answer in Telegram or SASE on desktop" for every run
  (`142o-agent-gateway-model.js`, `271m-plugin-agent-gateway.js` in bob-plugins), which is
  wrong for an apollo run.

Delivering apollo's gates through Telegram needs work in sase and sase-telegram, such as
which host owns the bot and how an answer reaches the right gateway. It would also make
the mobile text true. If Telegram stays athena-only, correct the mobile text instead: the
note's `dispatch_host` names the machine.

---

\## Feature proposal

Let Bryan answer a gate raised on a non-default machine from his phone, and make the mobile Agent Card name a route that works.

The bob-cli-122 plan lists Telegram for apollo's gates as out of scope because it needs work in sase and sase-telegram.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-137: Answer gates from apollo's agents on the phone (Telegram delivery or the mobile Agent Card) [open]"]
```
