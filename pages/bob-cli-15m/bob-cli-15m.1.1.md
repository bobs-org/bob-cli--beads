# Bead: bob-cli-15m.1.1 — Label sentences in the journal, the CLI, and the shared vectors

[Bead Pages](../README.md) / [bob-cli-15m.1](bob-cli-15m.1.md) / bob-cli-15m.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15m.plan.md) · **Assignee:** `bob-cli-15m.1.1` · **Size:** medium
**Created:** 2026-12-23 23:46:40 EST · **Closed:** 2026-12-24 01:59:05 EST
**Plan:** [202612/described\_relation\_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)

## Description

contract: add the relation_label.describe event and its fold, the rename and reverse fixes, bob relations describe, descriptions in list and shell completion, the standing and closest-label rules, shared vectors, and docs. Additive only.

## Notes

[2026-12-24T06:58:41Z · bob-cli-15m.1.1] Contract details later phases should rely on (docs/task-relations.md RV11 and the shared vectors pin them):
- Rust: `relation_labels::standing::standing()` takes a lazy link count, so a described label never loads the catalog; `Catalog::{standing,is_undescribed,description,closest}` wrap it. `closest` is marked allow(dead_code) outside tests until the capture phase calls it; drop the attributes then.
- `closest` looks only at listed, visible, non-fixed labels, matches an inverse pair from either end, uses the typed text's length for the near limit, and counts edits by code point.
- `counts.undescribed` includes configured effect labels nothing uses yet, so it can exceed what the default list shows.
- `needs_description` on `relations rename` is omitted when the new label stays hidden, because hidden labels are exempt everywhere else. The plan's table did not spell that case out.
- `configured: true` now means "has an effect and no links", including rows listed because the label is described or hidden. capture-complete ranked rows already set it; its typed row still never does.
- `relations describe -f json` returns label, key, description, previous_description?, via, warnings[]. Pass flags, then `--`, then LABEL DESCRIPTION.
- An unhidden, undescribed, unused label is no longer listed, so undoing that unhide needs `hide --allow-unused`; the CLI hint prints it.
- New vector groups: listing, standing, closest; fold cases gained optional expected_descriptions (absent means none).

[2026-12-24T06:59:05Z · bob-cli-15m.1.1] Verified on the final tree: sase tool run check passed (run de1288e38bb2f9228be5f6b9a008f972: fmt, clippy, all tests) and just docs-check passed. Shared vectors cover fold, listing, standing, and closest, including each trap the plan names. CLI tests cover describe, its refusals, rename, and reverse, and a scratch-vault run of describe, hide, and list printed the expected output in color and with NO_COLOR. The live vault was not touched.

## Dependencies

- **Blocks:** [bob-cli-15m.1.2](bob-cli-15m.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15m.1.3](bob-cli-15m.1.3.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15m.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.1/README.md) | [bob-cli-15m.1.1](bob-cli-15m.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`abfa8a9`](https://github.com/bobs-org/bob-cli/commit/abfa8a940a7aea57f7208d0aa44240be59b019d9) | feat(relations): give relation labels a one-sentence description | [bob-cli-15m.1.1](bob-cli-15m.1.1.md) | 2026-12-24 01:59:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15m.1.1][1] | Re-check notes before closing | 2 |
| read-by | [agent:bob-cli-15m.1.2][2] | Need notes from the phase this one depends on | 1 |
| read-by | [agent:bob-cli-15m.1.3][3] | See what phase 1 landed and noted | 1 |
| read-by | [agent:bob-cli-15m.1.7][4] | Check what earlier phases landed and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.7/README.md

<!-- sase:referenced-by:end -->
