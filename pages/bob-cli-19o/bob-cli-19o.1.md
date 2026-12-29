# Bead: bob-cli-19o.1 — Vault root: root.md becomes life.md, and config names the file

[Bead Pages](../README.md) / [bob-cli-19o](README.md) / bob-cli-19o.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19o--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.md) · **Assignee:** `bob-cli-19o.1.land`
**Created:** 2026-12-28 16:18:14 EST · **Closed:** 2026-12-29 07:16:48 EST
**Plan:** [202612/vault\_root\_named\_life.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_named_life.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/vault_root_named_life.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_named_life.md

<!-- sase:links:end -->

## Description

Bryan's vault root is `life.md`. One key in Bob's config, `vault.root_file`, names it for both bob and the Obsidian plugins, so a later rename needs no code change.

## Notes

[2026-12-29T12:16:48Z · bob-cli-19o.1.land] VERIFIED: read all three phase beads, the plan, the decisions and the commits (bob-cli adea15469 and 4da17bae1, bob-plugins f1a5ad71, chezmoi 370c177a, vault d4a7826b9b). No NO COMMIT notes. Memory edits stayed inside the 8 glossary and 5 decision records Bryan approved.

LIVE, rechecked by the lander on apollo, athena and mac: bob 0.10.0+350.ge1c2fae, vault.root_file: life, life.md present, top-level root.md absent, areas check clean, areas sync -d and albums sync -d propose nothing, vault sync healthy with 0 conflicts, plugins 1.232.0 and 2.149.0 deployed. "@life Buy stamps" dry run refuses with root_holds_no_tasks (apollo). Only bob.md lines 147 and 157 still link [[root]]; they are Bryan's own task text and were left on purpose.

INTEGRATION: reviewed bob-cli commits 676f54067..e1c2fae23, bob-plugins ff156faa..604c27c7, and chezmoi and bob-mac-capture for a fixed root.md. None needed a change. On current bob-plugins master, build:check passes and 486/486 tests pass in 34 root, areas, cabinet, species, reparent and tree-walk suites. bob-cli CI passed on adea15469 through e1c2fae23; CI on 4da17bae1 (docs and memory only) was still running at close. The red macOS job is one test, tracked as bob-cli-14e, and it already failed on 1e51de276, before adea15469.

FOLLOW-UPS from bob-cli-19o.1.2: all five are known issues, so no new beads. +1 added to bob-cli-w5, 10f, 12q, 141 and pg (pg because z7 is closed as its duplicate).

LEFT AS IS: a comment at src/native/capture_targets/home_roles.rs:142 still says root.md. For a root_file with an underscore, bob's badge prints MY LIFE and the plugins print MY_LIFE; no current vault has one. Nobody has looked at the live card in Bryan's own Obsidian; the isolated Obsidian runs passed in 19o.1.2.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19o.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19o.1.land/README.md) | [bob-cli-19o.1](bob-cli-19o.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@a018188`](https://github.com/bobs-org/bob-cli--plans/commit/a018188ecfa81b36e405db431e160a74aad41b13) | chore(plans): mark vault\_root\_named\_life done | [bob-cli-19o.1](bob-cli-19o.1.md) | 2026-12-29 07:17:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19o.1.2][1] | Need parent epic status and notes | 1 |
| read-by | [agent:bob-cli-19o.1.3--4][2] | Confirm epic-level instructions and phase summary before closing bob-cli-19o.1.3 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19o.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.1.3.md

<!-- sase:referenced-by:end -->
