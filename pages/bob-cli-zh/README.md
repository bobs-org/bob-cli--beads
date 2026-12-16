# Bead: bob-cli-zh — Share the task-tag catalog: Obsidian toggle-tag picker and/or read-only bob tags list -f json

[Bead Pages](../README.md) / bob-cli-zh

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) · **Size:** large
**Created:** 2026-12-15 23:30:37 EST

## Description

\## Feature proposal

Expose the %o:<tag> catalog (TaskTagCatalog, built from capture.tags by config::load_task_tags_config) outside capture. Option 1: a read-only `bob tags list -f json` that prints catalog entries (name, description, accelerator, origin, group, hue, listed). Option 2: an Obsidian 'toggle tag' picker in bob-plugins that consumes it to add or remove a catalog tag on the task under the cursor, honoring the clock/agent groups and the agent_request_refused guard. A second vocabulary consumer is also the trigger the plan named for revisiting a top-level tags: config block. Plan follow-up 4 of plan:202612/percent_o_tag_family.md; proposed on bob-cli-yz.2 (note #4).

The epic scoped the catalog to capture surfaces only; a new CLI command and an Obsidian picker are separate features with their own contracts.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zh: Share the task-tag catalog: Obsidian toggle-tag picker and/or read-only bob tags list -f json [open]"]
```
