# Bead: bob-cli-11 — Fix artifact read resolution for plan refs

[Bead Pages](../README.md) / bob-cli-11

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0c9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0c9.md) · **Assignee:** `bob-cli-11` · **Size:** large
**Created:** 2026-08-24 07:45:01 EDT · **Closed:** 2026-08-24 13:48:27 EDT

## Description

While consuming an approved plan, the audited artifact reader could not resolve a plan ref even though the plan CLI could show it. The first command suggested a provider-qualified kind, and the retry rejected that same kind as malformed. This blocks agents from using audited artifact reads for plan context.

---

\## Bug

- **Location:** `sase artifact read / artifact reference resolver for plan refs`

From a bob-cli workspace, run: `sase artifact read plan:202608/block_id_prompt_first_responder.md "Need plan"`; it prints `plan is missing its plugin prefix; use builtin@plan` and exits unknown_kind. Then run: `sase artifact read builtin@plan:202608/block_id_prompt_first_responder.md "Need plan"`; it exits `malformed artifact reference: validation: artifact reference kind must match [a-z][a-z0-9_-]*`. `sase plan show 202608/block_id_prompt_first_responder.md` succeeds.

Agents cannot record audited artifact reads/consumption edges for plan refs and have to fall back to `sase plan show`, losing the artifact-read audit path.

## Notes

[2026-08-24T17:48:27Z · bob-cli-11] Implemented the plan-ref artifact read fix. Verified ╭─────────────────────────────── SASE Doctor OK ───────────────────────────────╮
│ Status   OK                                                                  │
│ Project  -                                                                   │
│ Checks   1                                                                   │
╰──────────────────────────────────────────────────────────────────────────────╯
                                Config                                
┏━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━┓
┃ Status ┃ Check        ┃ Summary                        ┃ Next Step ┃
┡━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━┩
│ OK     │ config.repos │ sidecar repo config is current │ -         │
└────────┴──────────────┴────────────────────────────────┴───────────┘
╭──────────────────────────────────────────────────────────────────────────────╮
│ Summary: OK: 1, WARN: 0, ERROR: 0, SKIP: 0                                   │
╰──────────────────────────────────────────────────────────────────────────────╯ reports OK with WARN: 0, and {
  "reference": "plan:202608/block_id_prompt_first_responder.md",
  "kind": "plan",
  "recorded_link": true,
  "path": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/sase/repos/plans/202608/block_id_prompt_first_responder.md",
  "text": "\n- **AGENTS:**\n  - [bbugyi200.athena.0c9](https://github.com/bobs-org/bob-cli--agents/blob/main/families/bbugyi200.athena.0c9.md)\n- **COMMITS:**\n  - [29228d2](https://github.com/bobs-org/bob-mac-capture/commit/29228d2269f337af8386eefdc4c11f1325736cea)\n    \u2014 fix(capture): claim block ID field focus via AppKit\n\n# The Add Block ID Prompt Still Does Not Take Keyboard Focus\n"
} exits 0 with recorded_link=true.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11: Fix artifact read resolution for plan refs [closed]"]
```
