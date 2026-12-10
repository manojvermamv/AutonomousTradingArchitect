# Reality check of the package against the code, 9 December 2026

* **What this is:** what the 9 December pass checked, each place the package was wrong about the code as built, and
  how it was fixed. Dated history; it is not updated later. The pass before it:
  [2026-12-08-reality-check](2026-12-08-reality-check.md).
* **Checked against:** the source repository (`OA_NEW`, branch `agentic-desk`, commit `c1fb855`, pushed) and its
  `docs/decisions.md` (D-001 to D-053). The commits since the 8 December pass: `65bccded..c1fb855` (40; 31 of them
  [P]). The running release `20261208T173804Z-f3f6eba8e7e5` was built from `9c647e7`; the 9 December commits after it
  are pushed, not released.
* **How each file was checked:** the [P] diffs read file by file (`git diff 65bccded c1fb855 -- src deploy`, 56 files);
  each changed module, function, setting key, refusal code, event reason and command searched for in the package; the
  code read at the named place. A second, mechanical pass listed every backticked code path in the design and slice
  files that does not exist at `c1fb855`: all but the ones below are legacy paths (`OA@445eb116`) or files already
  marked removed.
* **What was changed:** each file the code contradicts got one block "Amendment 9 December 2026 (checked against
  agentic-desk c1fb855)" after its last dated note. The old words stay as history. No requirement, proof or question
  was added, removed or renumbered.

## Mismatches found, and the fix

