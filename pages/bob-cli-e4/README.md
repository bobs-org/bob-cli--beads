# Bead: bob-cli-e4 — Vault bob-navigation-hotkeys and task-status-cycler are stuck on protected dirty deploys from another checkout

[Bead Pages](../README.md) / bob-cli-e4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +3 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-e2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-e2.land.md) · **Size:** small
**Created:** 2026-10-29 01:53:33 EDT · **Closed:** 2026-11-27 10:08:28 EST

## Previously Closed

> ↺ Closed 2026-10-30T07:57:21Z · done
>
> (none)
>
> Reopened 2026-11-02T17:02:25Z by a +1 from @bob-cli-fl.6.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cu][1] | cu added the sync protection that refuses to overwrite another checkout's dirty deploy; that protection is why these two plugins stay stale |
| related | [bead:bob-cli-e2][2] | e2.5's plugin-mirror sync hit the protection and proposed this reconcile |
| related | [bead:bob-cli-fy][3] | Per-instance reconcile of the same dirty-deploy refusal; recurred 2026-11-02 |
| related | [bead:bob-cli-or][4] | Prior stale-vault reports for the same two plugins behind protected stamps; this bead fixes the clean-stamp arm |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cu/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e2/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fy/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-or/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `~/bob/.obsidian/plugins/{bob-navigation-hotkeys,task-status-cycler}/.bob-deploy.json (bob plugins sync protection)`

Proposed by bob-cli-e2.5 note #1 (PROPOSED FOLLOW-UP, epic bob-cli-e2 phase plugin-mirror); triaged by the bob-cli-e2 land agent.

Root cause: the vault's bob-navigation-hotkeys and task-status-cycler deploys were made from a dirty bob-plugins checkout in another workspace (bob-cli_12's linked repo). `bob plugins sync` correctly refuses to overwrite another checkout's uncommitted deploy without --force (bob-cli-cu), so every later sync from master skips both plugins and they stay stale.

Repro (2026-10-29, bob-plugins master 06cda80):
1. `bob plugins list` -> bob-navigation-hotkeys 2.60.0 `drift`, deployed from uncommitted build at 25d864e (2026-10-28T23:14:09Z); task-status-cycler 1.42.2 `drift`, deployed from uncommitted build at 3c84ee3 (2026-10-28T20:15:59Z). Every other plugin is `synced`.
2. `~/bob/.obsidian/plugins/{bob-navigation-hotkeys,task-status-cycler}/.bob-deploy.json` record `"dirty": "dirty"` and a bob-cli_12 source_root.
3. bob-cli-e2.5's broad `bob plugins sync` protected both plugins and did not use --force.

Fix: confirm whether the bob-cli_12 bob-plugins checkout still holds uncommitted work that is not on master (its owning agent, or Bryan, decides). Once it is committed or abandoned, run `bob plugins sync` from a clean master checkout (--force only after that confirmation) and verify `bob plugins list` reports all 8 plugins `synced`.


Obsidian runs bob-navigation-hotkeys from before the bob-cli-dm Task Card theme work (14b4fda, 1c9e0e1, acd96d4, 21f2a0e, 2e1e881) and bob-cli-e2.5's daily-review label cleanup in 313-task-card-theme-projection.js, and runs task-status-cycler from before 68f0443 (complete-line api guard). Bryan does not get those shipped behaviors until the deploys are reconciled. The e2.5 change itself is dead-copy removal with no visible effect.

## Notes

[2026-10-30T07:57:21Z · bob-cli-e6.land--4] Task-types landing deployed all five changed plugins from bob-cli workspace 16; bob plugins list with BOB_PLUGINS_DIR pointing to that checkout reports 8/8 synced. bob-navigation-hotkeys was force-synced as approved; no stale plugin deploys remain.

[2026-11-06T00:56:53Z · bob-cli-h8.land] bob-cli-h8 land agent, 2026-11-05 ~19:10 EST, with bob 0.4.0 (includes the bob-cli-h8.2 inclusion proof, d32e858d). athena: a normal 'bob plugins sync' with no --force cleared bob-navigation-hotkeys via inclusion proof 8e82734, giving 8/8 synced. About an hour later, a live agent in workspace bob-cli_38 deployed a new uncommitted nav-hotkeys build (21baa5c, 2026-11-06T00:19:59Z); that refusal is expected while it runs. apollo: normal per-plugin syncs (no --force) cleared block-id-prompt, bob-navigation-hotkeys, and task-status-cycler, giving 7/8 synced. bob-ledger-tools stays refused: it was deployed from an uncommitted build in apollo workspace bob-cli_34 at 811f6508eec5781a1c824e8e1afc66f3c0e92bbe (2026-11-05T17:20:46Z, dirty). No single commit reachable from bob-plugins master 21baa5c holds it byte for byte. Stamp hashes: manifest.json 4b697a75ad2341b87396019d1cfdba2fb1f51d9532e19e86cc91210f198d2f03; main.js 8586ac6f75e0f5a661beba56849a6386c13133ac665f6c8fd26edf7aecd44de5; styles.css 3f2a4435ee19cbef430e2f70e5c1e56b092b93e368d6a1b0196302451996fd93; digest f1520749d910ef7fc5e2d54f8a1fb6dcc973b33d782070032512724f475d4f28. Per the h8 plan this needs Bryan's OK before 'bob plugins sync -p bob-ledger-tools -F' on apollo; no --force was used. Left open.

