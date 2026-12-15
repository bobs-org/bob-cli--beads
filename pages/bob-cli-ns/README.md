# Bead: bob-cli-ns — Bank setup arrangement preview stays dirty after one Enter instead of saving

[Bead Pages](../README.md) / bob-cli-ns

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.land.md) · **Size:** large
**Created:** 2026-11-19 17:31:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-mk][1] | Related runner or workflow; distinct remediation described in task |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mk/README.md

<!-- sase:links:end -->

## Description

After one Enter, bank arrangement save wait times out: phase preview-ready, dirty:true, undo:false; saved category order [coffee, convenience], projected [convenience, coffee]. Reproduces in final chrome and isolated clean 946ef56. Exact runner/repro, JSON, screenshots and logs are in file:explicit:a50033287bd8564938d9063a clean-base/bank-setup and reproduce-clean-base.sh. Run checkout-built Bob with BOB_CLI_DIR/BOB_BIN/BOB_LEDGER_TOOLS_PLUGIN_DIR and short TMPDIR under Xvfb; use isolated /tmp/bse2e replacement. Diagnose the real Enter/apply transition and fix writer or harness based on evidence; require one guarded apply commit and Undo. Do not weaken to a second Enter. Root cause not yet known, large size. Separate from Ctrl+K until evidence proves common cause; mk owns missing larger group-move walkthroughs, not this failed existing save.

---

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e-setup.cjs::bank_arrangement_saved_after_one_Enter`

Same preview-ready dirty state and no-save timeout on final kit and isolated clean base 946ef56.

## +1 Evidence

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:16:24 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.3 note #3: one-Enter arrangement save again times out in preview-ready/dirty state on phase tree and all three clean c5f5a1b runs, skipping later acceptance sections. Secondary symptom: setup-arrange-dry-run-budget times out waiting for preview 2 in two of those three unchanged-base runs (draft/canApply=false/previewOk=false); recorded together for diagnosis of the arrangement preview/apply lifecycle, not claimed as a proven common root. Evidence file:explicit:c18918352df0c879b13cfa09. No duplicate arrangement task.

## References

- file:explicit:57b7adc6f806ce185b185519

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ns: Bank setup arrangement preview stays dirty after one Enter instead of saving [ready]"]
```
