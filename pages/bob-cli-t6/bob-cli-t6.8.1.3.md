# Bead: bob-cli-t6.8.1.3 — Gate on hosts, re-parent the six areas, and record the decision

[Bead Pages](../README.md) / [bob-cli-t6.8.1](bob-cli-t6.8.1.md) / bob-cli-t6.8.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.md) · **Assignee:** `bob-cli-t6.8.1.3` · **Size:** medium
**Created:** 2026-12-02 20:20:57 EST
**Plan:** [202612/areas\_reroot.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md)

## Description

vault-reroot: wait until bob-host-currency shows every host current, then rewrite the six parents in one pass, remove the orphaned catalog from area.md, update root.md's paragraph, run bob areas sync, verify against baselines, write the accepted memory changes, and record follow-ups.

## Notes

[2026-12-03T09:32:59Z · bob-cli-t6.8.1.3] Host gate step 0 (2026-12-03 ~04:40 EST), bob-host-currency --probe areas-vault-root --plugin bob-ledger-tools=bob-areas-vault-root-v1: athena bob current + marker current; mac bob current + marker current; apollo bob current (just install-all rebuilt it from b246aedf at 09:24 UTC) but bob-ledger-tools marker MISSING (1.183.0). The first run also reported apollo and mac probes failed because non-interactive SSH PATH lacks ~/.cargo/bin; both passed when bob was run from ~/.cargo/bin, and the script now appends ~/.cargo/bin as a PATH fallback (shellcheck clean, just check-scripts green). apollo has a .bob-deploy.json stamp from an uncommitted build (bob-cli_10 linked bob-plugins at 22c3cf6, deployed on apollo 2026-12-02T00:27Z); no bob-plugins commit holds that main.js, so sync refuses without -F. apollo runs no Obsidian. Proposed `bob plugins sync -p bob-ledger-tools -F` on apollo or an excuse through /sase_gate; NO vault change made yet.

## Dependencies

- **Depends on:** [bob-cli-t6.8.1.1](bob-cli-t6.8.1.1.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t6.8.1.2](bob-cli-t6.8.1.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.8.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.3/README.md) | [bob-cli-t6.8.1.3](bob-cli-t6.8.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e43c9a6`](https://github.com/bobs-org/bob-cli/commit/e43c9a6c4af926238d97424b49f63840c3dc6397) | chore(dev): let bob-host-currency find bob in ~/.cargo/bin over SSH | [bob-cli-t6.8.1.3](bob-cli-t6.8.1.3.md) | 2026-12-03 04:34:18 EST |
