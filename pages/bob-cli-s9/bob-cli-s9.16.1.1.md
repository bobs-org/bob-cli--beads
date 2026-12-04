# Bead: bob-cli-s9.16.1.1 — Measure a real dependency edit and incremental freshness work

[Bead Pages](../README.md) / [bob-cli-s9.16.1](bob-cli-s9.16.1.md) / bob-cli-s9.16.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.16](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.md) · **Assignee:** `bob-cli-s9.16.1.1` · **Size:** medium
**Created:** 2026-12-01 16:45:27 EST · **Closed:** 2026-12-01 20:24:24 EST
**Plan:** [202612/dependency\_gestures\_incremental\_freshness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/dependency_gestures_incremental_freshness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:00c62ee790e682325335d42e | attached via sase artifact create --bead |
| related | file:explicit:4fa37cc79d12adfb1436f1ba | attached via sase artifact create --bead |
| related | file:explicit:8216570c53c06cbbbaa2e5f4 | attached via sase artifact create --bead |
| related | file:explicit:c9caaa5ebf4c3b940a21050f | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

baseline: extend the isolated Obsidian profiler with a dependency edit, add deterministic scan and freshness counters, and publish a baseline before production changes.

## Notes

[2026-12-02T00:12:27Z · bob-cli-s9.16.1.1] Harness repair (turn 3, uncommitted at note time; host commits it into bob-plugins on top of 04d79925). Prior monitors never measured: the first failed on the hotkey dispatch, the second never started (malformed command: "verification: not found"). Root causes found with sanitized failure diagnostics: (1) the sandbox wrote an empty Bob config, so the Depends on picker refused with "Bullet property config must define a non-empty properties list"; gesture profiles now write a private config that defines only properties[dependsOn: local_task_id] (fixtureOverrides.bobConfig; background-only keeps {}). (2) Tab marking never registered; the gesture now types the target marker, waits until the selected .bob-cnp-dep-row is the target, and commits with one Return (the Depends-on one-press path). (3) The gesture also writes [id:: profiler-other__profiler-dependency-target] plus a cross-note BLOCKS mirror on the target; the postcondition now requires both in persisted target bytes, and reset restores the canonical target row through vault.process and removes the mirror, so every sample starts from identical bytes. Key diagnostics install in untimed setup only. Verified on synthetic Obsidian: smoke (3 scenarios, runs 1) passes; all-enabled --runs 4 --warmups 2 passed with dependency_edit first-use 1765.5 ms, median 1705.5 ms, p95 1759.2 ms (close_task median 2050.95 ms). Gates on 04d79925 plus these changes: npm test exit 0 (unit 10857 pass of 10861, 0 fail; perf 35/35), npm run validate 12/12, docs:gen and docs:check (BOB_CLI_DIR=bob-cli checkout) pass, bob plugins sync clean (0 copied, 34 unchanged; an earlier bob-ledger-tools refusal was resolved by the documented landed-build fast-forward, no -F). docs/develop/validation.md documents the operation, the scratch overrides, and the synthetic benchmark. The clean-source athena baseline is handed to a monitor that runs after commit.

[2026-12-02T00:12:40Z · bob-cli-s9.16.1.1] PROPOSED FOLLOW-UP: bob-plugins checkouts with node_modules older than 33b4bfe1 fail npm test — test-editor-update-cpu-performance.cjs throws MODULE_NOT_FOUND @codemirror/state until `npm ci` installs the new devDependencies from the added package-lock.json; consider a clearer preflight message or documenting `npm ci` after pulls that change package-lock.json.

[2026-12-02T01:24:10Z · bob-cli-s9.16.1.1--1] BASELINE PUBLISHED (clean source, athena). Monitor sbqx7n2zzvf7, cwd = bob-plugins checkout at HEAD 03c68bbeaf94b0f3d94d561b2d692fe5796ea6fd (fix(perf): make the profiler dependency edit open, commit, and reset; on origin/master), git status --porcelain empty; report provenance pluginSourceDirty=false (profile) and pluginSourceTreeDirty=false (synthetic). Host athena, linux 6.12.118+deb13-amd64, node v22.14.0, Obsidian 1.15.1, Bob 0.6.0 (bob sha256 c069cb8fbfd7f1dda98019e594efba752a3f7dc0fab124e86a615d874dc15f1e), profiler toolSourceSha256 4109a1a2aaacac11d6a186a4356348f0a08954d34d8efaf76ed6717b73902ebd. Date 2026-12-01 (EST); fixture date 2026-12-01.
LOAD (1/5/15 min): start 19:15:32 8.98 11.83 11.30; gate passed 19:40:33 after 26 one-minute checks with 3 consecutive 1-min loads <5 at 4.02 6.57 8.36; end 20:11:58 4.63 6.90 8.08. Both commands exited 0 (rc=0).
ARGV 1 (synthetic): node scripts/dependency-gestures-incremental-benchmark.cjs --samples 10 --output /tmp/bob-cli-s9.16.1.1-baseline/dependency-gestures-synthetic-baseline.json
ARGV 2 (real Obsidian): xvfb-run -a node scripts/obsidian-perf.cjs --scenario all-enabled --fixture-date 2026-12-01 --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --runs 10 --warmups 3 --output /tmp/bob-cli-s9.16.1.1-baseline/dependency-edit-athena-baseline.json
INPUT/FINGERPRINTS: input.fingerprint c11eabc83aeaad4337f4371deaced0bd1c204c14f6aa71b0f535b9e65b08acc9 (7657 md files, 32928205 bytes; 7751 source input files); sourceConfigurationFingerprint c7c9bf9769c01e683a56d563760b93bd88ca001ba05c2a64905c6b2568fbac03; configurationFingerprint a9950b5e4ac47f7fb3316adb2cb8fa028a46f7c5da3d22fcf1ed224a1d42db31; profileFixtureFingerprint 7bbf5d6b5763fdb0c11990cc0ca909ca738d38305d56794bbc49eac61dcdd7cb; synthetic fixture fingerprint aee22ed14e97bf00e1e39d2364cefd5b995a44066b823601046411d68fae307f. Dataview pills on; private copy; read-only bind mount; bubblewrap network isolation. input.sourceChangedDuringProfile=true: the live vault changed during the 31-min run (git sync), which is expected; every sample measured the frozen private copy, but ~/bob will not reproduce c11eabc8, so the evidence phase must use the frozen-input A/B recipe below. Managed main.js sha256 at this SHA: bob-navigation-hotkeys 02d36bec4edac49fe0a3e200825d33e5252ed8a4c74bb37aa84028d340617164, task-status-cycler 2fcbe80e7e1c2194350ebdb9153aa850e13ed7470b5be6428cbb4a66114b0e08, bob-ledger-tools 6aa50a0a9ecbe729d056bfa6db3791cdab13c67799fac8413737ad26eed741b0. Instrumentation incomplete: editorExtensions, viewPluginFactory.
ALL-ENABLED (19 plugins enabled, 19 versions verified; 1 first-use + 3 warmups + 10 steady; nearest-rank p95), ms first-use / steady min / median / p95: dependency_edit 6914.0 / 2856.6 / 4236.2 / 4911.7 (n=10); open_today 365.5 / 333.1 / 408.55 / 952.7; walk 3289.0 / 508.3 / 3871.3 / 10566.1; close_task 5011.5 / 2154.2 / 2622.75 / 5198.7; type 85.5 / 68.7 / 79.3 / 85.1; switch_note 1511.4 / 92.1 / 500.7 / 2914.3; save 2472.5 / 96.8 / 111.1 / 2730.2. Startup: cold process 13726 ms; census reload 65444 ms; idle 1000 requested / 1003 actual.
DEPENDENCY_EDIT CPU (leaf self time): first-use window 7790.8 ms = bob-ledger-tools 3591.4 (46.1%), unknown 3471.9 (44.6%), core 240.1, obsidian-tasks-plugin 174.3, bob-navigation-hotkeys 168.4, gc 87.4. Steady mean per sample window 5013.1 ms = bob-ledger-tools 2988.1 (59.6%), unknown 1405.7 (28.0%), core 213.1 (4.3%), obsidian-tasks-plugin 163.4 (3.3%), bob-navigation-hotkeys 105.5 (2.1%), gc 78.5 (1.6%). Observation: in the real vault, ledger-tools rerendering after the edit dominates. The picker owner (bob-navigation-hotkeys) is about 2% of steady CPU, so warm-read gains in the nav picker alone will move the gesture median only modestly; the evidence phase must attribute deltas by bucket. LONG TASKS (>50 ms): first-use 18 tasks, 5526 ms total, max 2052 ms; warmups 55 tasks, 10405 ms, max 495 ms; steady 177 tasks across 10 windows (per window 19,18,18,18,21,19,11,14,16,23; median 18), 33178 ms total (mean 3317.8 ms/window), max 525 ms.
SYNTHETIC (1200 unrelated notes, 3-note/3-task connected graph, 12000 freshness rows over 150 notes; 10 samples) median / p95 ms and counters: navigation firstAccess 123.803 / 130.675, repeatAccess 116.639 / 119.755, oneNoteChanges 113.207 / 118.419 (body reads 1203 every phase, peak concurrent reads 1); cycler firstAccess 1.337 / 3.581, repeatAccess 0.939 / 2.265, oneNoteChanges 0.941 / 1.865 (body reads 1203 every phase, peak concurrent 1); freshness firstAccess 310.833 / 369.653 (12000 row adaptations, 48000 evaluations), repeatAccess 0.987 / 2.255 (0 / 0), oneNoteChanges 295.477 / 310.619 (12000 / 48000).
PRIVACY SCAN: all four files are free of /home, /tmp, /snap, .local/state, scratch-root, user-name, and .md path patterns. Exact matches against all 6684 vault note basenames hit only schema keys (id, name, status, type, phase, key, active, manifest, max, command, freshness), plugin ids, the operation name "type", the host "athena", and the platform "linux". Every long JSON string is fixed profiler text. Report privacy flags all false.
ARTIFACTS: file:explicit:c9caaa5ebf4c3b940a21050f (synthetic JSON), file:explicit:4fa37cc79d12adfb1436f1ba (synthetic Markdown), file:explicit:00c62ee790e682325335d42e (athena profile JSON), file:explicit:8216570c53c06cbbbaa2e5f4 (athena profile Markdown).
FROZEN-INPUT A/B RECIPE (evidence phase): (1) Copy ~/bob once into a private snapshot: SNAP=$(mktemp -d); chmod 700 "$SNAP"; rsync -a --exclude .git ~/bob/ "$SNAP/vault/". Never archive, commit, or sase-artifact it, and delete it after the evidence run. (2) Run git -C <bob-plugins> worktree add --detach <base-wt> 03c68bbeaf94b0f3d94d561b2d692fe5796ea6fd. Do not rebuild there: the profiler installs the tracked plugins/<id>/main.js from its own checkout, and neither the profiler nor the synthetic harnesses need node_modules. (3) Under the same load gate, run sequentially from <base-wt> and then from a clean checkout at the final SHA: xvfb-run -a node scripts/obsidian-perf.cjs --scenario all-enabled --fixture-date 2026-12-01 --vault "$SNAP/vault" --executable /snap/obsidian/current/app/obsidian --bob-binary ~/.cargo/bin/bob --runs 10 --warmups 3 --output <out>/{baseline-replay,final}.json. Optionally do the same for node scripts/dependency-gestures-incremental-benchmark.cjs --samples 10. (4) Require identical input.fingerprint, sourceConfigurationFingerprint, configurationFingerprint and profileFixtureFingerprint in both reports, and sourceChangedDuringProfile=false (the snapshot is static). The replay's managed main.js hashes must equal the three above. Compare dependency_edit first-use, median, p95, CPU buckets and Long Tasks against the replay, not against this live-vault report. Then git worktree remove <base-wt>.

[2026-12-02T01:24:19Z · bob-cli-s9.16.1.1--1] PROPOSED FOLLOW-UP: obsidian-perf Markdown summary operations table is split by a blank line — scripts/obsidian-perf.cjs:2167 pushes "" right after the "| --- | ---: |" separator, so GFM renders an empty table and the operation rows as loose text (present since 1669f4aa; visible in file:explicit:8216570c53c06cbbbaa2e5f4). Drop the trailing "" and add a renderMarkdown table-shape assertion in scripts/test-obsidian-perf.cjs. JSON reports are unaffected.

[2026-12-02T01:24:24Z · bob-cli-s9.16.1.1--1] Verified the clean-source athena baseline (monitor sbqx7n2zzvf7, rc=0). bob-plugins HEAD 03c68bbe with empty porcelain and pluginSourceDirty=false; load gate passed (3 conse

… and 840 more characters

## Dependencies

- **Blocks:** [bob-cli-s9.16.1.2](bob-cli-s9.16.1.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.16.1.5](bob-cli-s9.16.1.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.16.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.1.md) | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@362aa66`](https://github.com/bobs-org/bob-plugins/commit/362aa667da0664a21bad56075f2d13bf97dc215c) | test(perf): add dependency edit and freshness baselines | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 2026-12-01 17:16:49 EST |
| bob-plugins | [`bob-plugins@94fb094`](https://github.com/bobs-org/bob-plugins/commit/94fb094736a176ff7e7c8b06078e2b3dfd0a64c5) | fix(perf): dispatch dependency hotkey in isolated profiles | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 2026-12-01 17:30:57 EST |
| bob-plugins | [`bob-plugins@03c68bb`](https://github.com/bobs-org/bob-plugins/commit/03c68bbeaf94b0f3d94d561b2d692fe5796ea6fd) | fix(perf): make the profiler dependency edit open, commit, and reset | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 2026-12-01 19:14:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.16.1.1--1][1] | Need current phase scope, notes, decisions, and prior work before continuing verification | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.1.md

<!-- sase:referenced-by:end -->
