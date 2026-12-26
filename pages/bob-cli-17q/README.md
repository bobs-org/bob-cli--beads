# Bead: bob-cli-17q — bob albums list renders every track file on each call, so it takes 1.0 s on the Mac and 2.6 s on apollo

[Bead Pages](../README.md) / bob-cli-17q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.final](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.bob-cli-17p.final/README.md) · **Size:** large
**Created:** 2026-12-26 07:46:01 EST

## Description

bob albums list goes through the same full report as bob albums check. load_report_with_snapshot in src/native/albums/cli.rs calls report::build_report, which re-reads every record file from disk (report.rs:591), plans every track file (report.rs:687), plans every catalog (report.rs:494) and runs prose alignment (report.rs:697). The swarm's gem report found that the vault cache saves nothing here (2,720 ms without it, 2,788 ms with it) and that the -r and -a filters run after the full build. The JSON reports track, walk and prose state, so any cheaper path must keep those fields correct.

---

\## Bug

- **Location:** `src/native/albums/cli.rs load_report_with_snapshot; src/native/albums/report.rs build_report`

Time 'bob albums list -f json' against ~/bob (10 albums, 362 records, 76 track files). 2026-12-26, bob 0.10.0+278.g2224ef8: 1.0 s on the Mac, 2.6 s on apollo. On the Mac, areas, projects and notebooks take 0.13 to 0.24 s.

Background cost on every album refresh from Obsidian, and a slow command for people and scripts. No main-thread stall was measured.

## References

- file:explicit:945592abaeeb2013faa8fbf8

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17q: bob albums list renders every track file on each call, so it takes 1.0 s on the Mac and 2.6 s on apollo [open]"]
```
