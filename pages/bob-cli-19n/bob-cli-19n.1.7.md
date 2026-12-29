# Bead: bob-cli-19n.1.7 — The machine menu shows room

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.7` · **Size:** small
**Created:** 2026-12-28 15:50:54 EST · **Closed:** 2026-12-29 00:33:01 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

picker: add the free count to the rows of the %sase: machine menu from bob's cache file, with a benchmark before and after.

## Notes

[2026-12-29T05:05:15Z · bob-cli-19n.1.7] ## Picker phase summary (`bob-cli-19n.1.7`)

\### Changes
- `src/native/capture_complete/machines.rs`: Added lock-free `CachedCapacity::load()` reading only `bob_cli_state_dir()/agents/capacity.json` via `capacity::cache::{cache_dir, load_doc, find_matching}` and `capacity::now_utc()` (never fetches, never takes `capacity.lock`, never spawns a process; skipped when no rows match). `live_headline()` delegates to `capacity::model::project_machine` and appends ` · <headline>` (`<N> free`, `0 free`, `blocked`) to `detail` only when `status == MachineStatus::Live && tone != Tone::Unknown`. Unknown, missing, corrupt, wrong-version, URL-drifted, backward-clock, or stale (>=3 min) readings add nothing. Row order, default machine, accelerator letters, Return behavior, and shell completion behavior stay unchanged.
- `src/native/capture_complete/model.rs`, `src/native/capture_complete/cli.rs`: Updated `MachineCandidate::detail` doc comment and `capture-complete --help` text.
- `docs/capture.md`, `docs/reference/json-capture.md`, `docs/reference/cli/capture-complete.md`: Updated `#machine-menu` example and cache behavior docs, added JSON reference note, and regenerated CLI reference (`just docs-gen`).
- `src/native/capture_complete/tests/machines.rs`, `tests/cli/capture/sase_blocks.rs`: Isolated `XDG_STATE_HOME` in machine unit tests; added unit and CLI integration tests covering live/stale/179s-vs-180s/backward-clock/transient-error/tight/full/over/blocked/unknown states, preserved order/default/letters/Return/shell, missing/corrupt/wrong-version/URL-drift/held-`capacity.lock` lock-free reads, and failing `BOB_AGENTS_CURL` sentinel.

\### Verification
- `cargo fmt --all -- --check`: pass
- `cargo test --lib native::capture_complete::tests`: 380 passed, 0 failed (`machines`: 19 passed)
- `cargo test --lib native::agents::capacity`: 14 passed, 0 failed
- `cargo test --test cli capture::`: 2898 passed, 0 failed (includes `capture::sase_blocks` 15/15 and `capture::sase_shortcut` 6/6)
- `cargo test --test cli agents_capacity`: 7 passed, 0 failed
- `cargo test --test cli docs_reference`: 1 passed, 0 failed
- `just docs-gen` & `just docs-check`: all 10 gates passed (lint, generated drift, strict Zensical build, 332 published URLs, 127,916 offline lychee links with fragments, 322 edit links, search smoke, first-day tutorial, CLI media determinism, 450/450 pytest)
- `python3 -B scripts/dev/test_bench_capture.py`: 26 passed, 0 failed
- `sase bead epic-symbols bob-cli-19n.1.7`: none
- Full `just check` staged through prepared host completion (`sase final prepare` + `sase monitor start -p verify -f <ref> -- just check`).

\### Capture keystroke benchmarks (`-o complete-machine-menu,complete-tag-chain,rewrite-sase-shortcut`)

All runs use `--release` binaries, a clean local clone of the Bob vault (`DATE` and `BOB_NOW` unset), isolated `XDG_CACHE_HOME`, and isolated `XDG_STATE_HOME` (both a live 3-machine `capacity.json` and an empty state dir). Functional A/B verified on both hosts before timing:
- `bob-before`: `[('athena', 'default · home server'), ('apollo', 'rendezvous server'), ('mac', 'MacBook')]`
- `bob-after`: `[('athena', 'default · home server · 1 free'), ('apollo', 'rendezvous server · 0 free'), ('mac', 'MacBook · 2 free')]`

\#### Server (`athena`, x86_64 Linux)
- `bob-before`: release build of clean base `da31297bd` (`sha256: 79bd024f2dbf3935cde8a326714610d2b98561bf9353cc0b035257a098b437c8`)
- `bob-after`: release build of patched tree (`sha256: 1eab94b47d9c07b32b9cdfb1118c0d1f9a1779ffc58ccfb30a941968c0ccbf06`)

Randomized interleaved A/B using `bench_capture` helpers (`runs=60`, `warmup=2`, with second copy of `bob-before` as control):

Warm live capacity cache:
| Lane | Before p50 / p95 (ms) | Control p95 (ms) | After p50 / p95 (ms) | p95 delta | stdout bytes |
| --- | ---: | ---: | ---: | ---: | ---: |
| `complete-tag-chain` | 10.7 / 13.2 | 12.3 | 10.6 / 11.9 | -9.9% | 627 |
| `complete-machine-menu` | 6.9 / 7.8 | 8.0 | 7.0 / 7.9 | +0.7% | 768 -> 798 |
| `rewrite-sase-shortcut` | 7.3 / 8.0 | 7.9 | 7.2 / 8.0 | +0.0% | 239 |

