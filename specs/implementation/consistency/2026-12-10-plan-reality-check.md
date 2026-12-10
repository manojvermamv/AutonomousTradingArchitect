# Plan against reality, 10 December 2026

* **What this is:** each slice plan in [plan/](../plan/) checked against what was built: built, mostly built (which
  steps are not) or dropped, with the evidence and where any open part is tracked. Also the [egm/](../egm/README.md)
  review records. Dated history; it is not updated later. The pass before it:
  [2026-12-09-reality-check](2026-12-09-reality-check.md) (that one checked the design text; this one checks the build
  plans).
* **Checked against:** the source repository (`OA_NEW`, branch `agentic-desk`, commit `eaae6632`) and its git log
  (`git log --oneline --grep SLICE-NN`, 639 commits in all), the source tree as it stands, the register
  (`OA_NEW/.workspace/blocker-register.md`, read only) and `docs/decisions.md` (D-001 to D-054). The specification was at
  `75cca1c`.
* **How:** for each slice file, its step table and its "as built" headings were read, not every line; each step was
  matched to a commit whose message names it; a step with no commit, or with a "not built", "waiting" or "void" note,
  was then looked up in the code (for example `bootstrap.py` `production_contracts()`) and in the register, the
  ROADMAP and `docs/decisions.md`.
