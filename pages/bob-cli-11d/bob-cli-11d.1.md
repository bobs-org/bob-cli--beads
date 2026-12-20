# Bead: bob-cli-11d.1 — sase-core: ISOBMFF/MP3 classification and the task-attachment import decision

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.1` · **Size:** medium
**Created:** 2026-12-20 11:01:38 EST · **Closed:** 2026-12-20 11:36:38 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

core-media-policy: in sase-core, route HEIC/HEIF/AVIF/M4A brands correctly in classify_magic, add MP3 magic, and add a Rust task_attachment_import_audience_decision (plus Python binding) that admits verified image, video, audio, PDF, and scan-Clean text for task mirrors. The trusted-host image table stays byte-identical.

## Notes

[2026-12-20T16:10:03Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): ended at agent killed (agent bob-cli-11d.1)

[2026-12-20T16:21:06Z · bob-cli-11d.1] PROPOSED FOLLOW-UP: Track rustfmt drift on sase-core master if still present — ./scripts/check.sh fmt-check fails identically in a clean archive of a36a9628 and with just the phase changes. Only crates/sase_core/src/editor/at_reference.rs:1114 needs its @xxlarge assertion rewrapped. Applied just fmt for the full check. No matching bob-cli task found.

[2026-12-20T16:22:01Z · bob-cli-11d.1] Integration for bob-cli-11d.3 — pass mime_type from the verified descriptor to task_attachment_import_audience_decision with purpose="task_mirror". MIME distinguishes SVG from raster images. Text, SVG and an image without a MIME need a Clean scan. Like task_image_import, the Python rule is snake_case (e.g. approved_public_mirror_import, over_cap), and Rust rule.as_str() includes the task_attachment_import_ prefix.

[2026-12-20T16:26:14Z · bob-cli-11d.1] PROPOSED FOLLOW-UP: Isolate Clippy when running checks in external Rust checkouts — nested sase-core inherits bob-cli/clippy.toml and incorrectly requires Bob-only TestEnvGuard in unchanged macro_catalog/tests/snippets.rs. Pointing CLIPPY_CONF_DIR at a temporary empty clippy.toml restores standalone defaults and the workspace lint step passes.

[2026-12-20T16:36:38Z · bob-cli-11d.1] Verified sase-core via sase tool run check (6b6f95ce4380cc72c92ff8062d06507f, exit 0, standalone Clippy defaults). All 87 core attachment tests, registered Python binding round trips, integration and script checks passed. Tested bounded ISOBMFF brand lookup, MPEG audio, canonical extensions, ordered mirror refusals, authorized public agent claims, private outcomes, SVG/text scans and public cap holds. Trusted-host image policy and tests match HEAD byte for byte. Retained just fmt's rewrap of one editor test assertion from a36a9628 so fmt-check passes. git diff --check clean and no --epic-symbol entries.

## Dependencies

- **Blocks:** [bob-cli-11d.3](bob-cli-11d.3.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.1/README.md) | [bob-cli-11d.1](bob-cli-11d.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-11d.3][2] | Need the landed core API and pin evidence before integrating the importer | 1 |
| read-by | [agent:bob-cli-11d.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
