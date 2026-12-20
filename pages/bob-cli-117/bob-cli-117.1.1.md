# Bead: bob-cli-117.1.1 — sase: agent-safe private task-image import

[Bead Pages](../README.md) / [bob-cli-117.1](bob-cli-117.1.md) / bob-cli-117.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p1--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1p1.md) · **Assignee:** `bob-cli-117.1.1` · **Size:** small
**Created:** 2026-12-20 08:37:21 EST
**Plan:** [202612/claim\_private\_image\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/claim_private_image_mirror.md)

## Description

agent-private-import: In the sase repo, add a supported `prepare_agent_task_image_import` entrypoint that imports one verified task image into the destination's private attachment stores only, gated by the existing core attachment audience decision, so an agent process can mirror task images without the trusted-host table.

## Dependencies

- **Blocks:** [bob-cli-117.1.2](bob-cli-117.1.2.md) ◐ · ⧖ 2026-12-20
