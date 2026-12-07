# Bead: bob-cli-vg.6.1.1 — Reference reparent service and residence picker model

[Bead Pages](../README.md) / [bob-cli-vg.6.1](bob-cli-vg.6.1.md) / bob-cli-vg.6.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.md) · **Assignee:** `bob-cli-vg.6.1.1` · **Size:** medium
**Created:** 2026-12-07 03:40:44 EST · **Closed:** 2026-12-07 06:30:23 EST
**Plan:** [202612/ref\_reparent\_obsidian\_gestures.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_obsidian_gestures.md)

## Description

reparent-service: add the desktop ledger-tools refReparent API, capability availability, cached residence candidates, guarded report handling, and focused service/model tests.

## Notes

[2026-12-07T11:29:32Z · bob-cli-vg.6.1.1] PROPOSED FOLLOW-UP: bob-plugins scripts/test-ledger-tools-property-editor-write-safety.cjs "rename and delete close the open modal and clear dead Done buttons" fails identically on clean master 72a70271 (dead Done button not removed, 1 !== 0) — already tracked by bob-cli-vh; not caused by reparent-service.

[2026-12-07T11:29:39Z · bob-cli-vg.6.1.1] PROPOSED FOLLOW-UP: bob-plugins test:perf scripts/test-editor-update-cpu-performance.cjs expanded editor workload exceeds its budget under host load (cursor+scroll 34.89 and 34.55 ms/op vs 34.5 on this tree and on clean master 72a70271 respectively; load avg 7-15) — already tracked by bob-cli-um; reparent-service adds no editor extensions.

[2026-12-07T11:30:02Z · bob-cli-vg.6.1.1] HANDOFF for reparent-surfaces (bob-cli-vg.6.1.2): bob-plugins ledger-tools 1.187.18 adds callable api.refReparent v1 (fragments 174c model / 174d mixin; docs/develop/plugin-apis.md). refReparent(notePath, route, {dryRun}) -> {ok,status,code,message,hint,applied,committed,refresh,nothingWritten,uncertain,report,reference,moveBack,...}; statuses previewed|unchanged|applied|refused|partial|uncommitted|sync_failed|unknown|unavailable|invalid|busy|failed. Gate gestures on api.refReparent.available().available (sync, never spawns); probe() resets the bounded catalog re-probe for explicit gestures. candidates({force}) = cached explicit-open capture-targets load; rows(snapshot,{currentParent,query,limit}) pins the disabled current row, then direct project children, then bob order (pure). describe(result) gives tone/headline/lines/toast; refresh after any result.refresh; never restore when !nothingWritten. Also fixed in 298v: a transient catalog failure no longer downgrades a confirmed contract/refContract slot.

[2026-12-07T11:30:09Z · bob-cli-vg.6.1.1] DEPLOY EVIDENCE: bob plugins sync refused because the vault held an uncommitted ledger-tools build from bob-cli_12 (base ee433e9, 05:37:59Z). Verified byte-for-byte (main.js, styles.css, manifest) that it equals 72a70271 (bob-cli-va.land) minus f52c7f32, so the deployed bytes were in no commit and the vault lacked f52c7f32 subtrack-save work. Per docs/develop/deployment.md, deployed clean 72a70271 with -F (stash, sync, pop), then deployed this phase build without -F; vault now carries 72a70271 plus reparent-service (uncommitted stamp until this commit lands).

[2026-12-07T11:30:23Z · bob-cli-vg.6.1.1] reparent-service done in bob-plugins (ledger-tools 1.187.18): api.refReparent v1 runs `ref reparent <note> <route> -f json` (+ -d preview, no -o) via bobSpawnJson with resolved bob + BOB_DIR, desktop-only; adapter decoder keeps the full landed schema-1 report through nonzero exits and classifies refused vs partial/uncommitted/sync_failed/unknown with refresh/nothingWritten/moveBack; props_ref_reparent_v1 settles on the 298v per-bob-path catalog cache (bounded re-probe, stale/other-binary discarded, positive show evidence) with sync available(); cached explicit-open capture-targets candidates filtered to root inbox/area/open project and ranked (disabled current, children, bob order) without spawning; describe() wording. Verified: 22 new tests (scripts/test-ledger-tools-ref-reparent.cjs, real spawn wrapper with stubbed execFile) + updated capability tests pass; npm test only fails pre-existing bob-cli-vh (write-safety) and load-sensitive bob-cli-um (editor CPU), both reproduced on clean 72a70271; npm run validate, build:check, docs:inventory:check, and docs-check (bob-cli gate) pass; real workspace-built bob in a scratch vault with bare origin: preview, live apply (committed+synced, move back), unchanged repeat, refusal, frontmatter-owned and archived previews decode correctly. Deployed via bob plugins sync. No epic symbols.

## Dependencies

- **Blocks:** [bob-cli-vg.6.1.2](bob-cli-vg.6.1.2.md) ✓ · ⧖ 2026-12-07

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.6.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.1/README.md) | [bob-cli-vg.6.1.1](bob-cli-vg.6.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@2138f15`](https://github.com/bobs-org/bob-plugins/commit/2138f159592765a4c12e148e62e21170bfabd2b9) | feat(ledger-tools): add api.refReparent reference reparent service | [bob-cli-vg.6.1.1](bob-cli-vg.6.1.1.md) | 2026-12-07 06:31:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-vg.6.1.2][2] | Check sibling phase deliverables to reuse service API | 1 |
| read-by | [agent:bob-cli-vg.6.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md

<!-- sase:referenced-by:end -->
