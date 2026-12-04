# Bead: bob-cli-s9.1 — Scan benchmark harness and the DATE=gdate clock fix

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.1` · **Size:** medium
**Created:** 2026-11-30 10:22:03 EST · **Closed:** 2026-11-30 11:50:11 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

bench-clock: add a stdlib-Python benchmark for read-only scanning bob commands (median/p95, A/B across binaries, DATE=gdate mode), then stop bob spawning a date process per clock read, memoize the configured timezone, and hoist per-item clock reads out of project parsing.

## Notes

[2026-11-30T16:49:21Z · bob-cli-s9.1--3] Verified phase work at HEAD 36a3ef60 (perf(scans): benchmark read-only commands and cache clock setup): added the stdlib-Python read-only benchmark harness and its tests; cached configured timezone resolution; made bare date-command aliases avoid a subprocess while preserving argument-bearing command execution; and hoisted repeated project clock reads. The change touches justfile, scripts/dev/bench_scans, scripts/dev/test_bench_scans.py, src/native/env.rs, src/native/projects/{catalog,scan,surface,sync_engine}.rs, and tests/cli/projects/list.rs.

Verification passed: cargo fmt --all -- --check; python3 -B scripts/dev/test_bench_scans.py (7 tests); just check-scripts; native::env::tests (10 passed); native::projects::tests (69 passed); and CLI projects_list_output_is_byte_identical_for_the_same_vault_and_day (1 passed). Rust test compilation reported two non-failing warnings in unrelated existing code (duplicate #[test] in capture_project_note.rs and noop clone in records/render.rs). Back-to-back projects JSON outputs are byte-identical. The corrected projects trace reports 1 execve and no gdate match.

Athena benchmark tables below report median/p95 milliseconds, 3 measured runs plus 1 warmup. The before files compare the installed released /home/bryan/.cargo/bin/bob with clean master target/bob-master-release; the after files compare released bob with rebuilt phase target/bob-current-release. Each pair is ordered released / comparison binary.
Athena had no gdate executable; DATE=gdate runs used the temporary target/bench-bin/gdate -> /usr/bin/date symlink.

| Command | Plain: released / clean master | DATE=gdate: released / clean master | Plain: released / phase | DATE=gdate: released / phase |
| --- | ---: | ---: | ---: | ---: |
| capture-pomodoros | 124.624/127.246 / 130.573/156.784 | 128.965/138.653 / 129.799/130.090 | 128.796/136.819 / 125.464/125.749 | 131.965/135.778 / 126.402/132.466 |
| gmail | 238.065/242.197 / 246.283/252.709 | 229.646/232.067 / 240.165/254.760 | 230.017/230.018 / 240.932/242.663 | 226.465/235.167 / 223.009/223.103 |
| logs | 49.803/50.775 / 48.450/52.668 | 47.420/49.065 / 51.149/52.351 | 51.791/52.835 / 49.785/51.278 | 49.131/101.874 / 49.252/51.627 |
| periods | 278.989/280.647 / 269.203/275.964 | 275.549/276.527 / 271.149/335.994 | 269.399/274.878 / 269.335/281.246 | 268.555/277.194 / 265.446/273.848 |
| plan | 464.804/476.564 / 471.377/501.292 | 454.985/457.982 / 458.878/462.783 | 460.964/462.520 / 464.592/465.590 | 449.981/453.526 / 458.623/461.140 |
| projects | 209.556/218.478 / 205.968/207.388 | 396.767/397.224 / 398.725/400.927 | 211.177/216.995 / 179.964/190.379 | 399.095/403.057 / 172.820/184.208 |
| props | 877.641/898.611 / 891.202/907.091 | 895.505/915.294 / 891.704/901.276 | 901.138/901.754 / 917.417/926.818 | 891.581/896.467 / 883.247/888.839 |
| refs | 567.253/582.880 / 572.399/587.895 | 601.673/603.061 / 594.515/596.855 | 606.205/607.182 / 598.225/600.448 | 593.371/596.696 / 596.505/604.941 |
| stats | 320.194/325.314 / 334.209/343.372 | 296.442/298.498 / 305.742/305.984 | 299.354/300.044 / 297.631/301.068 | 294.831/309.367 / 288.004/296.033 |
| task-reconcile | 4754.109/4791.762 / 4875.517/4885.853 | 4779.684/4789.981 / 4655.122/4850.134 | 4698.039/4709.602 / 4751.696/4914.884 | 4742.993/4785.241 / 4916.508/4919.054 |
| walks | 480.978/500.963 / 502.017/502.274 | 479.327/487.954 / 481.987/494.803 | 476.442/478.441 / 476.031/483.864 | 480.950/481.460 / 467.310/472.846 |

Mac best-effort baseline succeeded: ssh mac was available, lid open, roost off; scripts/dev/bench_scans was copied to a remote temporary directory and run read-only against /Users/bbugyi/.cargo/bin/bob with BOB_DIR=/Users/bbugyi/bob, 3 measured runs plus 1 warmup. Median/p95 milliseconds:

| Command | Mac installed Bob |
| --- | ---: |
| capture-pomodoros | 115.424/117.758 |
| gmail | 310.979/319.699 |
| logs | 44.578/47.024 |
| periods | 249.394/260.376 |
| plan | 465.286/465.676 |
| projects | 248.081/256.755 |
| props | 770.761/785.281 |
| refs | 553.462/554.707 |
| stats | 289.088/297.104 |
| task-reconcile | 3650.725/3687.489 |
| walks | 433.856/435.221 |

[2026-11-30T16:50:11Z · bob-cli-s9.1--3] Verified and closing bob-cli-s9.1. Commit 36a3ef60 adds the stdlib-Python read-only scan benchmark and tests, caches configured timezone setup, avoids spawning for bare date aliases while retaining argument-bearing command behavior, and hoists per-item project clock reads.

All required checks passed: cargo fmt --all -- --check; python3 -B scripts/dev/test_bench_scans.py (7); just check-scripts; native::env::tests (10); native::projects::tests (69); and projects_list_output_is_byte_identical_for_the_same_vault_and_day (1). The corrected back-to-back projects JSON is byte-identical. Its trace has 1 execve and no gdate match. Rust test builds emitted two non-failing existing warnings (duplicate test attribute in capture_project_note.rs and noop clone in records/render.rs).

Athena metrics are median/p95 milliseconds (3 measured runs + 1 warmup). Each comparison cell is ordered released / comparison binary. Before = released /home/bryan/.cargo/bin/bob vs clean master target/bob-master-release. After = released bob vs rebuilt phase target/bob-current-release. Athena has no gdate, so DATE=gdate used the temporary target/bench-bin/gdate -> /usr/bin/date symlink.

| Command | Plain: released / clean master | DATE=gdate: released / clean master | Plain: released / phase | DATE=gdate: released / phase |
| --- | ---: | ---: | ---: | ---: |
| capture-pomodoros | 124.624/127.246 / 130.573/156.784 | 128.965/138.653 / 129.799/130.090 | 128.796/136.819 / 125.464/125.749 | 131.965/135.778 / 126.402/132.466 |
| gmail | 238.065/242.197 / 246.283/252.709 | 229.646/232.067 / 240.165/254.760 | 230.017/230.018 / 240.932/242.663 | 226.465/235.167 / 223.009/223.103 |
| logs | 49.803/50.775 / 48.450/52.668 | 47.420/49.065 / 51.149/52.351 | 51.791/52.835 / 49.785/51.278 | 49.131/101.874 / 49.252/51.627 |
| periods | 278.989/280.647 / 269.203/275.964 | 275.549/276.527 / 271.149/335.994 | 269.399/274.878 / 269.335/281.246 | 268.555/277.194 / 265.446/273.848 |
| plan | 464.804/476.564 / 471.377/501.292 | 454.985/457.982 / 458.878/462.783 | 460.964/462.520 / 464.592/465.590 | 449.981/453.526 / 458.623/461.140 |
| projects | 209.556/218.478 / 205.968/207.388 | 396.767/397.224 / 398.725/400.927 | 211.177/216.995 / 179.964/190.379 | 399.095/403.057 / 172.820/184.208 |
| props | 877.641/898.611 / 891.202/907.091 | 895.505/915.294 / 891.704/901.276 | 901.138/901.754 / 917.417/926.818 | 891.581/896.467 / 883.247/888.839 |
| refs | 567.253/582.880 / 572.399/587.895 | 601.673/603.061 / 594.515/596.855 | 606.205/607.182 / 598.225/600.448 | 593.371/596.696 / 596.505/604.941 |
| stats | 320.194/325.314 / 334.209/343.372 | 296.442/298.498 / 305.742/305.984 | 299.354/300.044 / 297.631/301.068 | 294.831/309.367 / 288.004/296.033 |
| task-reconcile | 4754.109/4791.762 / 4875.517/4885.853 | 4779.684/4789.981 / 4655.122/4850.134 | 4698.039/4709.602 / 4751.696/4914.884 | 4742.993/4785.241 / 4916.508/4919.054 |
| walks | 480.978/500.963 / 502.017/502.274 | 479.327/487.954 / 481.987/494.803 | 476.442/478.441 / 476.031/483.864 | 480.950/481.460 / 467.310/472.846 |

Mac attempt succeeded: ssh mac available, lid open, roost off; copied scripts/dev/bench_scans to a remote temporary directory and ran it read-only against /Users/bbugyi/.cargo/bin/bob with BOB_DIR=/Users/bbugyi/bob (3 measured runs + 1 warmup). Median/p95 milliseconds:

| Command | Mac installed Bob |
| --- | ---: |
| capture-pomodoros | 115.424/117.758 |
| gmail | 310.979/319.699 |
| logs | 44.578/47.024 |
| periods | 249.394/260.376 |
| plan | 465.286/465.676 |
| projects | 248.081/256.755 |
| props | 770.761/785.281 |
| refs | 553.462/554.707 |
| stats | 289.088/297.104 |
| task-reconcile | 3650.725/3687.489 |
| walks | 433.856/435.221 |

## Dependencies

- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.7](bob-cli-s9.7.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.8](bob-cli-s9.8.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.1.md) | [bob-cli-s9.1](bob-cli-s9.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`36a3ef6`](https://github.com/bobs-org/bob-cli/commit/36a3ef602e99cebb892e783978c714ddb69f93a6) | perf(scans): benchmark read-only commands and cache clock setup | [bob-cli-s9.1](bob-cli-s9.1.md) | 2026-11-30 11:03:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 1 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][3] | Follow-up risk review: check worker notes on in-progress phases for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