* **What was changed:** one block "Status — 10 December 2026" after the title of each slice file (SLICE-01 to SLICE-18;
  SLICE-13 and SLICE-14 in [plan/history/](../plan/history/)); a status table in the
  [delivery plan](../plan/delivery-plan.md#status-of-each-slice--10-december-2026); one status line at the top of each
  egm file. The plan bodies are unchanged: they are the record of how each slice was built. No file was moved.

**Words used.** *Built*: every step has a commit, or was dropped by a decision. *Mostly built*: a named step, or part
of one, has no code. *Dropped*: built and then removed by a decision. *Installed*: part of the release the server runs.
A step can be built and not installed (the owner's choice F-2 A of 16 November 2026: no AI service, MCP gateway or
console in the first release).

## Every slice

| Slice | Status | Evidence (OA_NEW commits) | Not built, and where it is tracked |
|---|---|---|---|
| SLICE-01 disarmed financial core | built | `a917a64c` (27 Oct) | none |
| SLICE-02 ledger integrity, evidence, reads | built | `b1c40024` (27 Oct) | none |
| SLICE-03 sessions, authority, recovery | built | `13a81153` (27 Oct) | none |
| SLICE-04 intent to admission | built | steps 1–4: `bac57778` `2ed1c399` `575c8978` `1aa02b88` `36717dc6` (27 Oct) | none (`structure_v1` refuses every structure by design, Q-020) |
| SLICE-05 dispatch, conflicts, scheduling | built | steps 1–3: `6f498274` `68570b0f` `a4c4516c` (27–28 Oct) | none |
| SLICE-06 protection and safety | built | steps 1–5: `03bbbde6` `e27a4366` `3e6d36aa`+`84579d13` `50e667f8` `6b4fd7cb` (28–29 Oct) | none (`basket_at_plan` built, not the default since D-046; register E-05) |
| SLICE-07 observations, reconciliation, OpenAlgo adapter | **mostly built** | steps 1–4: `9bc45293` `ee2225a4` `c58f10eb` `1b425053` (28 Oct) | TASK-S07-05 (endpoint contracts, PRF-DOM-07) and TASK-S07-06 (native read-only credential, PRF-DOM-10), "on the owner's authorization": `production_contracts()` returns `{}`. **Tracked nowhere** (see "Not settled") |
| SLICE-08 market data and views | built | steps 1–6: `484a1ecd` `42879ddd` `fb8f2bb1` `e070d015` `7ebee6cf`+`4ecc799c` `53b7d971` (30–31 Oct) | none (C-1 closed, B-02; Canvas not deployed, E-06 "not now") |
| SLICE-09 strategies and cognition | built | steps 1–7: `8eb3a12b` `e4948d02` `412baa6d` `126eff17` `c27b6083` `370b8041` `9067a245` (2 Nov) | none (cognition not installed, F-2 A; findings W-44, W-45) |
| SLICE-10 security and operator | built in code | steps 1–10: `726ff6e5` … `75420a69` (30 Oct – 2 Nov) | none; not installed: MCP (step 8), console (step 10), F-2 A, findings W-40 to W-43; no security journal composed, so step 9 runs nowhere in production (ROADMAP item 9, W-07) |
| SLICE-11 packaging, release, supervision | **mostly built** | steps 1–8: `a4e6fbc3` `3b891d01` `e58ab2f3` `3529f246` `d24de72c` `06de958b` `da0f9bdb` `95aea41b` `5165c5f0` (3–12 Nov); steps 9–11 moved to SLICE-15 and done there | step 8's off-host security-journal adapter (ROADMAP item 9; W-07). Dropped: step 6's telemetry (`00860954`, 4 Dec) |
| SLICE-12 research, RL, custody, promotion | built | steps 1–8: `b8574eb2` `d4e8cb28` `d9536ce5` `ce5f08de` `fa533d81` `8cc23734` `9f9fbfe6` `2e52d19c` (3–4 Nov); TASK-S12-09 first half `d8cd25ad` | none; TASK-S12-09 second half dropped (server lost, D-015); research not deployed (D-03); findings W-48, W-49 |
| SLICE-13 disarmed shadow and conversion | dropped | steps 1–5: `e7f7d135` … `37755864` (4 Nov); removed `d0133c52` (19 Nov) | removed by D-015; already in `plan/history/` |
| SLICE-14 initial cutover | dropped | `cbacf4df` `99723867` (12 Nov), `e1ed9b72`; removed `d0133c52` | cutover removed by D-015 (`CFG-R11` and the fence rules stay); already in `plan/history/` |
| SLICE-15 fresh start | **mostly built** | steps 1–6: `6d584c2c` `5fc3ff58` `165788a2` `3db6e8d1` `770e5374` `f202caaa` (13–14 Nov); step 7.1–7.6 on the server (installed 18 Nov; backup 21 Nov; restore covered, E-10 closed 9 Dec) | 7.7, the switch to live: register E-34 (no date). 7.5's Linux-only rows "partly run", not re-checked: tracked nowhere |
| SLICE-16 start at any time | built | step 1 audit; steps 2–5: `13f5a9be` `ddfd35cf` `cc9dd64d` `cfa112ef` (14 Nov), `bef7ca12` | none (R2 not rebuilt in process: a recorded Deviation, covered by `test_crash_boundaries.py`) |
| SLICE-17 AI twin of BuyerEdge | **mostly built** | step 1 audit; steps 2–6: `627965db` `4b9bf64f` `1e46ebec` `dd13798b` `c1823cdc` (14 Nov), merged `b5085dfe` | step 6's live half (real socket, own unit, one analyze session): W-47, W-22; cognition not installed (F-2 A) |
| SLICE-18 server readiness | **mostly built** | step 1 audit; steps 2–8: `f85ac8ed` `b2e58d5c` `db916e2c` `5dd77853` `e397f372` `49cff2fa`+`48c21bfb` `3f6c9207` (16 Nov), merged `9b05d6ff` | step 7's candidate approval and reads (owner: with the AI service, F-2 A). Dropped: step 8 (D-039, D-040; `cf995874`, `026ecfb6`). Step 3's R-2 race on the real bucket: W-02 |

## Files recommended for `plan/history/`

The rule: a slice file moves when every step is built or dropped by a decision, so nothing waits on the plan file
itself; open review findings live in the register. Eleven files:

* `specs/implementation/plan/history/SLICE-01-disarmed-financial-core.md`
* `specs/implementation/plan/history/SLICE-02-ledger-integrity-evidence-reads.md`
* `specs/implementation/plan/history/SLICE-03-sessions-authority-recovery.md`
* `specs/implementation/plan/history/SLICE-04-intent-to-admission.md`
* `specs/implementation/plan/history/SLICE-05-dispatch-conflicts-scheduling.md`
* `specs/implementation/plan/history/SLICE-06-protection-and-safety.md`
* `specs/implementation/plan/history/SLICE-08-market-data-and-views.md`
* `specs/implementation/plan/history/SLICE-09-strategies-and-cognition.md`
* `specs/implementation/plan/history/SLICE-10-security-and-operator.md`
* `specs/implementation/plan/history/SLICE-12-research-rl-custody-promotion.md`
* `specs/implementation/plan/history/SLICE-16-start-at-any-time.md`

SLICE-10 is on the list because every step is built; what it lacks is installation (the owner's choice F-2 A) and a
composed security journal (W-07). Keep in `plan/slices/`: SLICE-07, SLICE-11, SLICE-15, SLICE-17, SLICE-18, until their open part is
built or dropped.

**Cost of the move, screened.** About 228 links outside `plan/` point at slice files, 65 of them with a `#heading`.
Leave a one-line pointer at each old path, as for SLICE-13 and SLICE-14 on 9 December; plain links then still work, but
the 65 heading links land on a pointer without that heading (doc-audit warns, it does not fail). Recommended: in the
same commit, rewrite `slices/SLICE-NN-` to `history/SLICE-NN-` in the files that link with a heading (05-module-index,
decisions/owner-questions, traceability, egm/plan/review and six design specs). Those design specs are being edited by
other agents today, so the lead does it after they land. Inside the moved files: only two links point at a slice that
stays (one in SLICE-06, one in SLICE-16); give them a `../slices/` prefix. Links to `../../design/`, `../../egm/` and
`../../consistency/` keep working, since `history/` is at the same depth as `slices/`.

## The egm/ records

Every file is finished history: the stage 5 to 8 spec reviews and the package brainstorm and zoom-out date from 26 to
27 October 2026, and the last per-step review in `egm/plan/review.md` is from early November. Every spec and slice
they reviewed is built. Each file now opens with a dated status line; `egm/plan/review.md`'s line also notes that its
last "not yet built" cells are out of date (SLICE-11 step 3a is `3529f246`; SLICE-12 steps 4 and 5 are `ce5f08de` and
`fa533d81`).

**Recommendation: move none.** The folder is already labelled a process record, off the reading path
([egm/README](../egm/README.md)). Moving it into a history folder adds one directory level, which breaks every relative
link inside the ten files and about 40 links into them (31 to `egm/plan/review.md` from 11 files), for no gain to a
reader. If a history folder is wanted later, move the whole `egm/` folder at once, not file by file.

## Not settled

1. **TASK-S07-05 and TASK-S07-06 have no owner and no row.** The code ships no endpoint contract
   (`bootstrap.py` `production_contracts()` returns `{}`, "none at this release"), so reconciliation never matches by
   client tag and a 429 stays `ambiguous`. That is the spec's safe default, not a fault, but no register row, ROADMAP
   item or decision says whether the capture is still wanted before live. Recommended: the lead adds one register row
   (owner decides: capture in analyze mode before live, or drop).
2. **SLICE-15 step 7.5's Linux-only waiting list** (and the rows SLICE-16 and SLICE-17 added to it) was "partly run"
   on 18 November and has not been re-checked row by row; many rows are likely covered by the running server, but this
   pass did not check them.
3. **SLICE-10 versus SLICE-11 for the security journal.** SLICE-10 built the journal logic; SLICE-11 step 8 owed the
   off-host adapter. ROADMAP item 9 says build it only with several operators or delegated grants; W-07 is open. Until
   the owner drops it, SLICE-11 stays "mostly built".
4. Commit messages were the only link from a step to its code; a step whose later rework carries no "SLICE-NN" in its
   message (for example the 23 November backup fix `c4b542ca`, found only because it names SLICE-11) may be missed.
