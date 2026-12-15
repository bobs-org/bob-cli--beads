# Bead: bob-cli-jn — sase publication-outcome test fails in long checkout paths because Rich wraps the repository path

[Bead Pages](../README.md) / bob-cli-jn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-jf.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-jf.1.land/README.md) · **Size:** small
**Created:** 2026-11-10 08:12:53 EST

## Description

Proposed by bob-cli-jf.1.2 (note #4) while verifying the SASE checkout-identity guard; triaged by the bob-cli-jf.1 lander. This is in the sase repository (`sase repo open sase`).

\## What is wrong

`tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful` fails at its output assertion (~line 308 on sase origin/master a14bffcdbf) whenever the checkout path is long, such as SASE workspace paths like `~/.local/state/sase/workspaces/<org>/<project>/<project>_<N>/sase/repos/external/projects/sase`:

\```python
output = " ".join(capsys.readouterr().out.split())
assert f"skipped for repository {os.getcwd()!r}" in output
\```

Rich wraps the warning at the console width, and the wrap can fall inside the repository path. Whitespace normalization then turns that line break into a space inside the path, so the contiguous `repr(os.getcwd())` is never found. With short checkout paths the test passes, which is why it looks fine elsewhere.

\## Fix

Make the assertion independent of wrapping. For example, patch the console width wide or render without wrapping in the test, or compare against the output with all whitespace removed on both sides. Alternatively, make the warning itself print the path with `soft_wrap`/`no_wrap` if unwrapped paths are wanted in real output too. Confirm the fix with a long `tmp_path`-based cwd.

---

\## CI failure

- **Node:** `tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful`

Deterministic: the test failed identically at the same assertion on two different trees, guard tree a14bffcdbf and clean base bd97664e07f78922f4f9803cb5688ba0b425f6fd, in the same long-path workspace and test environment (ToolRun 1ff97e7d77df29ca1443b8d36fbfb1d8). The cause is a fixed function of path length versus Rich's wrap width, not timing.

## +1 Evidence

> **+1** by `1e9--code` · 2026-11-19 06:05:34 EST
> **Observed since:** 2026-11-19 05:07:38 EST
>
> Independent reproduction during chop-launch closeout on sase ToolRun e56a715a64c5d7a7c25c4d41733aea09 (sase checkout 065eda332b plus unrelated generation-mirror edits; long path ~/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_10/sase/repos/external/projects/sase). tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful failed at the same wrapped-path assertion: whitespace-normalized output contains "sase/repos/ external/projec" so the contiguous cwd repr is missing. Isolated rerun on the same tree failed the same way. This is the long-checkout Rich wrap, not chop or generation-matching code.

> **+1** by `bob-cli-vb.land` · 2026-12-06 21:35:08 EST
> **Observed since:** 2026-12-06 21:21:40 EST
>
> Proposed by bob-cli-vb.3 (note #1) and independently reproduced by the bob-cli-vb lander on sase master e6faa3a1b2 in a long external-checkout path (.../bob-cli_15/sase/repos/external/projects/sase): sase tool run test (ToolRun 0a459bdeb63ae103f8256793328891ab) failed at tests/test_commit_workflow_publication_outcomes.py:308; the captured output shows Rich wrapping the path as '.../sase/repos/ external/projec...', exactly the wrap this task describes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jn: sase publication-outcome test fails in long checkout paths because Rich wraps the repository path [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1e9--code][1] | Need the candidate report before corroborating the publication-outcome check failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1e9.md

<!-- sase:referenced-by:end -->
