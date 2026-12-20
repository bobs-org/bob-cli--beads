# Bead: bob-cli-117.1.2 — sase-bob: claim mirrors images through the agent-private import

[Bead Pages](../README.md) / [bob-cli-117.1](bob-cli-117.1.md) / bob-cli-117.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p1--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1p1.md) · **Assignee:** `bob-cli-117.1.2` · **Size:** medium
**Created:** 2026-12-20 08:37:21 EST · **Closed:** 2026-12-20 10:22:12 EST
**Plan:** [202612/claim\_private\_image\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/claim_private_image_mirror.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-11a][1] | Phase note 1 identified the three baseline failures and verification witness. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-11a/README.md

<!-- sase:links:end -->

## Description

claim-private-mirror: In the sase-bob repo, make every `sase bob claim` image mirror use an agent uploader backed by the new sase entrypoint, separate image audience from bead-store visibility, add a real-sase regression for the 1oz failure, and fix the bob_claim skill's locator wording.

## Notes

[2026-12-20T15:21:57Z · bob-cli-117.1.2] PROPOSED FOLLOW-UP: sase-bob check 3 KNOWN failures identical on clean HEAD (research_swarm_unavailable) — tests/test_harvest.py::test_research_harvest_grant_proof_and_declined_via_tick, tests/test_preview_area_check.py::test_preview_shows_all_modes_without_task_text_or_project_keys, tests/test_scan.py::test_qualify_exposure_and_recheck_destination_respect_mode_visibility; witness 0f66a272e2b4383843fdf047fb10a0ce; no matching task bead

[2026-12-20T15:22:12Z · bob-cli-117.1.2] Claim always uses AgentUploader/prepare_agent_task_image_import (caller=agent, private audience). PreparedMirror.store_visibility is rechecked before upload and adoption. public_ok public stores attach private images and remind /sase_gate publish; replay does not reupload. Missing sase agent entrypoint is image_capability. Real-sase 1oz PNG lands in the private Git remote under SASE_AGENT_NAME; host caller with that marker is image_refused. Tick/redo stay store-selected. Docs and bob_claim locator wording updated. Focused pytest 122 passed. sase tool run check: lint/mypy green, 1439 passed; 3 KNOWN failures identical on clean HEAD (research_swarm_unavailable) recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [bob-cli-117.1.1](bob-cli-117.1.1.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-117.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.2/README.md) | [bob-cli-117.1.2](bob-cli-117.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-117.1.2][1] | Confirm phase is still in_progress before close and check notes | 3 |
| read-by | [agent:research.7d.cdx][2] | Confirm dependency status immediately before snapshotting the independent report | 2 |
| read-by | [agent:research.7d.final][3] | Consolidating fix-sase-bob research; checking conflict status with in-progress claim-image epic | 1 |
| read-by | [agent:research.7d.gem][4] | Inspect in-progress phase 2 of bob-cli-117.1 to avoid conflicts | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.gem/README.md

<!-- sase:referenced-by:end -->
