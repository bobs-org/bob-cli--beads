# Bead: bob-cli-1i — Re-check Obsidian Sync quota daily until ob-sync-bob.service stops reporting Vault limit exceeded

[Bead Pages](../README.md) / bob-cli-1i

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1e.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1e.land.md) · **Size:** small
**Created:** 2026-08-27 09:17:12 EDT · **Closed:** 2026-08-27 17:33:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1f][1] | The 1i outage makes 1f's log growth worse: every failed 30s cycle appends a stack trace to the unrotated sync.log. |
| related | [bead:bob-cli-1j][2] | 1i is the sync outage that makes 1j's abort-on-gate-failure behavior bite; 1j closing would remove 1i's 'no automatic vault Git commits' impact. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1f/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1j/README.md

<!-- sase:links:end -->

## Description

Epic bob-cli-1e drained all 851 MB of `old_lib/` from the Obsidian Sync remote
and set `ignoreFolders=["old_lib"]`, taking live remote content from 965.7 MB to
114.5 MB with 0 live `old_lib` entries. `ob-sync-bob.service` nevertheless still
fails every 30 s with `Sync failed: Error: Vault limit exceeded.` because
attachment version history for the just-deleted PDFs still counts against the 1
GB Standard-plan ceiling.

Per the Q2 decision recorded on phase bob-cli-1e.4, the chosen remedy is to wait
for that history to expire (roughly two weeks on Standard) rather than execute
the documented fresh-remote-vault rebuild. The epic was closed on that basis, so
this task carries the remaining verification.

**Check daily until sync goes green.** If it has not recovered by roughly
2026-09-10, escalate to the owner with the two documented alternatives: the
fresh-remote-vault rebuild in `docs/obsidian-sync-exclusions.md` / plan
`202608/unsync_old_lib.md` phase `verify`, or a Sync Plus upgrade (10 GB, 200 MB
max file size, 12-month history).

While this is red, `bob nightly` aborts before `move-done-tasks` and
`bulk-git-commit` (see the shared sync gate in `src/native/nightly.rs`), so the
vault Git repo receives no automatic commits or pushes. Workaround until then:
run `bob bulk-git-commit` directly, which does not go through the sync gate.

---

\## Bug

- **Location:** `ob-sync-bob.service / Obsidian Sync remote vault (Standard plan, 1 GB)`

\```bash
systemctl --user status ob-sync-bob.service --no-pager | tail -20
\# 2026-08-27 09:xx: "Sync failed: Error: Vault limit exceeded." every 30s

\# confirm the drain is still complete and the residue is history, not live content:
python3 -c "
import sqlite3, json
D='/home/bryan/.config/obsidian-headless/sync/8a259ad922718b6d8400c1f0e3ba8abe/state.db'
rows=[json.loads(d) for p,d in sqlite3.connect(D).execute('select path,data from server_files')]
live=[r for r in rows if not (r.get('folder') or r.get('deleted'))]
print(len(live),'live files', sum(r.get('size',0) for r in live)/1e6,'MB')
"
\# expect ~5804 files / ~114.5 MB, 0 old_lib entries
\```
Green means the service logs completed cycles with no `Vault limit exceeded`,
and a scratch note edit round-trips to another device.


Vault sync is down on every device and bob nightly aborts before move-done-tasks and bulk-git-commit, so done-task archival stops and the vault Git repo gets no automatic commits or pushes for as long as this lasts (expected up to ~2 weeks from 2026-08-27).

## Notes

[2026-08-27T21:33:10Z · bob-cli-1n.land] Superseded by epic bob-cli-1n. This task asked to re-check the Obsidian Sync quota daily until ob-sync-bob.service stopped reporting 'Vault limit exceeded'. That service is now disabled and inactive on athena and the Obsidian Sync core plugin is off in the vault config; the vault syncs through git only. Verified live: systemctl --user is-enabled ob-sync-bob.service reports disabled and is-active reports inactive. Unlinking Sync and canceling the subscription remain deliberate user-timed steps after the soak, tracked in docs/vault-git-sync.md rather than by a daily quota poll. Closed by bob-cli-1n.land.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1i: Re-check Obsidian Sync quota daily until ob-sync-bob.service stops reporting Vault limit exceeded [closed]"]
```
