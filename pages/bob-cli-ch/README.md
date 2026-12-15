# Bead: bob-cli-ch — bob plugins sync/list should warn when a deployed custom plugin's vault folder is not git-ignored or is tracked

[Bead Pages](../README.md) / bob-cli-ch

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md) · **Size:** medium
**Created:** 2026-10-26 12:40:59 EDT · **Closed:** 2026-10-27 06:16:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cd][1] | The incident this feature prevents recurring: bob-articles was hand-omitted from the vault custom-plugin ignore block |
| related | [bead:bob-cli-cu][2] | ch adds vault-ignore checks to the same plugins sync/list surface; a deploy stamp must stay git-ignored |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cd/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cu/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

`bob plugins sync` and `bob plugins list` should check, for every custom plugin they deploy, that the vault ignores `.obsidian/plugins/<id>/` and tracks none of its files, and warn loudly (sync output, JSON, and the list/drift view) when it does not. Today nothing ties the plugin roster to `~/bob/.gitignore`: its custom-plugin block lists each plugin folder by hand, so a newly added plugin is committed by vault-sync and one host's deploy overwrites another's (this is exactly bob-cli-cd, where bob-articles was missed for ~10 days).

Evidence: `src/native/plugins/{sync,scan,guard}.rs` never consult the vault's ignore rules (no `gitignore`/`check-ignore` use in `src/native/plugins/`). The fix for bob-cli-cd (vault commit 0b682436, gate custom-cda73055-0c77-470b-812c-254b91448337) hand-added `.gitignore:69` and untracked the files on athena, apollo, and mac in one coordinated step; bob-command-mode was likewise hand-added at `.gitignore:70`.

Proposed scope: detection plus warning, implemented with `git check-ignore` / `git ls-files` against the vault. Never run `git rm --cached` automatically, because untracking on one host deletes the files on the others at their next pull. Whether sync may also append a missing ignore line itself, when no plugin file is tracked yet, is a design choice for the triager. It writes the shared vault `.gitignore` through vault-sync.

Proposed by phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.1 (PROPOSED FOLLOW-UP, note #2) and routed by the batch-13 lander.


Batch-13 phase vault-plugin-ignore owned only the bob-cli-cd repair: add the bob-articles ignore rule and run a coordinated untrack plus redeploy across hosts. Making the plugin roster enforce the vault ignore rules is new bob plugins tooling, outside that bounded repair and outside the batch's five-task assignment.

## Notes

[2026-10-27T07:02:02Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land] INTEGRATION NOTE (batch-15 lander, bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land): this task's evidence line ('no gitignore/check-ignore use in src/native/plugins/') is now partly stale. Batch-15 phase .3 (bob-cli 115a3610) added git check-ignore / ls-files checks in src/native/plugins/deploy.rs. A Git vault must ignore and not track .obsidian/plugins/<id>/.bob-deploy.json (STAMP_IGNORE_HINT '.obsidian/plugins/*/.bob-deploy.json'), and sync refuses otherwise; --force does not bypass it. That check covers only the stamp file, not the plugin's managed files or folder, so this task's folder-level ignore and tracking warning is still open. Reuse the deploy.rs ignore helpers instead of adding a second mechanism. On 2026-10-27 all 8 custom plugin folders on athena are ignored (git check-ignore).

[2026-10-27T10:16:10Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land] Resolved per plan decision plugin_ignore=warn by batch-16 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.4: bob-cli 49f6131d and bob-plugins 3886e69 (deployment docs). check_plugin_ignore() in src/native/plugins/deploy.rs reuses the stamp git ls-files/check-ignore probes on the whole .obsidian/plugins/<id>/ folder and every managed file. A tracked, not_ignored, or unknown finding prints under the sync and list rows, including dry-run and refusals, and appears as vault_ignore in both JSON shapes. It never blocks, edits .gitignore, or untracks files. Six maintained tests in src/native/plugins/tests.rs; CI 40467791035 is green on ubuntu and macOS. Lander check against the live vault with the workspace bob at c2b69089: sync --dry-run and the real sync of bob-plugins master 88f0cdd reported no vault_ignore findings (0 copied, 22 unchanged). bob plugins list reports 8 synced, 0 drift, and the JSON has no vault_ignore entries. The vault tree is clean.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ch: bob plugins sync/list should warn when a deployed custom plugin's vault folder is not git-ignored or is tracked [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.4][1] | need task details for plugin-ignore-guard phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][2] | Lander: verify target task scope and notes before closing or routing evidence | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][3] | Batch-16 ranking: need full typed body | 2 |
| read-by | [agent:dl--1][4] | Check the recurrence guard related to the sync warning | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dl.md

<!-- sase:referenced-by:end -->
