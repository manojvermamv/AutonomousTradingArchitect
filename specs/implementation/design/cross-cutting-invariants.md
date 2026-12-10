# Cross-cutting invariants

> **Owner note — 25 November 2026 (status, checked against the source repository and the server):** built through its slices and running in analyze mode since 17 November 2026; the design text below is as accepted, with dated amendments where the build changed it. Changed since: `unknown_domain_settlement` is bound `accounting_only` (Q-006 revisited 14 November 2026), not `forbid`.

> **Owner amendment — 4 December 2026 (reality check against the code; record: [2026-12-04-reality-check](../consistency/2026-12-04-reality-check.md)):** In the policy-fields table, `protection.placement`'s bound value is now `stop_on_fill`, the shipped default (D-046, which changes the Q-013 answer; `basket_at_plan` stays an accepted value). Five `risk.` settings were added, all unbound (D-045). No invariant changed.

> **Owner amendment — 7 December 2026 (reality check against the code at agentic-desk 35c05a04 plus FX-R; record: [2026-12-07-reality-check](../consistency/2026-12-07-reality-check.md)):** No invariant changed. Three rows of the policy-fields table were corrected to the code: `reconciliation.unknown_domain_settlement` is bound `accounting_only` (Q-006 revisited, 14 November 2026, as the 25 November note says; the row still read `forbid`), and two key names (`protection.protective_independence`, `dispatch.deadline_ms_<verb>`). FX-S keeps REQ-XC-003 strict: a malformed limit (negative, not finite, a fraction for a whole number, or an unknown on/off word) is refused, never read as off or rounded down, and new entries stop until it is fixed (`settings/loader.py`; `contracts/decisions.py`; proof `tests/unit/test_limit_refusals.py`). The `at` command catalog (D-051) only describes and refuses; it grants nothing and adds no refusing field.

> **Amendment 10 December 2026 (checked against agentic-desk eaae6632):** No invariant changed since c1fb855. Found on this pass, true since 27 November 2026: REQ-XC-003's "no shipped default" and the register's "not a default" are superseded in part by D-032 (owner, 27 November 2026): values the owner approved ship as the defaults in `resources/defaults.yaml`, each line naming its source, among them the policy choices of Q-001, Q-003, Q-004, Q-005, Q-006, Q-008, Q-009, Q-010, Q-013 and Q-016 (proof `tests/unit/test_example_profile.py` `test_shipped_defaults_equal_the_owner_answers`). Still unbound and refusing where required, as D-032 lists: `accounts`, `account.max_worst_case_loss`, `strategies.registry`, timeouts and deadlines, `recovery.routine_advance_limit`, the market source settings, the promotion bars, secrets, paths and `backup.destination`. D-045's five `risk.*` keys ship `null`, which means off, not refused. D-053's simple mode changes no invariant here: the shared engine (REQ-XC-002) is the same in both modes.

* **Status:** proposed (package spec). It owns **no module** and creates no package. It states rules every spec and slice must keep.
* **Precedence:** master README, then ROADMAP, then this file.

## Requirement keys

