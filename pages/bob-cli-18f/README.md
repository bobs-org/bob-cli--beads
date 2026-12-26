# Bead: bob-cli-18f — The Mac build retry job is skipped every time a build gets no runner

[Bead Pages](../README.md) / bob-cli-18f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 17:48:10 EST

## Description

Proposed by bob-cli-16k.1.9 (note #3) and confirmed by the bob-cli-16k.1 land agent on 2026-12-26.

**What is known.** The `retry` job in `.github/workflows/mac-build.yml` (added by 4a6ae8c52) exists for builds that never got a macOS runner. In all six such runs checked, from 2026-12-24 to 2026-12-26, the build was cancelled with zero steps and `retry` was skipped. No `workflow_dispatch` run of this workflow exists, and that is the run a retry would start.

**Likely cause, not tested.** The job's condition starts with `!cancelled()`, and GitHub may treat the run as cancelled when it drops the macOS job. `publisher.retry` already reads the build job's `runner_id`, so it can tell a missing runner from a real failure. A changed condition must still not retry a run that a person cancelled.

bob-cli-13f covers `macos.yml` and the release train, not this workflow.

---

\## Bug

- **Location:** `.github/workflows/mac-build.yml, job retry`

gh run view <id> --json jobs for 51626900724, 51685991058, 51690483854, 51843166215, 51974353240 and 51982369325: build is cancelled with zero steps and retry is skipped. gh run list --workflow "Mac build" --event workflow_dispatch is empty, so no retry has ever started.

The Mac cannot install a landed commit until another push starts a build.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18f: The Mac build retry job is skipped every time a build gets no runner [open]"]
```
