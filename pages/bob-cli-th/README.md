# Bead: bob-cli-th — macos-ci-check run discovery misses existing runs while GitHub's --commit/head\_sha filter lags

[Bead Pages](../README.md) / bob-cli-th

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) · **Size:** small
**Created:** 2026-12-03 03:45:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ok][1] | Same script's test suite (macos-ci-check GateTests deadlines); a fix here touches the same discovery code and tests |
| related | [bead:bob-cli-wf][2] | Shared macos-ci-check script and tests; discovery repair is distinct from cancellation classification |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ok/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wf/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `scripts/dev/macos-ci-check (discovery loop, gh run list --commit)`

Proposed by bob-cli-t1.9 (mac-lanes phase of epic bob-cli-t1), PROPOSED FOLLOW-UP note #2, recorded by agent bob-cli-t1.9--2 on 2026-12-02.

The run-discovery loop in `scripts/dev/macos-ci-check` (around line 938) polls `gh run list --repo R --workflow W --event push --branch B --commit SHA` until its discovery deadline. During t1.9 it got no runs for the whole 300 s window. Meanwhile an unfiltered `gh run list` and `gh run view` already showed the snapshot's run: SHA 422ea254, run 46928697686, on branch ci/precommit/59534d59e552351606c13d742b8fb7d4. A REST `?head_sha=` query was also empty for that SHA and for origin 1210957e. So GitHub's head_sha index can lag the run itself, and the gate reports "no matching push run" (Unrun) for a run that exists.

Fix direction:
- drop `--commit` from the list call (keep `--branch`, `--event`, and `--workflow`, with a small `--limit`);
- match SHA and branch client-side with the existing `select_run` and `identity_matches`.

Keep `Scripts/macos-ci-check` in bob-mac-capture byte-identical with bob-cli `scripts/dev/macos-ci-check`, and extend `scripts/dev/test_macos_ci_check.py` and its Mac twin with a case where the `--commit`-filtered list is empty but the branch list holds the run.


Every Mac-touching agent gates on `macos-ci-check` before landing (bob-mac-capture AGENTS.md). A false Unrun costs a full retry cycle (5+ minutes of discovery plus a fresh push) or pushes agents to land without the gate.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-th: macos-ci-check run discovery misses existing runs while GitHub's --commit/head_sha filter lags [ready]"]
```
