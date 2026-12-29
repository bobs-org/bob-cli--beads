# Bead: bob-cli-19n.1.5 — bob agents capacity asks all machines at once

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.5` · **Size:** medium
**Created:** 2026-12-28 15:50:53 EST · **Closed:** 2026-12-28 22:39:35 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

bob_command: add the bob agents capacity command, its shared cache, its JSON for the two apps, and its docs.

## Notes

[2026-12-28T22:57:49Z · bob-cli-19n.1.5] Implemented bob agents capacity (bob_command phase, honoring access=login, glance=room, warnings_now=no):
- Command: bob agents capacity [-f text|json] [-r|--refresh], alphabetically placed between bind and drop, no -b/--bob-dir, uses MachinesPin::configured() so 1 machine works; 0 machines exits 0 with empty list; malformed agents.machines exits 2 with config_invalid; unreachable machines render as rows.
- Fetch: parallel per-machine curl via subprocess_runner::run_raw (2s timeout, no redirects, 64 KiB cap, --write-out status, https:// and loopback http:// only, BOB_AGENTS_CURL test seam).
- Cache & lock: host-local private (0700/0600) atomic cache at bob_cli_state_dir()/agents/capacity.json + capacity.lock single-flight lock (20s cache TTL, 3s lock wait, generation-based -r sharing, drops rows whose name or gateway_url drifted, recovers from corrupt cache and backward clock).
- Projection & render: Contract A parser and Contract B schema_version=1 projection owning all tone/glance/fill/headline/detail/note/stale wording, plus colored & plain-readable table renderer and catalog/completion registration (agents-capacity).
- Docs: updated docs/agents.md (opening paragraph + Capacity section with states and newly-sent-task claim caveat), docs/reference/json-outputs.md, docs/reference/configuration.md (BOB_AGENTS_CURL), docs/_meta/contracts.yml, regenerated docs/README.md, docs/develop/contracts.md, docs/reference/cli/agents.md, docs/reference/cli/index.md, and updated README_TABLE_SHA256 in tools/docs/tests/test_contracts.py.
- Verified locally: unit tests native::agents::capacity::tests (14/14 in 2.02s), native::catalog::tests (14/14), runner::tests (21/21), native::completion::* (36/36), native::agents::* (237/237); CLI tests agents_capacity (7/7), agents* (147/147), catalog + docs_reference (98/98), help_options + completion (170/170); just docs-gen clean; just docs-check ALL 10 gates passed (lint, drift, strict Zensical, 330 URLs, 126,362 lychee links/0 errors, edit-links, search smoke, tutorial, media determinism, 450 pytest); cargo fmt --all -- --check clean; just check-release-tools (148/148); sase bead epic-symbols bob-cli-19n.1.5 empty.
- Latency: dead-machine -r refresh = 2029-2087 ms (< 2.5s budget) with live rows accurate; warm-cache unoptimized 466 MB debug/bob agents capacity -f json = 20.9 ms min / 25.1 ms median vs 16.3-20.6 ms debug --version baseline (~4.5 ms command work; installed release bob --version = 5.9 ms, placing release warm-cache latency around ~10 ms, < 20 ms budget).
- Handoff: staged prepared host completion monitor for canonical just check to commit and close bob-cli-19n.1.5 automatically on green.

[2026-12-29T03:39:35Z · bob-cli-19n.1.5--4] Closed by explicit `sase stitch create -B close` after create_commit landed da31297bd ("feat(agents): add bob agents capacity command, shared cache, and docs"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-19n.1.5` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-19n.1.10](bob-cli-19n.1.10.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19n.1.2](bob-cli-19n.1.2.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19n.1.7](bob-cli-19n.1.7.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19n.1.8](bob-cli-19n.1.8.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.5.md) | [bob-cli-19n.1.5](bob-cli-19n.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`da31297`](https://github.com/bobs-org/bob-cli/commit/da31297bd2604c64c566f74179a6f9f8197d28e6) | feat(agents): add bob agents capacity command, shared cache, and docs | [bob-cli-19n.1.5](bob-cli-19n.1.5.md) | 2026-12-28 22:38:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.10][1] | Need what the capacity command phase delivered | 1 |
| read-by | [agent:bob-cli-19n.1.5--4][2] | Verify bead scope and requirements before final submission | 1 |
| read-by | [agent:bob-cli-19n.1.7--1][3] | Check sibling phase close convention and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.5.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.7.md

<!-- sase:referenced-by:end -->
