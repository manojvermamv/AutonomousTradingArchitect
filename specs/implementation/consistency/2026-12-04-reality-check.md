# Reality check of the package against the code, 4 December 2026

* **What this is:** one line per design file and per slice file: what it specifies, and whether the code still matches. Dated history; it is not updated later.
* **Checked against:** the source repository (`OA_NEW`, branch `agentic-desk`, commit `1c38f372`) and its `docs/decisions.md` (D-030 to D-047).
* **Precedence is unchanged:** the master README, then ROADMAP, then this package. What runs now is written once, in the ROADMAP's current delivery status.
* **How each file was checked:**
  1. By machine: every backticked event kind against `src/autonomous_trading/resources/events.schema.json` (67 kinds), every refusal code (`XXX-Rnn`) against the source tree, every dotted setting key against `src/autonomous_trading/resources/defaults.yaml` and `src/autonomous_trading/settings/schema.py`.
  2. By hand: the statements that carry weight (defaults, operations in `src/autonomous_trading/contracts/identity.py`, routine checks in `src/autonomous_trading/kernel/recovery.py`, protection states in `src/autonomous_trading/kernel/protection.py`, units in `deploy/systemd/`).
  3. Every cited path and line by the source repository's `doc-audit.py --spec`.
* **What was changed:** each design file got one dated owner amendment at its top naming what the build changed, with the decision id. Wrong rows were corrected in place and the old words kept as "superseded". No requirement, proof or question id was removed. Each slice got one status line.

## Design files

| File | What it specifies | Does the code match? |
|---|---|---|
| `configuration-artifacts-release.md` | Settings layers, the bundle manifest, compositions, the installer and activation | Mostly. Stale: no `risk.*` keys (D-045), "ships unbound" for owner-approved values (D-032), the 15:10 cutoff (D-047), replay composition placed in `bootstrap.py` (now `replay_composition.py`). Amended. Codes 14 of 14 found |
| `cross-cutting-invariants.md` | Rules every module keeps, and the policy-field table | Yes, after one row: `protection.placement` is `stop_on_fill` (D-046). Fixed |
| `dispatch-and-coordination.md` | Claim, send, outcome; conflicts; the coordinator | Yes. Codes 19 of 20 (`DSP-R03` is marked unused in the file). `RESIDUAL_RECORDED` was never built. Noted |
| `execution-domain-and-observations.md` | Broker domain, observations, reconciliation, foreign orders | Yes for what it says. Missing: the owner's reconcile (`POSITION_RECONCILED`, D-044). Amended |
| `intent-to-admission.md` | Intent, the planner, admission checks | Mostly. Stale: the 15:10 cutoff (now 15:20, D-047). Missing: the price band and fast-market gates (D-045). Amended. Codes 22 of 22 |
| `ledger-and-atomic-transaction.md` | Events, projections, the atomic commit, reservations | Yes: 31 of its event kinds are in the schema. Missing: `POSITION_RECONCILED` (row added). `RESIDUAL_RECORDED` is in its catalogue and not in the code. Noted |
| `market-data-and-canvas.md` | The market store, views, canvas | Yes for the store and views. Missing: `spot_range` (D-045), the deletion of early data (D-041). Amended. The canvas and `BAR_SEALED` were not checked tonight |
| `migration-recovery-rollback-continuity.md` | Backup, restore, recovery, and the cutover from legacy | Half. Backup, restore and recovery match (with D-036, D-041, D-042 added). The cutover, shadow and import half is history (D-015): 14 of 20 codes and 18 event names are not in the code. Amended; not rewritten |
| `protection-and-safety.md` | Stops, targets, basket placement, kill, holds, the loss latch, square-off | No, in four places, all fixed: the default placement (D-046), the orphan inside the entry window and the cancel retry (D-043 over D-011), `risk.on_loss_breach` (D-045), the bound square-off time (D-047). `PRT-R02`, `R05`, `R07`, `R08` are marked unused in the file |
| `research-rl-custody-promotion.md` | Replay, datasets, custody, promotion | Yes, except where it says `bootstrap.py` builds the replay (now `replay_composition.py`). Amended. D-037, D-039, D-040 added |
| `runtime-isolation-observability-deployment.md` | Processes, the kernel host, isolation, telemetry, units | No for telemetry: the module, its test and its keys are removed. Section marked superseded, ids kept. Missing: `at day`, `at up`, always-startable services, the work probe, the upgrade timer (D-034, D-035, D-038, D-047). Amended |
| `security-and-operator.md` | Principals, doors, the operation catalogue, disclosure | Mostly. Missing: `position_reconcile`, `at positions`, `REC-R01` to `REC-R09` (D-044), messaging (D-022, D-023, D-043). Row added, amended. `SEC-R02` is already corrected in the file |
| `sessions-authority-lifecycle.md` | Sessions, bindings, grants, recovery stages, routine checks | Yes after two rows: the grant action `position_reconcile` and the `SESSION_CLOSING` reason `loss_breach`. Check 8's D-042 sentence is present and true (`ROUTINE_CHECKS` is 1 to 9) |
| `strategies-and-cognition.md` | The strategy host, registry, cognition providers | Mostly. Wrong key name: `operations.telemetry.advisor_pause_warn_minutes` (now `operations.advisor_pause_warn_minutes`). Three cognition keys use an underscore in the code. Fixed or noted |

