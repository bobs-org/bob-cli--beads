# Bead: bob-cli-16b — sase tool show -l leaves out the rotated half of a long run's log without saying so

[Bead Pages](../README.md) / bob-cli-16b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 16:49:31 EST

## Description

Found by the bob-cli-152.1 land agent while triaging bob-cli-152.1.6 note #2, which reported a gate failure with no test name. The name was in the rotated log all along: it was the known flake bob-cli-gz.

Root cause: `_replay_proc_log` in sase `src/sase/tool/query_show.py` replays only `proc.log_path`. A log over about 2 MB is rotated to a `.1` file beside it, which holds the earlier output. `_replay_tool_files` in the same file at least prints a notice through `retained_log_rotated`; the proc path does not. Replay the `.1` file first, or print where it is.

---

\## Bug

- **Location:** `sase src/sase/tool/query_show.py _replay_proc_log`

Run `sase tool show ba3f1dfe04ced1d64ef4158574fa4e6c -l`. It starts in the middle of the CLI tests. `/home/bryan/.sase/procs/logs/9fks12cxy7jr.log.1` holds the library tests and their one FAILED line.

A failed bob-cli gate can look like an unnamed failure, and rerunning it takes 45 to 80 minutes on a busy host.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16b: sase tool show -l leaves out the rotated half of a long run's log without saying so [open]"]
```
