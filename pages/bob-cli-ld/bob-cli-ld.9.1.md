# Bead: bob-cli-ld.9.1 — Bob Ledger Tools projects catalog card

[Bead Pages](../README.md) / [bob-cli-ld.9](bob-cli-ld.9.md) / bob-cli-ld.9.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ld.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ld.9.md) · **Assignee:** `bob-cli-ld.9.1.land`
**Created:** 2026-11-13 15:29:27 EST · **Closed:** 2026-11-14 06:49:24 EST
**Plan:** [202611/projects\_catalog\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/projects_catalog_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/projects_catalog_card.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/projects_catalog_card.md

<!-- sase:links:end -->

## Description

Complete bob-cli-ld.9 with a live projects card, reliable auto-sync, pane-local interactions, real Obsidian evidence, and verified deployment.

## Notes

[2026-11-14T00:51:28Z · bob-cli-ld.9.1.3--6] Child phase `bob-cli-ld.9.1.3` completed the real Obsidian Projects UI acceptance (43/43), focused Projects tests (44/44), plugin manifest validation (11/11), and `bob plugins sync` without `--force` (Bob Ledger Tools 1.116.0 deployed). Audited artifacts attached here: acceptance report `file:explicit:a82786253010f6aaf7592fb4` and five-capture evidence bundle `file:explicit:c3b273cf00b5beffe099ebd8` (desktop/mobile light/dark Live Preview plus desktop light Reading). Evidence includes the exact acceptance command and hashes/view/theme/dimensions for every image.

Verification remains incomplete, so phase `bob-cli-ld.9.1.3` stays open and no ancestor is closed. `npm test` has three unit failures and a performance threshold failure; plugin docs checks report three reference pages over their 6000-word budget; `just check` has three unrelated bob-cli library test failures. The phase note records exact test names, measured thresholds, docs counts, commands, and the proposed follow-up.

[2026-11-14T11:49:24Z · 1cd--code] Catalog implementation and current-vault acceptance are complete. bob projects sync -d reports catalogs current, list reports 21 current catalogs and 100 projects, and the scratch compatibility checks preserved bytes while returning reserved_drawer.

## References

- file:explicit:a82786253010f6aaf7592fb4
- file:explicit:c3b273cf00b5beffe099ebd8

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ld.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.9.1.land/README.md) | [bob-cli-ld.9.1](bob-cli-ld.9.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Confirm gates and current states before the approved close sequence | 3 |
| read-by | [agent:bob-cli-ld.9.1.1][2] | Need parent epic DECISIONS and whether earlier work landed | 1 |
| read-by | [agent:bob-cli-ld.9.1.3--6][3] | verify recorded UI evidence, follow-up, and lifecycle status | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.9.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ld.9.1.3.md

<!-- sase:referenced-by:end -->