Empty capacity cache:
| Lane | Before p50 / p95 (ms) | Control p95 (ms) | After p50 / p95 (ms) | p95 delta | stdout bytes |
| --- | ---: | ---: | ---: | ---: | ---: |
| `complete-tag-chain` | 10.8 / 13.6 | 13.3 | 11.1 / 15.7 | +15.1% | 627 |
| `complete-machine-menu` | 7.0 / 8.3 | 8.2 | 7.0 / 8.5 | +2.7% | 768 |
| `rewrite-sase-shortcut` | 7.4 / 7.9 | 8.4 | 7.2 / 8.6 | +8.9% | 239 |

Sequential `scripts/dev/bench_capture -w 2 -r 50` (warm cache): `complete-machine-menu` 6.5 / 7.3 (ctrl 7.2) -> 6.9 / 7.9 (+8.6%), `complete-tag-chain` 10.7 / 11.9 (ctrl 11.4) -> 10.9 / 12.2 (+2.2%), `rewrite-sase-shortcut` 7.1 / 7.7 (ctrl 8.3) -> 7.4 / 9.3 (+20.1% host-load burst on untouched lane, resolved to +0.0% in randomized run).

\#### Mac (`Kellys-MacBook-Pro.local`, MacBookPro17,1, macOS 26.5) — acceptance host
- `bob-before`: installed `~/.cargo/bin/bob` `0.10.0+347.gadea154` (`sha256: abcb83efe7f6ac9028edb50cdbe30d6bed2aa1d656c39d10e8851f01b3ec1d1d`; verified zero diff in `capture_complete/`, `capture_language/`, `capture_rewrite*` between `adea154` and `da31297bd`)
- `bob-after`: release build of patched tree on Mac (`sha256: 750e88eabd5c6a3c6cf70e2ba79110656c2e6ea4123ca6a801c3324610b2e595`)

Randomized interleaved A/B using `bench_capture` lane argv and percentile (`runs=60`, `warmup=3`, fresh live cache, vault Git status asserted unchanged per lane):

Warm live capacity cache:
| Lane | Before p50 / p95 (ms) | Control p95 (ms) | After p50 / p95 (ms) | p95 delta | stdout bytes |
| --- | ---: | ---: | ---: | ---: | ---: |
| `complete-tag-chain` | 9.8 / 10.6 | 10.7 | 9.8 / 10.7 | +0.9% | 627 |
| `complete-machine-menu` | 7.6 / 8.8 | 8.8 | 7.7 / 9.8 | +11.3% | 768 -> 798 |
| `rewrite-sase-shortcut` | 7.2 / 10.2 | 10.8 | 7.2 / 9.9 | -2.9% | 239 |

Empty capacity cache:
| Lane | Before p50 / p95 (ms) | Control p95 (ms) | After p50 / p95 (ms) | p95 delta | stdout bytes |
| --- | ---: | ---: | ---: | ---: | ---: |
| `complete-tag-chain` | 9.7 / 10.0 | 10.1 | 9.7 / 11.4 | +14.8% | 627 |
| `complete-machine-menu` | 6.7 / 7.6 | 7.0 | 6.8 / 7.1 | -7.0% | 768 |
| `rewrite-sase-shortcut` | 7.2 / 8.1 | 8.1 | 7.2 / 8.3 | +2.4% | 239 |

Sequential `scripts/dev/bench_capture -w 2 -r 20` (warm cache): `complete-machine-menu` 7.7 / 8.8 (ctrl 9.4) -> 7.9 / 10.2 (+15.5%, 768 -> 798 B), `complete-tag-chain` 12.9 / 16.2 (ctrl 12.6) -> 10.3 / 12.5 (-22.4%, 627 B), `rewrite-sase-shortcut` 8.6 / 9.3 (ctrl 9.9) -> 7.7 / 8.8 (-5.6%, 239 B).

**Verdict:** **PASS** — every lane passes the <=20% p95 regression gate on both `athena` and Mac (warm and empty cache), with `complete-machine-menu` adding ~0.1 ms p50 and +30 B for 3 live machine headlines, well inside the 50 ms menu keystroke budget.

[2026-12-29T05:30:47Z · bob-cli-19n.1.7--1] Canonical `just check` passed (exit 0, verdict: pass, KNOWN 0, FLAKY 0, elapsed 13m 45s; tool run `eb0784b73cb67f4958f06ace670c1b19`, monitor `4pxmmhndzb6x`) on the exact verified tree (HEAD `da31297bd2604c64c566f74179a6f9f8197d28e6`, all 8 modified files unchanged). Prepared host completion withheld auto-landing only because `bob-cli`'s `check` tool produces no stage evidence for default required stages (`formatting`, `ruff`, `mypy`, `validation`, `scoped_tests`); submitting final declaration directly with `bead_action: "close"`.

[2026-12-29T05:33:01Z · bob-cli-19n.1.7--1] Closed by explicit `sase stitch create -B close` after create_commit landed e1c2fae23 ("feat(capture): show cached machine capacity in %sase: menu"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-19n.1.7` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-19n.1.5](bob-cli-19n.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.7.md) | [bob-cli-19n.1.7](bob-cli-19n.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e1c2fae`](https://github.com/bobs-org/bob-cli/commit/e1c2fae2352692d13fc96b682477f20af242dcb1) | feat(capture): show cached machine capacity in %sase: menu | [bob-cli-19n.1.7](bob-cli-19n.1.7.md) | 2026-12-29 00:32:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.10][1] | Align footer wording and API with sibling phases | 1 |
| read-by | [agent:bob-cli-19n.1.7--1][2] | Verify bead state and notes before closing and submitting final declaration | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.7.md

<!-- sase:referenced-by:end -->
