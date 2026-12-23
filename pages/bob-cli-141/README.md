# Bead: bob-cli-141 — docs-check gives up on its bob build after 10 minutes, counting the wait for Apollo's compile lock

[Bead Pages](../README.md) / bob-cli-141

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 03:28:50 EST

## Description

Proposed by `bob-cli-13d.1.4` (note #2), checked in the code by the `bob-cli-13d.1` land agent.

`tools/docs/bob_docs/sandbox.py` (`resolve_bob_binary`, line 100) gives `cargo build --locked --bin bob` a 600 s limit. On Apollo every heavy compile goes through `~/bin/apollo-rustc-wrapper`, which waits for a host-wide `compile.lock`. That wait counts against the 600 s, so the docs check fails with "timed out after 10 minutes" when other agents are compiling, although nothing is wrong with the docs.

Seen twice on 2026-12-22 in bob-plugins `npm run docs:check`; it passed once `BOB_CLI_DIR` pointed at a checkout with `bob` already built. For scale, a clean build of the bob-cli library tests took about 9 minutes on Apollo on 2026-12-23 with few other agents running.

Fix options: allow much more time, or limit only the time without build progress. The error should also name the way out: set `BOB_BIN` to a built `bob`, which this function already accepts.

---

\## Bug

- **Location:** `tools/docs/bob_docs/sandbox.py:100 (resolve_bob_binary)`

On Apollo, while other agents compile bob_cli, run 'npm run docs:check' in bob-plugins without BOB_BIN or a built bob. The tutorial step fails with 'cargo build --locked --bin bob timed out after 10 minutes'.

Agents on a busy Apollo see docs:check fail with no docs problem, then lose time on reruns.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-141: docs-check gives up on its bob build after 10 minutes, counting the wait for Apollo's compile lock [open]"]
```
