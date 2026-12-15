# Bead: bob-cli-we.7 — Enable route scopes in Bryan's bob config

[Bead Pages](../README.md) / [bob-cli-we](README.md) / bob-cli-we.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8u.plan` · **Assignee:** `bob-cli-we.7` · **Size:** small
**Created:** 2026-12-09 15:39:00 EST · **Closed:** 2026-12-10 12:59:36 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

## Description

chezmoi-config: add route_scopes 1 album, 2 notebook, 3 prose and route_scope_expand unique beside capture.type_leads, deploy, and smoke-check @1z and @1sa.

## Notes

[2026-12-10T14:14:30Z · bob-cli-wm.1] A sibling epic (bob-cli-wm) adds keys 4-7 to the same capture.route_scopes block after you land (bob-cli-wm.5). Please do not pre-add them.

[2026-12-10T17:59:18Z · bob-cli-we.7] PROPOSED FOLLOW-UP: apollo chezmoi source drift — ~/.local/share/chezmoi was 3 commits behind origin (aed0661d, cbcca54b, 774757d7, all bob config.yml, now deployed via a targeted apply) and `chezmoi status` shows ~/.claude/settings.json locally modified (MM), so the repo-mandated `chezmoi update -a --force` would silently clobber that local settings.json edit; reconcile settings.json into chezmoi (or re-add it) before the next forced update.

[2026-12-10T17:59:25Z · bob-cli-we.7] PROPOSED FOLLOW-UP: other hosts need bob reinstalled for rule-B — apollo ~/.cargo/bin/bob was built at 14:31 UTC, before 91f1a2dd (rule-B auto-apply), so route_scope_expand: unique was inert until this phase ran `just install` from master b6d4d437; athena and the Mac likely need `chezmoi update` plus a bob reinstall too (bob-cli-wm.5 already probes every host, so fold the check in there).

[2026-12-10T17:59:36Z · bob-cli-we.7] Added capture.route_scopes {1: album, 2: notebook, 3: prose} and route_scope_expand: unique beside capture.type_leads/type_accelerators in chezmoi home/dot_config/bob/config.yml, with a type-leads-style comment (what @1/@2/@3 do, .1z via the dot alias, older bob ignores the keys); 4-7 not pre-added per wm.1's note. Reinstalled apollo bob from master b6d4d437 (just install; the old binary predated rule-B 91f1a2dd so auto_apply was null). Deployed via targeted chezmoi apply of ~/.config/bob/config.yml from the linked checkout (deployed == source). Smoke on apollo with deployed config: capture-complete @1z -> route context, Albums scope, sole row sase_blog_zettel/ with auto_apply index 0 peel '1' overtype null; bob capture --dry-run '@1sa test' refuses (exit 2, album scope message); @2py -> python overtype 'thon'; @3 -> prose stem# rows; @10 stays ordinary; no config warnings; capture-parse grammar 48 route_scope span needs [route].

## Dependencies

- **Depends on:** [bob-cli-we.4](bob-cli-we.4.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-we.6](bob-cli-we.6.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wm.5](../bob-cli-wm/bob-cli-wm.5.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-we.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.7/README.md) | [bob-cli-we.7](bob-cli-we.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@9b11eb4`](https://github.com/bbugyi200/dotfiles/commit/9b11eb4c20b9d9ebb45143a562dffaed2f7510d8) | feat(bob-config): enable @1 album, @2 notebook, @3 prose route scopes | [bob-cli-we.7](bob-cli-we.7.md) | 2026-12-10 13:01:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.7][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-we.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-wm.5][3] | Sibling phase edits same route_scopes block; need how it deployed config | 1 |
| read-by | [agent:research.8w.cld][4] | Check in-progress route-scope phase status to plan parallel @4-@7 epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.cld/README.md

<!-- sase:referenced-by:end -->
