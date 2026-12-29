# Bead: bob-cli-19o.1.3 — Rename the note, switch the config, and update memory

[Bead Pages](../README.md) / [bob-cli-19o.1](bob-cli-19o.1.md) / bob-cli-19o.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19o--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.md) · **Assignee:** `bob-cli-19o.1.3` · **Size:** medium
**Created:** 2026-12-28 16:18:16 EST · **Closed:** 2026-12-29 07:09:09 EST
**Plan:** [202612/vault\_root\_named\_life.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_named_life.md)

## Description

cutover: wait for every host, move root.md to life.md, set `vault.root_file: life`, verify against a baseline, then update the glossary and decision records.

## Notes

[2026-12-29T12:06:57Z · bob-cli-19o.1.3--4] VERIFIED cutover (Steps 1-7 of plan:202612/vault_root_named_life.md, vault_move=agent, glossary_updates=yes, decision_record=yes, approved apollo_chezmoi_mode=config_only):

1. Host currency (scripts/dev/bob-host-currency --probe vault-root-file --plugin bob-ledger-tools=bob-vault-root-file-v1 --plugin bob-navigation-hotkeys=bob-vault-root-file-v1):
   - apollo, athena, mac all current: bob 0.10.0+350.ge1c2fae, vault-root-file probe PASS (life.md, top_level=1), bob-ledger-tools 1.232.0 (bob-vault-root-file-v1), bob-navigation-hotkeys 2.149.0 (bob-vault-root-file-v1).

2. Vault move & multi-host convergence (vault commit d4a7826b9b, vault-sync owned):
   - Renamed ~/bob/root.md -> ~/bob/life.md (+ added root to aliases); retargeted parent: "[[life]]" in all 13 direct children (all_time, body, cash, dev, gtd, job, legacy_org, love, mind, podcasts, question, quotes, type); updated all_time.md nav line to [[life|↑ life]], area.md, _templates/new_note.md, _templates/new_prose.md, and done/bob_done.md line 2815 to [[life|root]]; left .bob/, _conflicts/, _meta/, _generated/ untouched.
   - Left bob.md lines 147 and 157 untouched (Bryan's own task text for bob-cli-19o); case-insensitive vault-wide scan confirms ONLY those 2 lines match [[root...]].
   - All 3 hosts (apollo, athena, mac) converged with life.md present, top-level root.md absent, last_error=null, open_conflicts=0.

3. Chezmoi config rollout (commit 370c177a: feat(bob): configure vault.root_file as life):
   - Fast-forwarded ~/.local/share/chezmoi to 370c177a on apollo, athena, and mac; verified chezmoi diff ~/.config/bob/config.yml showed only the 5-line vault.root_file=life block; applied config-only (`chezmoi apply --force ~/.config/bob/config.yml`) on all 3 hosts per approved mode. Confirmed BOB_CONFIG_FILE unset and effective ~/.config/bob/config.yml has vault.root_file: life on all 3 hosts.

4. Post-cutover verification vs pre-move baseline across apollo, athena, and mac (cross-host identical except host-path / generated_at fields):
   - bob areas list / check / sync -d: root={path: life.md, stem: life, state: found}, catalog life.md kind=root host=life, all 20 areas (7 top-level) kept exact depth/top/hue/hue_source, 0 errors/warnings, 0 proposed changes.
   - bob albums list / sync -d: 10 albums (382 records), all 3 root albums (podcasts, question, quotes) have parent=life, owner=life, parent_kind=root, root_album=true, root=null, walk_by_origin=root_default; 0 proposed changes, 0 walk rewrites, 0 track deletions.
   - bob types list (0 diffs), bob periods list -p (0 diffs), bob capture-targets (only 7 top-level areas parent and 3 root albums owner root->life; no vault root in breadcrumbs), bob ready (only 7 top-level area parents root->life).
   - bob periods show all_time: links.parent={id: root, label: "↑ life", path: life.md}.
   - bob props show life.md: note_kind=root, ok=true, aliases=[org, root], 0 ownership diagnostics.
   - bob capture --dry-run -f json "@life Buy stamps": rc=2, code=root_holds_no_tasks on all 3 hosts.
   - bob capture --dry-run -f json "@root Buy stamps": rc=0, dry_run=true, relative_target=root.md on all 3 hosts; confirmed top-level root.md remains absent on all 3 hosts.

5. Mac clients & writer resumption:
   - Relaunched /Applications/Obsidian.app and ~/Applications/Bob Mac Capture.app on mac; confirmed both running cleanly with no configPath/bobExecutableOverride overrides, both plugins enabled with marker bob-vault-root-file-v1, and live `bob capture-parse -f json "@life Buy stamps"` returning root_holds_no_tasks + @mac_inbox rewrite (GUI click inspection of Open vault root / LIFE kicker / AREAS row / 🌳 LIFE slices ready for Bryan in Obsidian; isolated Obsidian E2E already passed 41/41 + 145/145 in bob-cli-19o.1.2).
   - Resumed bob-ref-intake.timer on apollo and athena; bob-vault-sync active and healthy (last_error=null, open_conflicts=0) across all 3 hosts.

6. Step 7 memory & docs (fast-forwarded bob-cli to origin/master e1c2fae23):
   - Updated ONLY the 8 authorized glossary strands (root-card with alias "vault root", AREAS row, stem kicker; root-note, root-album with 🌳 <STEM> badge, area-note, album-note, property-card, cabinet with AREAS row, period-note) and 5 authorized decision strands (new vault-root-file-is-configured + superseded-in-part on vault-root-is-path-canonical, areas-hang-from-the-vault-root, root-albums-hang-from-vault-root preserving question-answers-file-under-their-root, and route-scopes-cover-task-homes).
   - Ran sase memory init (0 new warnings), bob-docs gen (updated docs/reference/glossary.md and docs/develop/decisions.md), sase bead epic-symbols bob-cli-19o.1.3 (none), and BOB_BIN=$(which bob) just docs-check: all implemented gates passed (lint 0 errors, drift clean, Zensical strict build 0 issues, 332 published URLs, 127,961 lychee offline links 0 errors, 322 edit links, search smoke, tutorial, media byte-stable, 449/449 pytest passed, 1 font-group skipped).

[2026-12-29T12:09:09Z · bob-cli-19o.1.3--4] Closed by explicit `sase stitch create -B close` after create_commit landed 4da17bae1 ("docs(memory): record configurable vault root and update glossary"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-19o.1.3` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-19o.1.1](bob-cli-19o.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19o.1.2](bob-cli-19o.1.2.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19o.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.1.3.md) | [bob-cli-19o.1.3](bob-cli-19o.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@370c177`](https://github.com/bbugyi200/dotfiles/commit/370c177a2be54643f006c9ac427e93f404aab563) | feat(bob): configure vault.root\_file as life | [bob-cli-19o.1.3](bob-cli-19o.1.3.md) | 2026-12-29 06:46:06 EST |
| bob-cli | [`4da17ba`](https://github.com/bobs-org/bob-cli/commit/4da17bae1583506a5a7a4e8e0aa010af6795c244) | docs(memory): record configurable vault root and update glossary | [bob-cli-19o.1.3](bob-cli-19o.1.3.md) | 2026-12-29 07:08:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19o.1.3--3][1] | Need exact cutover steps 4-7, rollback plan, and notes | 1 |
| read-by | [agent:bob-cli-19o.1.3--4][1] | Check existing notes before recording cutover verification summary | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.1.3.md

<!-- sase:referenced-by:end -->
