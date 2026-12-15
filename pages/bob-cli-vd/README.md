# Bead: bob-cli-vd — sase checkouts opened from other projects install a stale sase\_core\_rs wheel, so sase tool run check is never green there

[Bead Pages](../README.md) / bob-cli-vd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-vb.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.land.md) · **Size:** medium
**Created:** 2026-12-06 21:35:24 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-di][1] | Closed adjacent defect: an editable reinstall downgrading a local sase_core_rs wheel, also leaving bindings missing |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-di/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `sase install-venv tool / tests/test_check_sase_core_rs_bindings_tool.py::test_dev_extension_exposes_every_collected_name`

Reported three times during epic bob-cli-vb: phase bob-cli-vb.1 (note #1), bob-cli-vb.2 (note #1), and bob-cli-vb.4 (note #1). Reproduced by the bob-cli-vb lander on sase master e6faa3a1b2.

1. From a bob-cli workspace, `sase repo open sase -r "..."` (an external project checkout with no linked sase-core checkout).
2. In the printed path, `sase tool run install-venv` (succeeds), then
   `sase tool run test -- tests/test_check_sase_core_rs_bindings_tool.py`.
3. `test_dev_extension_exposes_every_collected_name` fails: `assert missing == []`, with 61 missing names, the first being `agent_artifact_list_wire_schema_version` (ToolRun 0a459bdeb63ae103f8256793328891ab).

Root cause: with no local sase-core checkout, install-venv installs the published `sase_core_rs` wheel (0.44.2). sase master calls bindings that exist only at the pinned core revision in `sase-core-revision.txt` (0a0f93414f97c48ce9c7c59115b5eecb4dd92a5f), so the installed extension lacks them. CI passes because it builds core from the pin. bob-cli-vb.1 also reported the parity tests failing on a missing `sase-macro-lsp` binary in the same kind of checkout, a second artifact that only a core build provides (not re-verified here). Related closed task bob-cli-di covers editable reinstalls downgrading a local core wheel, which is a different root cause.

Likely fixes: have install-venv build or fetch sase-core at the pinned revision when no linked checkout exists, or make the dev-extension and parity tests skip with a clear reason when the installed extension is a published wheel older than the pin.


Agents that open sase from another project (bob-cli epics touching sase.sh) cannot get a green scoped check. Every phase must argue that the red test lane is environmental, which hides real failures.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vd: sase checkouts opened from other projects install a stale sase_core_rs wheel, so sase tool run check is never green there [ready]"]
```
