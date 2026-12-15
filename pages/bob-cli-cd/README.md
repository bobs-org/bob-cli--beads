# Bead: bob-cli-cd — Vault git tracks the deployed bob-articles plugin files because .gitignore omits .obsidian/plugins/bob-articles/

[Bead Pages](../README.md) / bob-cli-cd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +5 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.5c.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.5c.linker.w0.md) · **Size:** small
**Created:** 2026-10-26 10:19:43 EDT

## Previously Closed

> ↺ Closed 2026-10-26T16:43:37Z · done
>
> (none)
>
> Reopened 2026-11-12T15:30:58Z by a +1 from @dl--1

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ch][1] | The incident this feature prevents recurring: bob-articles was hand-omitted from the vault custom-plugin ignore block |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ch/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `~/bob/.gitignore (custom-plugin block, lines ~63-70)`

In the vault: `git check-ignore -v .obsidian/plugins/bob-articles/main.js` prints nothing, and `git ls-files .obsidian/plugins/bob-articles` lists main.js, manifest.json, and styles.css (committed by vault-sync, e.g. e6be603e and 4276bc93 on 2026-10-16). The same block ignores block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys, bob-project-tasks, bob-vim-surround, and task-status-cycler. Its comment also names the stale source path ~/projects/github/bbugyi200/bob-plugins (now bobs-org).

Each host's bob plugins sync of bob-articles becomes a vault commit that other hosts pull, so one host's deploy overwrites another's plugin files out of band; it also contradicts the obsidian.md memory claim that custom bob-* plugins are gitignored. Fix carefully: git rm --cached on one host deletes the files on the others at their next pull, so redeploy with bob plugins sync on each host (or ignore first and untrack in a coordinated step).

## Notes

[2026-10-26T16:43:37Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land] Fixed by batch-13 phase vault-plugin-ignore (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.1) through Bryan-approved gate custom-cda73055-0c77-470b-812c-254b91448337. Vault commit 0b682436 adds .obsidian/plugins/bob-articles/ to the custom-plugin ignore block, corrects the stale bbugyi200 source comment to bobs-org, and untracked main.js, manifest.json, and styles.css in one coordinated step across athena, apollo, and mac (vault-sync stopped, untracked, pushed, redeployed per host). Lander recheck on athena 2026-10-26: git check-ignore -v matches .gitignore:69, git ls-files .obsidian/plugins/bob-articles is empty, and the plugin files are present. bob plugins list reports bob-articles 0.2.1 synced and enabled on athena, apollo, and mac. Follow-up bob-cli-ch (warn when a deployed plugin folder is not ignored) guards against recurrence.

## +1 Evidence

> **+1** by `dl--1` · 2026-11-12 10:30:58 EST
> **Observed since:** 2026-11-12 10:30:58 EST
>
> Reproduced on the live vault on 2026-11-12, after the prior close: bob plugins sync deployed the new bob-emoji files and warned the plugin folder is not ignored. git check-ignore matched none of manifest.json, main.js, or styles.css, while git ls-files showed all three are tracked. This repeats the hand-maintained custom-plugin ignore omission and leaves a new plugin vulnerable to vault-sync commits overwriting other hosts deployment.

> **+1** by `bob-cli-ni.land` · 2026-11-19 14:20:37 EST
> **Observed since:** 2026-11-19 14:11:40 EST
>
> bob-cli-ni landing on apollo 2026-11-19 (proposed by bob-cli-ni.6 note #4): bob-emoji is still not ignored. git ls-files .obsidian/plugins/bob-emoji lists data.json, main.js, manifest.json, styles.css; git check-ignore matches nothing; bob plugins list warns about the 4 tracked files. Same hand-maintained ignore-block omission as bob-articles; needs the same coordinated untrack across athena, apollo, and mac.

> **+1** by `bob-cli-q5.4.1.land` · 2026-11-26 12:09:55 EST
> **Observed since:** 2026-11-26 11:58:26 EST
>
> bob-cli-q5.4.1 landing on athena 2026-11-26 (proposed by bob-cli-q5.4.1.1 note #3): bob plugins sync --dry-run still warns that .obsidian/plugins/bob-emoji has 4 tracked files; git ls-files lists data.json, main.js, manifest.json, styles.css and git check-ignore matches nothing (bob-articles matches .gitignore:81). Same hand-maintained ignore-block omission; needs the coordinated untrack across hosts.

> **+1** by `bob-cli-qm.land` · 2026-11-27 07:29:21 EST
> **Observed since:** 2026-11-27 07:15:00 EST
>
> bob-cli-qm landing (proposed by bob-cli-qm.7--2 note #8): on athena 2026-11-27, bob plugins sync/list still report vault_ignore status=tracked for .obsidian/plugins/bob-emoji. git ls-files lists data.json, main.js, manifest.json, and styles.css. git check-ignore matches nothing for bob-emoji but matches .gitignore:81 for bob-articles. Same hand-maintained ignore-block omission; it still needs the coordinated untrack across athena, apollo, and mac, never a one-host git rm --cached.

> **+1** by `bob-cli-sa.land` · 2026-11-30 20:29:15 EST
> **Observed since:** 2026-11-30 19:54:24 EST
>
> Proposed by bob-cli-sa.3 (note #4); reproduced by the bob-cli-sa land agent on apollo 2026-12-01: bob plugins sync at bob-plugins f488a4c8 warns that .obsidian/plugins/bob-emoji has 4 tracked files in vault Git (data.json, main.js, manifest.json, ...) and the folder is not in the vault .gitignore. Same remediation as bob-articles: ignore .obsidian/plugins/bob-emoji/ and untrack in one coordinated cross-host step.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cd: Vault git tracks the deployed bob-articles plugin files because .gitignore omits .obsidian/plugins/bob-articles/ [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][1] | Confirm close | 3 |
| read-by | [agent:bob-cli-n5.land][2] | Re-triage candidate for the T4 backlog epic | 1 |
| read-by | [agent:bob-cli-n7.land--a][3] | Read triage notes and evidence dated 2026-11-17 onward before closing or selecting candidates | 4 |
| read-by | [agent:bob-cli-r8.land][4] | Need full reproduction fields and new-task triage evidence | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--3][5] | Confirm status of the bob-emoji tracked-files task cited in the s9.13.1 close note | 1 |
| read-by | [agent:bob-cli-sa.land][6] | Check whether the bob-articles vault-git tracking task covers the bob-emoji tracked-files follow-up from bob-cli-sa.3 | 1 |
| read-by | [agent:dl--1][7] | Verify the after-close corroboration was recorded on the existing vault ignore bug | 2 |
| read-by | [agent:research.6i.grk][8] | Verify highest-impact product-bug task beads against current code | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dl.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