| # | What the package said | What the code does (`c1fb855`) | Files amended |
|---|---|---|---|
| 1 | One install shape: one Linux host, systemd, one OS user per participant, peer credentials (master README deployment paragraph; §7 "keep Linux/systemd peer attestation") | D-053: `install.mode` `hardened` (default, unchanged) or `simple` (profile file only; one user, `AT_HOME`, portable supervisor, token identity; analyze and replay only; `platform/home.py`, `platform/process.py`, `platform/runner.py`, `platform/identity.py`) | master `README.md` (deployment section), `05-module-index.md`, `design/runtime-isolation-observability-deployment.md`, `design/security-and-operator.md`, `design/configuration-artifacts-release.md`, `SLICE-10`, `SLICE-11` |
| 2 | "OpenAlgo's mode is never read to gate a send" (`06-architecture-fit-and-effort.md`, `SLICE-18`, the execution-domain spec) | True in hardened. In simple mode no session opens and no new entry is admitted while OpenAlgo says live or cannot say: `SESSION_OPEN_FAILED` `simple_mode_live` / `simple_mode_unknown` (`kernel/lifecycle.py` `mode_gate`), `PRT-R06` with the same reasons (`kernel/safety.py` `mode_check`), both composed by `bootstrap.py` `simple_mode_gate`; exits and protection never ask | `06-architecture-fit-and-effort.md`, `SLICE-18`, `design/execution-domain-and-observations.md`, `design/sessions-authority-lifecycle.md`, `design/protection-and-safety.md`, `design/intent-to-admission.md`, `SLICE-03`, `SLICE-04`, `SLICE-06`, `SLICE-07` |
| 3 | `SESSION_OPEN_FAILED` reasons: `calendar_unavailable`, `holiday`, `SES-R08`, `continuity` | Also `simple_mode_live`, `simple_mode_unknown` (and D-030's mandate reasons, already in a 27 November amendment) | `design/sessions-authority-lifecycle.md` |
| 4 | Entry-only gates: storage and broker login ("two injected gates") | A third in simple mode, OpenAlgo's mode; cached inside the ledger write, asked afresh at dispatch for every entry (MON-2); its cache keeps an analyze answer at most 2 s | `design/protection-and-safety.md`, `design/intent-to-admission.md`, `design/dispatch-and-coordination.md`, `SLICE-04`, `SLICE-05`, `SLICE-06` |
| 5 | The lease's local deadline is `lease_secs` from the reading taken around the store call | Taken before the store's clock is read and ended 1 s early (`kernel/recovery.py` `LEASE_CLOCK_MARGIN_NS`, MON-3), both modes | `design/sessions-authority-lifecycle.md`, `design/dispatch-and-coordination.md`, `SLICE-03`, `SLICE-05` |
| 6 | Production lease store: R2 only; a directory store never in production | Any S3 store with conditional PUTs in hardened; `dir:<absolute path>` allowed in simple mode only (`bootstrap.py` `lease_store_for`) | `design/sessions-authority-lifecycle.md`, `design/migration-recovery-rollback-continuity.md`, `SLICE-18` |
| 7 | Settings layers: defaults, profile, environment; every bound policy pastes its digests | A simple profile adds `resources/simple.yaml` and the `AT_HOME` paths between defaults and profile, and may leave no-review digests `derived` (`settings/loader.py`, `settings/derived.py`); new keys `install.mode`, `ipc.auth` (token under hardened `CFG-R03`), `paths.state` | `design/configuration-artifacts-release.md` |
| 8 | `backup.provider` r2 or b2 | Also `s3` (any S3 store, https) and `dir` (a folder) (`operations/backup.py`) | `design/migration-recovery-rollback-continuity.md` |
| 9 | Restore chowns as the installer table says; copies straight onto the target | Reads `install.mode` first (simple: no owner, group or mode, no chown; OPE-2); copies through `.<name>.partial` and renames (OPE-3); every folder under a store gets the store's owner and group, 2750 (8 December fresh-install fix) | `design/migration-recovery-rollback-continuity.md`, `design/runtime-isolation-observability-deployment.md` |
| 10 | The installer needs hand steps on a new host (ids, the owner's groups, the work probe) | R-05: `stage` fills ids from passwd and group and adds the sudo login as the owner's row; the release writes the work probe and `/var/lib/at-ops-log`; host update files only where the host has them; the owner joins `at-operators`; a simple profile is refused `CFG-R10` (`deploy/install.py`) | `design/runtime-isolation-observability-deployment.md`, `design/configuration-artifacts-release.md`, `SLICE-11`, `SLICE-15` |
| 11 | No `at ok`, `at quickstart`, `at run`, `at token rotate` | All four exist (`operations/ok.py`, `platform/quickstart.py`, `platform/process.py`, `platform/identity.py`); `at ok` fails closed (OPE-1) | `design/security-and-operator.md`, `design/runtime-isolation-observability-deployment.md`, `SLICE-10` |
| 12 | The owner HTTP API maps a loopback peer uid only | Under token auth it also takes `x-at-owner-token` (signed, 60 s, each nonce once; INT-4) (`interfaces/api.py`) | `design/security-and-operator.md`, `SLICE-10` |
| 13 | A ledger reader fails if the ledger cannot be opened | After a boot it waits up to 300 s for the kernel to open it (R-02; `kernel/ledger/store.py` `open_when_written`); the 5-minute copy records a skip in the 15 minutes after a boot | `design/ledger-and-atomic-transaction.md`, `design/migration-recovery-rollback-continuity.md`, `SLICE-02` |
| 14 | The supervisor publishes only when the content changed | Its first cycle after a start always publishes (8 December fresh-install fix, `operations/supervisor.py`) | `design/runtime-isolation-observability-deployment.md` |
| 15 | Services end on SIGTERM and SIGINT; the strategy host and cognition need `SO_PEERCRED` | Plus Windows' SIGBREAK where it exists (`platform/process.py` `stop_signals`; INT-5); under token identity no `SO_PEERCRED` is needed (E-37) | `design/strategies-and-cognition.md`, `design/runtime-isolation-observability-deployment.md`, `SLICE-09` |
| 16 | The observer and the exposure guard: peer credentials; the guard's own working statuses | The observer also serves under token identity; the guard uses the supervisor's `WORKING_STATUSES` (OPE-4) | `design/execution-domain-and-observations.md`, `design/protection-and-safety.md`, `SLICE-07` |
| 17 | Research isolation checks the unit, slice and cgroup | Unchanged in hardened; in simple mode the unit check reads the process backend and refuses without one (isolated work needs hardened), the slice check is skipped (`research/jobs.py`) | `design/research-rl-custody-promotion.md`, `SLICE-12` |
| 18 | `SLICE-12` (line 750) cited legacy `metrics.py`, lines 353 to 386, as a path and line range; the document audit matched it to `native/taflow/examples/extra/metrics.py` (110 lines) and failed with an ERROR | Written out in words ("legacy `metrics.py`, lines 353 to 386") | `SLICE-12` |
| 19 | The spec README's glossary said the owner's decisions run D-001 to D-024 | They run to D-053 | `README.md` (this package) |

The spec README's status, the master README's deployment section and the ROADMAP's current delivery status
(a 9 December entry under the unchanged heading `#current-delivery-status--2026-12-08-utc`) were updated too.

Checked and left unchanged, because the code did not change what they say: `design/market-data-and-canvas.md` and
`SLICE-08` (`market/days.py` and `market/ingest.py` changed only their file helpers), `design/cross-cutting-invariants.md`,
`SLICE-01`, `SLICE-16`, `SLICE-17`, the [delivery plan](../plan/delivery-plan.md), the [test strategy](../tests/test-strategy.md), the [traceability matrix](../traceability.md).

## Cleanup: files moved to history

| File | Moved to | Why |
|---|---|---|
| `plan/slices/SLICE-13-disarmed-shadow-and-conversion.md` | `plan/history/` | Fully superseded by D-015: the shadow, legacy adapters, `orders/1` projection and importer were removed; what survives (`adapters/legacy_market.py`, the replay harness) is described by SLICE-15 and SLICE-16 |
| `plan/slices/SLICE-14-initial-cutover.md` | `plan/history/` | Fully superseded by D-015 (no cutover) and SLICE-15 (the fresh start); what survives (`CFG-R11` `continuity_reasons`, the fence rules) is in the configuration and migration specs |

Each old path keeps a one-line pointer, so the code's citations by name and every link still resolve. The moved files'
links to their sibling slices now point to `../slices/`; the migration spec's seven anchored links point to the new
path. Nothing was deleted. Not moved: the process records (`process/`, `egm/`, `01-ambition.md`,
`consistency/cross-document-check.md`) are already labelled records, and the owner questions and master
contradictions are still cited.

## Still open

1. The owner's question E-38: whether simple mode should also hold exits and stops once OpenAlgo is live (D-053 says
   exits are never gated). The protection spec's amendment names it.
2. Simple mode is proven by tests and the office-PC runs of 9 December (E-37), not by a release: the 9 December commits
   (`9c647e7..c1fb855`, 13 commits) are pushed, not released.
3. From the 8 December record, still not fixed: `SLICE-18:92-93` cites line ranges that no longer exist; `SLICE-16`
   cites the removed `operations/telemetry.py` and `operations/shadow_run.py` without a pin; `00-provenance.md` and
   `01-ambition.md` name a commit id that neither repository has; `egm/package/concepts_brief.md` has dead
   citations; `SLICE-16`'s fixed weekday market hours against D-005. Each is a warning in the document audit, not a
   behaviour claim.
4. The document audit's other ERROR is outside this repository: .claude/worktrees/cool-goldwasser-241201/native/taflow/README.md (a worktree copy, removed since 10 Dec 2026; never a path of this repository)
   in the source repository (a leftover worktree's taflow README names a Rust test file that is not there).
