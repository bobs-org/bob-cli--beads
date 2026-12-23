# Bead: bob-cli-133.1.7 — Prove both surfaces against the fixed server and reconcile docs

[Bead Pages](../README.md) / [bob-cli-133.1](bob-cli-133.1.md) / bob-cli-133.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.7` · **Size:** small
**Created:** 2026-12-22 12:06:54 EST · **Closed:** 2026-12-23 09:12:35 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

## Description

acceptance: Run both opt-in suites against landed sase-core, compare fixtures byte for byte, report latency before and after, reconcile bob-cli docs, apply the optional decision record and list the remaining installation steps.

## Notes

[2026-12-23T14:12:08Z · bob-cli-133.1.7] ACCEPTANCE. Revisions: sase-core d471085c (contains fix c93dba56), bob-plugins f43c487b, bob-mac-capture 816e2bfd. Both opt-in suites ran against (a) a scratch debug build of d471085c and (b) the server installed on athena, through a wrapper that logged each launch with the binary's hash. Isolated HOME, synthetic macros, a registered `demo` project. Node: 2 of 2 pass on each server with BOB_SASE_FIXED_SERVER=1. Swift testRealSaseWhenEnabled: passes on each with FIXED=1 and DEMO=1. No skips. A JSON-RPC probe of both URI forms gave: `%m:@xlarge #p` and `+demo %m:@xlarge #p` the same 11 rows as `#p`; an unknown project 0; automatic `note:`, `a,`, `fix (a`, `50%` 0; Ctrl+Space on an empty line 2 history rows. The first run failed twice because my synthetic catalog had no colour palette; fixed in the fixture, not in product code. FIXTURES: byte-identical, sha256 e5633d3e27153d32, triggers equal the server's list. UI: the real Obsidian script passes every stage under Xvfb; Capture's landed CI run 51338484205 is green.

[2026-12-23T14:12:16Z · bob-cli-133.1.7] LATENCY before -> after. Obsidian CPU per edit in a recipe (gate 12.5 ms): 1.81-2.23 -> 2.06-2.69 ms; held 1,700 rows 2.99-6.03 ms. Same Node test on athena's real catalog: median 6.4 -> 4.0-5.2 ms over 3 runs, slowest single reply 237-267 ms; host load was about 35, so treat these as rough. Mac menu p95, from the note on bob-cli-133.1.6, not measured again here: refresh %m 131-203 -> 30-37 ms, #p 109-214 -> 33-49, #pl 122-225 -> 32-40, %effort: no rows -> 25-33. First open 121-194 -> 73-113 ms, which meets its 100 ms budget only at the edge. Those Mac numbers predate two rebases. Mac server bench p95 1.88 -> 1.92 ms.

[2026-12-23T14:12:22Z · bob-cli-133.1.7] ROLLOUT. athena: done; the installed server (built 2026-12-22 18:43) passes the full matrix and bob-sase in the vault matches the landed build byte for byte. Mac: Capture 816e2bfd is installed and running and the vault plugin matches, but its server is core b002857b, from before the fix. Remaining, for Bryan on the Mac: (1) run `sase update`, whose source master has the fix; no tagged release has it, and `sase lsp -V` says 0.46.14 either way. (2) Reload Obsidian and use Restart server in Capture's SASE settings. UNVERIFIED in the real Mac apps: in a recipe on each surface type `%m:@xlarge #` (quiet), then `p` (macro rows), then `%` alone; check the Ctrl-N and Ctrl-P hints in Obsidian; type a new ```sase opener under a task and press Enter.

[2026-12-23T14:12:29Z · bob-cli-133.1.7] PROPOSED FOLLOW-UP: Check the shared SASE completion fixture automatically — bob-plugins scripts/fixtures/sase-completion-contract.json and bob-mac-capture Tests/Fixtures/sase-completion-contract.json must stay byte-identical, but no CI job sees both files; pinning the sha256 in each repository would catch a one-sided edit.

[2026-12-23T14:12:35Z · bob-cli-133.1.7] Both opt-in suites pass with no skips against landed sase-core d471085c and athena's installed server; contract fixtures are byte-identical; real Obsidian script and landed Mac CI are green. Added the completion-contract decision record and two bob-cli docs passages; every docs-check stage passes, run as parallel parts. Remaining: a human sase update on the Mac, then the manual checks in the rollout note.

## Dependencies

- **Depends on:** [bob-cli-133.1.1](bob-cli-133.1.1.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-133.1.4](bob-cli-133.1.4.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-133.1.6](bob-cli-133.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.7/README.md) | [bob-cli-133.1.7](bob-cli-133.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e56547d`](https://github.com/bobs-org/bob-cli/commit/e56547d7aca34471dea4d8c9a472de2069a24a88) | docs(capture): record the shared recipe completion contract | [bob-cli-133.1.7](bob-cli-133.1.7.md) | 2026-12-23 09:16:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.7][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.7/README.md

<!-- sase:referenced-by:end -->