## Slice files

Every slice is built. Each now opens with a status line: the code and `docs/decisions.md` are the truth; the file is the record of the plan.

| Slice | What it planned | State against the code |
|---|---|---|
| 01 disarmed financial core | Contracts, ledger, simulation composition | Built; no drift found. Codes 13 of 13 |
| 02 ledger integrity | Hash chain, evidence reads | Built; no drift found. Codes 9 of 9 |
| 03 sessions, authority, recovery | Sessions, grants, recovery checks | Built; later: D-030, D-042 |
| 04 intent to admission | Planner and admission | Built; later: D-045 gates, D-047 cutoff |
| 05 dispatch | Dispatch, conflicts, scheduling | Built; no drift found |
| 06 protection and safety | Protection loop, basket, safety | Built; later: D-043, D-045, D-046, D-047. Its text still reads as if `basket_at_plan` were the running placement; the status line says otherwise |
| 07 observations, reconciliation | Observer, reconciliation | Built; later: D-044 |
| 08 market data | Market process, views | Built; later: D-041, D-045 |
| 09 strategies and cognition | Host, providers | Built; later: the pause-warning key, D-033, D-035 |
| 10 security and operator | Doors, CLI, API, MCP | Built; later: D-044, messaging |
| 11 packaging, release, supervision | Installer, units, supervisor, telemetry, backup | Built; telemetry then removed (6 dead paths pinned); later: D-034 to D-036, D-038, D-047 |
| 12 research | Replay, custody, promotion | Built; later: `replay_composition.py`, D-037 |
| 13 shadow and conversion | Shadow run, import | Built, then removed (D-015) |
| 14 initial cutover | Cutover from legacy | Steps 1 and 2 built, then removed (D-015); 1 dead line citation pinned |
| 15 fresh start | Install on a new server | Built; later: D-046, D-047 |
| 16 start at any time | Late starts, replay windows | Built; 3 dead line citations pinned |
| 17 AI twin of BuyerEdge | Model strategy | Steps 1 to 6 built; 1 dead line citation pinned |
| 18 server readiness | The server checklist | Built; later: D-040, D-046, D-047 |

## Not fixed tonight

1. **`RESIDUAL_RECORDED`** is in the ledger catalogue and in four design files, and is not in the code. Flagged in three amendments; the catalogue row stays. Someone should decide: delete the row as never built, or build it.
2. **The cutover half of the migration design and slices 13 and 14** describe code that D-015 removed. They are labelled history, not trimmed.
3. **SLICE-06 and SLICE-11 bodies** (about 4,500 lines together) still read in the present tense about `basket_at_plan` and telemetry. Only their top lines were corrected.
4. **The package README, the policy inventory, the owner questions and answers, the delivery plan, traceability and the test strategy** were not walked line by line. Known stale lines: the policy inventory's POL-032 owner column names `operations.telemetry`; the package README's glossary row "Exposure group" and Q-013's answer text describe `basket_at_plan` as the choice (D-046 changed it).
5. **The viewer app** (`components/`, `src/`, `data/` at the repository root; last changed 25 October 2026) shows the 24 October audit of the legacy code at `445eb116`, on a branch that was deleted. None of it describes what runs. Not rebuilt.
6. **The master README** (protected) was not touched. It mentions telemetry as a planned interface; a dated owner note there is the owner's call.
