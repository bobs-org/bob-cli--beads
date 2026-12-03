# Bead: bob-cli-t6.8.1 — Areas re-root: the six top-level areas hang from root.md

[Bead Pages](../README.md) / [bob-cli-t6.8](bob-cli-t6.8.md) / bob-cli-t6.8.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.md) · **Assignee:** `bob-cli-t6.8.1.land`
**Created:** 2026-12-02 20:20:57 EST
**Plan:** [202612/areas\_reroot.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/areas_reroot.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md

<!-- sase:links:end -->

## Description

The six top-level areas (body, cash, dev, gtd, job, love) take parent "[[root]]". root.md, found by its exact path, becomes the area-graph sentinel and hosts the bob-owned ## Areas catalog. The Root Card's Areas cabinet goes live, and area.md becomes a pure type note. Hues, Ready caps, root-parent attribution, @routes, and Stats roots do not change.

## Notes

[2026-12-03T07:59:21Z · bob-cli-t2.land] DISCOVERED ISSUE (bob-cli-t2.land, master eb75da6f): ad296c2b (bob-cli-t6.8.1.1) updated src/native/areas/tests.rs but not tests/cli/areas.rs, so 9 CLI tests fail in cargo test --test cli: areas_bare_defaults_to_list, areas_check_exits_one_on_damaged_catalog, areas_check_exits_zero_when_clean, areas_list_json_golden_shape (top Null vs "area.md"), areas_nightly_runs_the_areas_step_before_projects, areas_sync_dry_run_prints_diffs_and_writes_nothing, areas_sync_reparents_kelly_under_family_in_one_commit, areas_sync_skips_damaged_host_and_applies_the_rest, areas_sync_writes_five_hosts_in_one_commit_then_noops. Fixtures still parent areas at [[area]], which now reads as unplaced/legacy root. Re-root the CLI fixtures and expectations at root.md.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.land/README.md) | [bob-cli-t6.8.1](bob-cli-t6.8.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.8.1.1][1] | need parent epic scope | 1 |
| read-by | [agent:bob-cli-t6.8.1.2][2] | Need parent epic status and sibling phase progress | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.2/README.md

<!-- sase:referenced-by:end -->
