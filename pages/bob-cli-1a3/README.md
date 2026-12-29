# Bead: bob-cli-1a3 — sase pipe stages a prompt that cannot launch when it repeats a project tag in prose

[Bead Pages](../README.md) / bob-cli-1a3

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.kellys\_mbp.bob-cli-19x](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.kellys_mbp.bob-cli-19x.md) · **Size:** medium
**Created:** 2026-12-29 10:34:34 EST

## Description

`sase pipe` reports **Staged** for a prompt that can never launch. The successor then fails before its first turn, after the staging agent has already finished, so nobody is left to fix the prompt.

Seen on bead bob-cli-19x. Agent `bob-cli-19x--review` staged `bob-cli-19x--final` on 2026-12-28. Its prompt named one project tag (a plus sign glued to a project name) twice in ordinary prose. The successor failed with `WorkflowExecutionError: Multiple VCS-tagged workflows in one prompt`, was dismissed, and the whole bead was relaunched the next morning.

Root cause: `src/sase/main/pipe_handler.py` validates the `--name` token but never the prompt. The check that refuses two VCS references lives only in `src/sase/macro/workflow_executor_steps_embedded_expand.py`, which runs after launch.

Suggested fix: run the same reference scan while staging and refuse with the same message, so the agent can correct the prompt while it is still running. The scan should not run any pre-steps or prepare a workspace. A single stray project tag in prose is worth a warning too, because it would pass the check and could move the successor to another project's workspace (not tested).

The sase_handoff and sase_pipe skills warn about percent directives and hash references, but not about project tags. Add those to the Hazards section.

---

\## Bug

- **Location:** `src/sase/main/pipe_handler.py (sase)`

From a running agent, stage a prompt that names an enabled project's tag twice in plain prose, for example `sase pipe 'compare +dev with a second mention of +dev'`. The command reports Staged. After the turn ends, the successor fails with `Multiple VCS-tagged workflows in one prompt`. Observed once in a real run; read from the code at sase 6806c5d59e, not re-staged.


The rest of a multi-agent chain is lost without any answer, and the user has to notice and relaunch it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1a3: sase pipe stages a prompt that cannot launch when it repeats a project tag in prose [open]"]
```