| Key | Rule | Decision (anchor) |
|---|---|---|
| REQ-XC-001 | **Master wins.** The master README, then ROADMAP, then this package. A package/master disagreement becomes an X item; the package never repairs the master silently, and never mints decision IDs | `AGENTS.md:29`, `:72`; `README.md:436-444` |
| REQ-XC-002 | **Shared engine, separate instances.** Live, paper, replay and backtest run the same versioned intent, policy, planning, admission, reservation, lifecycle and protection code, each composition with its own clock, inputs, broker adapter and ledger. A simulated composition has no live adapter, authority socket, broker key or writable production store. OS restrictions supplement Python ports | `README.md:798-804`; diagram 1 note (`:566`) |
| REQ-XC-003 | **Open policy is a refusing parameter.** Every owner-controlled value that is not decided is a typed policy field with no shipped default. The loader refuses a composition that needs it and lacks it. Tests use values labelled `synthetic` and exercise every branch | `README.md:442`; brainstorm decision 6 ([concepts brief](../egm/package/concepts_brief.md)) |
| REQ-XC-004 | **Visible safety, traceable refusals.** Every safety check reports active, inert or damaged as a recorded state. Every refusal carries the command key, the decision or check ID, the policy version and the evidence heads it used | LD-03; AUD-03 (`README.md:756`) |
| REQ-XC-005 | **Legacy is evidence.** Legacy code, defaults, docstrings and tests are class C evidence and reuse candidates. They become a requirement only through a master decision or an approved policy row. Legacy tests are never the proof oracle, except for named retained behaviour | `README.md:15`, `:1155`; A08-F3 (`:1211`); [legacy-divergence](../legacy-divergence.md) |
| REQ-XC-006 | **Independent work stays independent.** Development, tests, research and simulation never wait for market close, unrelated broker evidence or production readiness. Only operations with real financial, authority, privileged-access, isolation or custody effects carry gates | `README.md:1284-1306`; POL-051 |
| REQ-XC-007 | **Outcome classes.** Every exported outcome is one of simulated, OpenAlgo analyzer, live acknowledged or live broker-reconciled, or is explicitly `unknown` or `conflicting` (ATA-06). The classes are never mixed in an economics claim | `README.md:802`; ATA-06 (`:458`) |
| REQ-XC-008 | **Exact internal versions.** Live internal contracts are exact-version within one release; only supported history, frozen bundles and external interfaces have converters | A02-F1 (`README.md:901`); Combined-F3 (`:1197`) |

## Shared-engine parity proof

Parity is checked by **behavioural invariants**, not identical call graphs (AUD-03, `README.md:756`). For the same recorded inputs, recorded review evidence and scripted broker responses, the production-style composition (with the simulated broker substituted) and the simulation composition must produce the same:

* review applications;
* non-dispatch decisions;
* plans or refusals;
* admissions and reservations;
* lifecycle transitions;
* protection states.

Only these may differ:

* outcome class;
* clock domain label;
* ledger identity.

Proof: PRF-XC-01, `tests/integration/test_shared_engine.py` (README §6 path). Break check: a composition-specific branch in any shared function fails it.

## Refusing-parameter pattern (REQ-XC-003)

```text
policy field:   risk.max_daily_loss_amount: Decimal | None   # no default
loader:         if composition.requires("loss_latch") and field is None:
                    refuse(PolicyUnbound("risk.max_daily_loss_amount", question="Q-002"))
tests:          @synthetic(value=Decimal("1000"))      # label shows in every report
```

This table is the **single register** of refusing fields. PRF-XC-03 is built from it, and a spec that adds a refusing field adds it here. Every field stays a configurable, refusing setting: the loader refuses a live composition that leaves it unbound, and nothing is hard-coded ([Q-015 answer](../decisions/owner-answers-2026-10-27.md)). The **first-release value** is what the first release binds in config; it is the owner's decision of 2026-10-27, not a default. "Measured" values are produced by the named task and approved by the owner when the release binding that carries them is authorized (TASK-S11-07).

