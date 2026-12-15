# Bead: bob-cli-a6 — Obsidian startup smoke check for plugin rollouts

[Bead Pages](../README.md) / bob-cli-a6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.12h](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.12h.md) · **Size:** medium
**Created:** 2026-10-20 13:20:37 EDT · **Closed:** 2026-10-27 06:16:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-a2][1] | startup smoke check would have caught the a2.8 relation-index OOM before rollout |
| related | [bead:bob-cli-cu][2] | a6 adds rollout verification to the same deploy flow |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-a2/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cu/README.md

<!-- sase:links:end -->

## Description

Package the CDP Obsidian startup check as a reusable script that plugin rollouts run.

Nothing in the bob-cli-a2 rollout (or the bob plugins sync docs) launches a real Obsidian before reporting success, so the 1.60.0 relation-index OOM shipped undetected. Package the ad-hoc CDP check used to verify the fix (launch Obsidian with --remote-debugging-port, hook vault reads pre/post layoutReady, count create replays and non-Markdown reads, assert layoutReady within 30s, plugin version, index ready, zero non-Markdown index entries, heap under ~1.5GB, no new Renderer crash reports) as a reusable script that rollouts run before declaring success.

---

\## Feature proposal

Package the CDP Obsidian startup check as a reusable script that plugin rollouts run.

Nothing in the bob-cli-a2 rollout (or the bob plugins sync docs) launches a real Obsidian before reporting success, so the 1.60.0 relation-index OOM shipped undetected. Package the ad-hoc CDP check used to verify the fix (launch Obsidian with --remote-debugging-port, hook vault reads pre/post layoutReady, count create replays and non-Markdown reads, assert layoutReady within 30s, plugin version, index ready, zero non-Markdown index entries, heap under ~1.5GB, no new Renderer crash reports) as a reusable script that rollouts run before declaring success.


The approved OOM-fix plan scoped the work to fixing, testing, and live-verifying the crash. Productizing the ad-hoc verification harness and wiring it into rollout gates and sync docs is separate tooling work with its own design (where the script lives, which gates run it).

## Notes

[2026-10-27T10:16:16Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land] Resolved per plan decision startup_smoke=implement by batch-16 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.5. bob-plugins 88f0cdd adds scripts/obsidian-startup-smoke.cjs (+ -lib.cjs), npm run smoke:obsidian, and an offline self-test suite wired into npm test. It launches Obsidian with CDP on an isolated scratch vault and profile, never the live vault. It asserts layout-ready within 30 s, heap below 1.5 GiB, relation index ready with zero non-Markdown keys and reads, four editor mounts (canonical daily and an ordinary note, each in Live Preview and Source), and no exceptions, rejections, or crash artifacts. --deployed-vault also checks deployed versions and sync state. The rollout gate is documented in bob-plugins docs/develop/deployment.md and bob-cli 29d6105b docs/guides/deploy-obsidian-plugins.md. Lander gate run after re-syncing master 88f0cdd: 'xvfb-run -a npm run smoke:obsidian -- --deployed-vault /home/bryan/bob --report /tmp/b16-smoke/obsidian-smoke.json' passed with layout-ready 520 ms, heap peak 58 MiB, relation ready with 0 non-Markdown keys and reads, 4/4 editors ok, 0 exceptions/rejections/crash artifacts, and the deployed vault checked (/snap/bin/obsidian on athena).

## +1 Evidence

> **+1** by `bob-cli-bp.land` · 2026-10-24 19:02:02 EDT
> **Observed since:** 2026-10-24 18:35:08 EDT
>
> Independent impact from the bob-cli-bp (Day strip) landing: bob-ledger-tools 1.67.0 (bob-plugins af1e691) registered a CodeMirror StateField whose value is {path, day, decorations} but provided it with EditorView.decorations.from(field) without a getter, so the decorations facet received a plain object and EditorView construction threw 'Cannot read properties of undefined (reading isEmpty)'. Obsidian showed 'Failed to open' for every Markdown note (Bryan's screenshot on epic bob-cli-bp note #1). All 3,647 unit tests passed because the suites stub CodeMirror; a jsdom harness with the real CodeMirror state and view packages reproduced the failure on the pre-fix main.js and confirmed the 1.67.1 fix. A rollout smoke check should also open one canonical daily note and one ordinary note in Live Preview and Source mode and assert the editor mounts without an exception, not just startup/layoutReady.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-a6: Obsidian startup smoke check for plugin rollouts [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][1] | Lander: verify target task scope and notes before closing or routing evidence | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][2] | Batch-16 ranking: need scope, size, and ownership | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land][3] | Check whether the plugin-rollout smoke check covers stale or clobbered deploys | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-bp.land][5] | Check whether the Day strip editor-crash is impact evidence for the Obsidian startup smoke check task | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bp.land/README.md

<!-- sase:referenced-by:end -->