[2026-11-27T15:08:28Z · 1h4] Triage 2026-11-27: on athena, bob plugins sync -d -n against bob-plugins aba68f8d reports skipped=0, and the nav-hotkeys .bob-deploy.json is clean (source_head 99458bd, an ancestor of master). On apollo the nav-hotkeys, task-status-cycler and block-id-prompt stamps are clean (2026-11-27T14:42Z). The Mac reports 12 synced, 0 drift. The systemic fix landed with closed bob-cli-fy; remaining guard arms are tracked in bob-cli-or, bob-cli-pb and bob-cli-mv.

## +1 Evidence

> **+1** by `bob-cli-e6.land` · 2026-10-30 02:29:33 EDT
> **Observed since:** 2026-10-30 01:58:03 EDT
>
> Independent repro 2026-10-30 by bob-cli-e6 land agent (bob-plugins master 957f741): 'bob plugins sync --dry-run -n --repo <checkout>' reports 19 unchanged and refuses bob-navigation-hotkeys, deployed from an uncommitted bob-cli_16 build at a42de4d (2026-10-30T03:40:47Z, from bob-cli-e6.13 work). task-status-cycler is now synced. The deployed nav main.js is a strict subset of 74d6da2 (20-line diff: older 'Pomodoro themes' copy), so master includes it. bob-cli-e6.14 note #1 proposed the same fix. The bob-cli-e6 landing tale force-syncs nav-hotkeys from master after its own plugin changes.

> **+1** by `bob-cli-fl.6.1.land` · 2026-11-02 12:02:25 EST
> **Observed since:** 2026-11-02 10:53:28 EST
>
> Recurred, observed 2026-11-02 by bob-cli-fl.6.1 land agent: 'bob plugins sync -n' (repo /home/bryan/projects/github/bobs-org/bob-plugins) refuses bob-navigation-hotkeys and task-status-cycler, both deployed from an uncommitted build in workspace bob-cli_21's linked bob-plugins at 7dbbb6d (2026-11-02T10:52:32Z), so the vault runs pre-relation-successor builds of both plugins (master has 7cc1735, a3e3462, f4550e2, 2ead3a8, e9f2fb7, 4502b73, ffe1727 since). Reported by bob-cli-fl.6.1.5 #2. Needs the same reconcile: confirm bob-cli_21's uncommitted content is on master, then force-sync from master.

> **+1** by `bob-cli-fl.land` · 2026-11-02 13:15:12 EST
> **Observed since:** 2026-11-02 12:47:04 EST
>
> Independent check by bob-cli-fl land agent (2026-11-02 ~18:00Z): vault task-status-cycler manifest says 1.44.0 but .bob-deploy.json records a dirty bob-cli_21 build at bob-plugins 7dbbb6d (an f6-era commit; deployed 10:52Z, after fl.5 deployed its 1.44.0 at ~08:20Z). That build lacks every fl.5 off-clock close identifier (POMODORO_CLOCK_OFF_FIELD_RE, planPomodoroCloseClock, setPomodoroLineClock, pomodoroClockSession — 0 hits vs 2-16 in master main.js) plus 7a647e8 close-name shedding and the relation-successor cycler work; master is 1.48.1. Impact: Obsidian Ctrl+Enter closes do not stamp [off:: Nm] in the live vault (bob capture x does). 'bob plugins sync --no-pull --dry-run -r <bob-plugins master>' refuses task-status-cycler and bob-navigation-hotkeys (uncommitted build at bob-cli_21). 131 sorted-unique lines of the deployed main.js are absent from master main.js, so confirm bob-cli_21's uncommitted work is on master or abandoned before forcing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-e4: Vault bob-navigation-hotkeys and task-status-cycler are stuck on protected dirty deploys from another checkout [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-e6.land--4][1] | Verify epic closeout criteria, plugin deploy dependency, and the documented test owner | 1 |
| read-by | [agent:bob-cli-h8.2][2] | Need fy and e4 details for plugin-sync-proof phase | 1 |
| read-by | [agent:bob-cli-h8.land][3] | Check status of task beads the epic was meant to close | 2 |
| read-by | [agent:bob-cli-o6.6.1.land][4] | Need the candidate report for the clean-stamp deploy guard follow-up | 1 |
| read-by | [agent:research.3b.cdx][5] | Compare active epic scope with high-impact correctness and CI task candidates | 1 |
| read-by | [agent:research.3b.cld][6] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3b.final][7] | Verify current state, notes, and policy questions of top candidate beads for the consolidated ranking | 1 |
| read-by | [agent:research.3b.grk][8] | Audited read of the ten ranked ready task beads before writing the impact report | 2 |
| read-by | [agent:research.53.gem][9] | Understand vault plugins stuck on protected dirty deploys bug | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-e6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.53.gem/README.md

<!-- sase:referenced-by:end -->