| Field | Decided by | First-release value | Producing task | Spec |
|---|---|---|---|---|
| `risk.max_daily_loss_amount` | Q-002 | `"3600.00"` (BuyerEdge) | TASK-S06-04 | [protection-and-safety](protection-and-safety.md#daily-loss-latch-kernelsafetypy) |
| `safety.hold_automatic_actions` | Q-001 | `allowed` | TASK-S06-03 | [protection-and-safety](protection-and-safety.md#permission-matrix-kernelsafetypy) |
| `protection.protective_independence` (superseded: "`protective_independence`") | Q-004 | `same_group_only` | TASK-S05-03 | [protection-and-safety](protection-and-safety.md#conflict-relation-kernelsafetypy) |
| `coordinator.busy_applies_to` | Q-004 | `entries_only` | TASK-S05-06 | [dispatch](dispatch-and-coordination.md#policy-inputs) |
| `protection.placement` | Q-013, changed by D-046 | `stop_on_fill` (was `basket_at_plan` until 4 December 2026) | TASK-S06-01 | [protection-and-safety](protection-and-safety.md#policy-inputs) |
| `protection.stop_order_type` | Q-013 | `trigger_only` (SL-M) | TASK-S06-01 | [protection-and-safety](protection-and-safety.md#policy-inputs) |
| `reconciliation.unknown_domain_settlement` | Q-006, revisited 14 November 2026 | `accounting_only` (superseded: "`forbid`") | TASK-S07-04 | [execution-domain](execution-domain-and-observations.md#domain-attribution-and-combination) |
| `capacity.count_non_live_obligations` | Q-008 | `count` | TASK-S07-04 | [execution-domain](execution-domain-and-observations.md#policy-inputs) |
| `reconciliation.foreign_response` | Q-016 | `escalate` | TASK-S07-02 | [execution-domain](execution-domain-and-observations.md#policy-inputs) |
| `binding.revocation_effect` | Q-010 | `stop_entries` | TASK-S03-02 | [sessions](sessions-authority-lifecycle.md#policy-inputs) |
| `recovery.routine_advance` | Q-009 | `standing` (in the deployment configuration recorded with the release binding) | TASK-S03-04 | [sessions](sessions-authority-lifecycle.md#policy-inputs) |
| `recovery.routine_advance_limit` | Approved with the release binding | approved at TASK-S11-07 | TASK-S11-07 | [sessions](sessions-authority-lifecycle.md#policy-inputs) |
| `recovery.lease_secs`, `recovery.lease_renew_secs` | Measured (A09-F4) | measured | TASK-S11-07 | [sessions](sessions-authority-lifecycle.md#send-lease-kernelrecoverypy) |
| `market.view_age_stamp` | Q-003 | `bar_close` | TASK-S04-04 | [intent-to-admission](intent-to-admission.md#policy-inputs) |
| `dispatch.deadline_ms_<verb>` (`entry`, `cancel`, `modify`, `close`; superseded: "`dispatch.deadline_ms.<verb>`") | Q-011 | measured, then set per verb; cancel and close longer | TASK-S11-07, TASK-S05-08 | [dispatch](dispatch-and-coordination.md#policy-inputs) |
| `account.max_worst_case_loss` | Q-015 | per account, set in the account's config at deployment | TASK-S04-03 (legacy value as evidence) | [intent-to-admission](intent-to-admission.md#policy-inputs) |
| `money.rounding`, reservation amounts per entry | TASK-S04-03 characterization, then owner confirmation if it differs from legacy | after TASK-S04-03 | TASK-S04-03 | [ledger](ledger-and-atomic-transaction.md#policy-inputs) |
| `capacity.synthetic_amount` | Tests only; never bound in production | none in production | TASK-S01-12 | [SLICE-01](../plan/history/SLICE-01-disarmed-financial-core.md) |
| `adapter.http_timeout_ms`, `coordinator.max_pending_per_account` | Measured (A09-F4) | measured | TASK-S11-07 | [dispatch](dispatch-and-coordination.md#policy-inputs) |
| `observation.poll_interval_secs`, `observation.max_requests_per_minute`, `reconciliation.clock_skew_secs`, `reconciliation.working_escalation_secs` | Measured (A09-F4) | measured | TASK-S11-07 | [execution-domain](execution-domain-and-observations.md#policy-inputs) |
| `clock.jump_record_ms` | Measured; unbound turns recording off | measured | TASK-S11-07 | [sessions](sessions-authority-lifecycle.md#policy-inputs) |

## Proofs

| Proof | Class | Expected outcome | Break check |
|---|---|---|---|
| PRF-XC-01 | T `tests/integration/test_shared_engine.py` | Parity invariants above | A composition branch fails it |
| PRF-XC-02 | T `tests/contracts/test_capabilities.py` | A simulated composition cannot import or construct the live adapter, open the authority socket or read a broker key | Adding a live adapter to the simulation fails |
| PRF-XC-03 | T `tests/unit/test_policy_parameters.py` | Each refusing field refuses when unbound, and every synthetic value is reported as synthetic | A shipped default passes silently and fails the test |
| PRF-XC-04 | K (package checker) | Every package file states the precedence rule, and no package file mints a decision ID | — |
