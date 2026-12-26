# Bead: bob-cli-17e — sase monitor show hangs on a monitor that has already finished

[Bead Pages](../README.md) / bob-cli-17e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** large
**Created:** 2026-12-26 04:46:39 EST

## Description

Proposed by `bob-cli-16u.1.2` (note 2) and triaged by the bob-cli-16u.1 land agent. This is in the sase repository (`sase repo open sase`).

`sase monitor show <id>` printed nothing and never returned for a monitor that had already completed with 4 KiB of output. An agent that follows the monitor skill then burns its whole timeout. The output itself was fine and could be read in the run's artifacts. The cause was not looked into.

---

\## Bug

- **Location:** `sase monitor show (sase repo)`

On athena, 2026-12-25 11:17 EST: sase monitor show haq4tq7kp241 was killed at 25 s, and with --all-lines at 30 s and 120 s, without any output. The monitor had completed.

Agents that check a finished monitor lose their whole command timeout.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17e: sase monitor show hangs on a monitor that has already finished [open]"]
```
