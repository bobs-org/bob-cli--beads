# Bead: bob-cli-vf.2 — Add a repeatable PDF selector to bob ref scan

[Bead Pages](../README.md) / [bob-cli-vf](README.md) / bob-cli-vf.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8a.plan.md) · **Assignee:** `bob-cli-vf.2` · **Size:** medium
**Created:** 2026-12-06 21:42:35 EST · **Closed:** 2026-12-07 06:08:18 EST
**Plan:** [202612/highlights\_cmd\_s\_scoped\_ref\_scan.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_cmd_s_scoped_ref_scan.md)

## Previously Closed

> ↺ Closed 2026-12-07T03:41:25Z · done
>
> (none)
>
> Reopened 2026-12-07T03:42:49Z by an epic work preclaim

## Description

scan-pdf: add repeatable -p/--pdf to bob ref scan that plans, locks, and writes only named lib/ PDFs, skips hook and intake, and reports an additive scope envelope field.

## Notes

[2026-12-07T03:41:04Z · bob-cli-vf.2] Scoped dry-run on live vault: bob ref scan -d -f json -p lib/papers/agentic_software_engineering.pdf took real 34.31s user 31.70s sys 1.27s (envelope scope present, hook skipped). Vault-wide Markdown baseline + RefTaskIndex dominate; narrowing belongs to full-scan follow-up.

[2026-12-07T03:41:13Z · bob-cli-vf.2] PROPOSED FOLLOW-UP: docs-check lint fails on docs/reference/plugins/bob-ledger-tools.md over budget at 6002 words (cap 6000), untouched by this phase; pre-existing docs gate failure.

[2026-12-07T03:41:25Z · bob-cli-vf.2] Implemented repeatable -p/--pdf for bob ref scan with scoped planning/locking/writing, hook+intake skip, and additive scope envelope. Verified: 9 new scan_pdf integration tests pass, 175 highlights::scan tests pass, 31 scan_plan unit tests pass, cargo fmt clean, cargo clippy clean. Full-scan JSON stays byte-identical (scope omitted). Docs updated with scoped subsection and envelope field; just docs-gen clean.

[2026-12-07T03:42:49Z · bob-cli-vf.2] STITCH FAILED: host finalization failed (remote_baseline_missing) for run 20261206214400 (bob-cli-vf.2); reopening this run's still-current done closes.
Repositories without landing proof: main (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17; no landing marker); bob-plugins (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/bob-plugins; no landing marker).
No commit-message file was preserved by the failed attempts.
Failure evidence: remote baseline missing for managed checkout /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/bob-plugins.
Evidence locations: /home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/06/20261206214400; /home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/06/20261206214400/final_declaration_recovery_evidence.md; /home/bryan/.sase/projects/gh_bobs-org__bob-cli/rescue/202612/20261207T034248Z-ws17-main-d57f6418e128/manifest.json.
Verified snapshot unavailable for bob-plugins: git rev-parse --absolute-git-dir failed: [Errno 2] No such file or directory: PosixPath('/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/linked/bob-plugins').
Bead: bob-cli-vf.2
Close event: bob-cli-vf:000015:issue_closed:bob-cli-vf.2:77c965bef809a598b803bf068da8e74a632214b198a991281a6a0740e6061c61

[2026-12-07T11:08:18Z · bob-cli-vf.2] Re-landed the scan-pdf work: the earlier run's stitch failed (remote_baseline_missing), so I replayed its rescued snapshot (20261207T034248Z-d57f6418e128) onto master e0af0904 with a 3-way apply. One docs conflict with the reparent parent_reverts envelope field was resolved by keeping both: field order is write_pdfs, scope, …, preview_holds, parent_reverts, held. Fixed one clippy needless_borrow in tests/cli/highlights/scan_pdf.rs. Verified: cargo fmt is clean; just lint is clean; just test passes in all 51 binaries with 0 failures (lib 9171, cli 4749, and the 9 scan_pdf tests); just docs-gen leaves no drift; just docs-check passes. The earlier docs word-budget failure on bob-ledger-tools.md no longer reproduces.

## Dependencies

- **Blocks:** [bob-cli-vf.3](bob-cli-vf.3.md) ◐ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vf.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.2/README.md) | [bob-cli-vf.2](bob-cli-vf.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e275350`](https://github.com/bobs-org/bob-cli/commit/e2753506169f2cede530e19dc1c2b1a4c6aaaad1) | feat(ref): add repeatable -p/--pdf selector to bob ref scan | [bob-cli-vf.2](bob-cli-vf.2.md) | 2026-12-07 06:09:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vf.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.2/README.md

<!-- sase:referenced-by:end -->
