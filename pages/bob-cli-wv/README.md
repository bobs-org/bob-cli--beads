# Bead: bob-cli-wv — apollo chezmoi source is behind origin and ~/.claude/settings.json is locally modified, so a forced update would clobber it

[Bead Pages](../README.md) / bob-cli-wv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-we.land` · **Size:** small
**Created:** 2026-12-10 13:36:15 EST

## Description

\## Bug

- **Location:** `apollo ~/.local/share/chezmoi (behind origin/master) and ~/.claude/settings.json (chezmoi status MM)`

On apollo (read-only checks, 2026-12-10, after bob-cli-we.7):

    chezmoi status
      MM .claude/settings.json
       M .config/bob/config.yml
    git -C ~/.local/share/chezmoi status -sb
      ## master...origin/master [behind 4]

bob-cli-we.7 first found the source three commits behind (aed0661d, cbcca54b, 774757d7, all bob config.yml). It deployed `~/.config/bob/config.yml` with a targeted apply from the linked checkout instead of `chezmoi update -a --force`, because the `MM` entry means `~/.claude/settings.json` holds a local edit that a forced update would overwrite without warning. The source is now 4 behind. Fix: reconcile the local settings.json edit into chezmoi (or `chezmoi add`/re-add it after review), then fast-forward the apollo source and apply, leaving `chezmoi status` clean.


The next agent or cron that follows the chezmoi repo's mandated `chezmoi update -a --force` on apollo silently discards Bryan's local Claude Code settings.json edit. Until then, apollo's chezmoi source keeps drifting, so config deploys need hand-targeted applies. Proposed by bob-cli-we.7 note #2 and triaged by the bob-cli-we land agent. Ask Bryan before discarding either side of the settings.json diff.

## +1 Evidence

> **+1** by `bob-cli-wm.land` · 2026-12-10 16:14:25 EST
> **Observed since:** 2026-12-10 16:00:27 EST
>
> Independent report from bob-cli-wm.5 note #2 (triaged by the bob-cli-wm land agent, 2026-12-10). The chezmoi source lags on every host, not only apollo: apollo ~/.local/share/chezmoi is at bef7cd70; athena and the Mac are at 774757d7. bob-cli-we.7's 9b11eb4c never reached athena or the Mac until bob-cli-wm.5 wrote ~/.config/bob/config.yml directly, after a guarded check. The deployed config.yml now byte-matches chezmoi cc24028a on all three hosts, so a later 'chezmoi update' is a no-op for it. Apollo's locally modified ~/.claude/settings.json (the Claude-written modelSettings autoCompactWindow block) would still be dropped by the chezmoi repo's 'chezmoi update -a --force' hook. A backup is at ~/.claude/settings.json.bak-before-chezmoi-update-2026-12-10 on apollo. Fix scope widens to fast-forwarding athena and the Mac too.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wv: apollo chezmoi source is behind origin and ~/.claude/settings.json is locally modified, so a forced update would clobber it [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wm.land][1] | Candidate duplicate for wm.5 chezmoi-lag follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.land/README.md

<!-- sase:referenced-by:end -->
