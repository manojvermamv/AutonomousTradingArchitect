# Reality check of the package against the code, 8 December 2026

* **What this is:** the files the 8 December code changed, and what each now says. Dated history; it is not updated
  later. The pass before it: [2026-12-07-reality-check](2026-12-07-reality-check.md).
* **Checked against:** the source repository (`OA_NEW`, branch `agentic-desk`, commit `65bccded`) and its
  `docs/decisions.md` (D-052). The commits since the 7 December pass: `6778eee6..65bccded` (34; the [P] ones below).
  All of them were released the same evening in `20261208T110217Z-5b873094e16b` (from `a5e3ff4d`, which also merged D-052).
* **How each file was checked:** a search of the package for each changed module, function and behaviour, then the
  code read at the named lines; `doc-audit.py --spec`: 99 files, 0 errors, 46 warnings (dead citations to removed or
  external files, none from these commits).
* **What was changed:** each stale file got one dated 8 December amendment below its 7 December one. The old words stay
  as history. No requirement, proof or question was added, removed or renumbered.

## What changed in the code, and where the package now says it

| Change | Code | Package files amended |
|---|---|---|
| A failed market commit keeps the minute's polls; each poll commits on its own, so its coverage names only its records; one seal and one watermark per run; a bounded retry; a tick the store would refuse is reported (E-35 #9, #10) | `market/ingest.py` (`run_once`, `_joined`, `take_drops`, `MAX_POLL_FAILURES`, `MAX_UNSAVED_POLLS`) | `design/market-data-and-canvas.md`, `SLICE-08`, `SLICE-11` |
| The kernel host no longer spins after a pass that ended before the deadline sweep (E-35 #16) | `kernel/coordinator.py` (`next_wake`, `_swept`) | `design/dispatch-and-coordination.md`, `SLICE-05`, `design/runtime-isolation-observability-deployment.md`, `SLICE-11` |
| The owner launcher `/usr/local/bin/at`; the bootstrap root copy from the staged release at every stage; the work probe's 60-minute busy window | `deploy/install.py` (`OWNER_CLI`, `owner_launcher`), at-ops `stage.sh`, `deploy/host/at-trading-work-probe` | `design/runtime-isolation-observability-deployment.md`, `SLICE-11` |
| The human CLI: overview, plain usage errors, marked results, `--json`/`AT_OUTPUT`, the browser in the same style | `interfaces/terminal.py`, `interfaces/cli.py`, `interfaces/interactive_cli.py` | `design/security-and-operator.md`, `SLICE-10`, `05-module-index.md` |
| D-052: a model score rounded before it is recorded; merged and released 8 December (buyer_edge re-bound) | `strategies/worker.py` | `design/strategies-and-cognition.md` (merged and released the same evening) |

Not in the package, so nothing to change: the restore report names (`restore-backup.sh`, at-ops), the at-dev tools
(`register.py close|move|ready`, `pc-test.sh`, `wf.sh`).

## Not fixed (older, noticed on the way)

1. `SLICE-18-server-readiness.md:92-93` cites two line ranges that no longer exist.
2. `SLICE-16-start-at-any-time.md:62, 149, 303` cite the removed `telemetry.py` and `shadow_run.py`.
3. `00-provenance.md:44` and `01-ambition.md:3` name a commit (`dc116a3`) this repository does not have.
4. `egm/package/concepts_brief.md` has 9 dead citations.
5. The 7 December record's "Not fixed" items 3 to 5 stay open.
6. `SLICE-16:187` gives the market loop fixed weekday hours; D-005 says polling follows the recorded session. Not
   checked against the code in this pass.

These are history or citation drift, not behaviour; each needs its own check before it is changed.
