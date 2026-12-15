# Bead: bob-cli-wm.5 — Probe every host and enable @4 through @7 in Bryan's bob config

[Bead Pages](../README.md) / [bob-cli-wm](README.md) / bob-cli-wm.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8w.plan` · **Assignee:** `bob-cli-wm.5` · **Size:** small
**Created:** 2026-12-10 09:09:12 EST · **Closed:** 2026-12-10 15:58:46 EST
**Plan:** [202612/task\_home\_route\_scopes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md)

## Description

home-config: after bob-cli-we.7 lands, probe each host's resolved bob for the four kinds, then add 4 leaf, 5 root, 6 project, 7 area to the chezmoi capture.route_scopes block, deploy, and smoke @7c plus a refused @4sa test on every host.

## Notes

[2026-12-10T20:58:26Z · bob-cli-wm.5] PROPOSED FOLLOW-UP: hosts never auto-advance bob — athena and the Mac install bob as path installs from their ~/projects/github/bobs-org/bob-cli checkouts (athena was at ea2924d4, the Mac at b6d4d437), so a release train never updates them; the plan's "wait for the next release train" fallback could never have fixed athena. Any config that names a new route-scope kind needs a per-host `git pull && just install` (or `just install-all`) first; consider a scripted per-host probe/reinstall (this phase's fixture-vault probe is a template) or a documented rollout step in docs/capture.md "Configure every host's bob".

[2026-12-10T20:58:32Z · bob-cli-wm.5] PROPOSED FOLLOW-UP: chezmoi sources still lag on every host (apollo ~/.local/share/chezmoi at bef7cd70, athena and the Mac at 774757d7; we.7's 9b11eb4c never reached athena/the Mac until this phase deployed config.yml directly). Deployed ~/.config/bob/config.yml is byte-identical to the new source on all three hosts, so a later `chezmoi update` is a no-op for it, but apollo's locally modified ~/.claude/settings.json (a Claude-written modelSettings autoCompactWindow block, see bob-cli-we.7 note #2) would still be dropped by the chezmoi repo's `chezmoi update -a --force` commit hook; a copy is saved at ~/.claude/settings.json.bak-before-chezmoi-update-2026-12-10 on apollo. Reconcile settings.json into chezmoi before the next forced update.

[2026-12-10T20:58:46Z · bob-cli-wm.5] Probed the bob that `bob` resolves to on apollo, athena, and the Mac (~/.cargo/bin/bob on each), using a throwaway config (route_scopes 1-7, expand unique) and a fixture vault. athena failed first: its bob (path install from ea2924d4) warn-skipped 4-7 and `--dry-run @4sa test` would capture 4sa.md. Fixed by fast-forwarding each host's bob-cli checkout to master 1fdef9b1 and running `just install` (athena, the Mac, and apollo from this workspace; apollo and the Mac already passed but predated db436aa3, so @7c had no auto_apply). After that, all three hosts pass: @4/@5/@6/@7 give leaf|Leaf projects, root|Root notes, project|Projects, and area|Areas, and @4sa is refused (exit 2, leaf-project scope message, no 4sa.md). Enabled `4: leaf, 5: root, 6: project, 7: area` in chezmoi home/dot_config/bob/config.yml with one block comment: the 4|5 role / 6|7 type mnemonic, what each digit offers, leaves usually the short-focus projects, @7c -> @cash, and the old-bob hazard. Deployed via a targeted chezmoi apply on apollo; on athena and the Mac (clean at 774757d7) the new file was written only after a guarded check. Deployed sha e8dbea91 matches the source on all hosts. Real-vault smoke on every host: @7c proposes cash (overtype ash; rows cash, mac_inbox, recur, vacation); @4/@5/@6/@7 list 38/27/47/18 rows; `bob capture --dry-run '@4sa test'` refuses with no 4sa.md. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-we.7](../bob-cli-we/bob-cli-we.7.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wm.4](bob-cli-wm.4.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-wm.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.5/README.md) | [bob-cli-wm.5](bob-cli-wm.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@cc24028`](https://github.com/bbugyi200/dotfiles/commit/cc24028ad8bc173066eff2652c4f6165a78c72eb) | feat(bob-config): enable @4 leaf, @5 root, @6 project, @7 area route scopes | [bob-cli-wm.5](bob-cli-wm.5.md) | 2026-12-10 15:59:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.7][1] | Sibling phase edits the same route_scopes block; check status to avoid conflicts | 1 |
| read-by | [agent:bob-cli-wm.5][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-wm.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.land/README.md

<!-- sase:referenced-by:end -->
