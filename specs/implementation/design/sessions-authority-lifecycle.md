# Sessions, authority and recovery stages

> **Owner note — 25 November 2026 (status, checked against the source repository and the server):** built through its slices and running in analyze mode since 17 November 2026; the design text below is as accepted, with dated amendments where the build changed it. Changed since: D-007 (an abnormal stop ends the day; inline). PRF-SES-07 (cross-host fencing after the cutover) has no cutover (D-015); its live form is restore onto a new server (A2, at-ops `restore-backup.sh`), whose clean-host rehearsal is still open. **Owner amendment — 27 November 2026 (D-030, OA_NEW `docs/decisions.md`; released and signed that evening):** a binding may be a standing mandate. `contracts/identity.py`: `NO_EXPIRY = "9999-12-31"`; `is_mandate` is true for a binding that carries an `authority_digest` or whose `last_date` is more than 400 days after its `first_date` (an unreadable pair counts as a mandate). `BINDING_AUTHORIZED` carries an optional `authority_digest` (empty for a daily slip). Authorizing a mandate is refused `SES-R08` `mandate_requires_digest` (no digest) or `digest_mismatch` (not the kernel's current digest, `kernel/authority.py` `_digest_refusal`). At every open under a mandate, `Sessions` compares the binding's digest with the kernel's own (`kernel/lifecycle.py` `_mandate_problem`); a difference records `SESSION_OPEN_FAILED` with reason `mandate_stale`, and a digest that cannot be computed or a binding that cannot be found records `mandate_check_error`; both fail closed, once per scope and day. The digest is computed over a named key set of the effective settings (`settings/authority_digest.py`) and bound into the `RELEASE_BOUND` receipt (`bootstrap.py`). Restore never revives a mandate: after a restore `kernel.recovery` revokes every unrevoked mandate binding with reason `restore_unverified` (`authority._revoke_binding_unverified`, called from `kernel/recovery.py` `Recovery` after the grant continuity step (superseded: "called at `kernel/recovery.py:297`")). Signed on 27 November 2026 at 17:19 IST (ledger 3757 and 3759); the first live proof is Monday 30 November's open. Source of the full reasoning: D-030; not re-specified here.

> **Owner amendment — 4 December 2026 (reality check against the code; record: [2026-12-04-reality-check](../consistency/2026-12-04-reality-check.md)):** The grant actions and operations gained `position_reconcile` (D-044; human owner at the CLI only, kernel `OPERATING`). `SESSION_CLOSING` gained the reason `loss_breach` (D-045; `kernel/lifecycle.py` `CLOSING_REASONS`). Routine check 8 skips its count after a clean stop (D-042, in place below; checked against `kernel/recovery.py`, where `ROUTINE_CHECKS` is 1 to 9). The daily binding and grant are replaced by one standing mandate with a settings digest (D-030); the digest also covers `risk.` (D-045).

> **Owner amendment — 7 December 2026 (reality check against the code at agentic-desk 35c05a04 plus FX-R; record: [2026-12-07-reality-check](../consistency/2026-12-07-reality-check.md)):** No grant action, stage rule, session event or refusal code changed. `position_reconcile` may now name several broker orders; it is still one operation and one grant action, and its orders are recorded in one decision (D-044 addendum). The actions-per-stage table now lists `position_reconcile` as `OPERATING` only, as `kernel/authority.py` `ACTIONS_PER_STAGE` does. The routine-restart list gains check 9, which the code has had since SLICE-14 step 1 (`kernel/recovery.py` `ROUTINE_CHECKS`), so "eight checks" now reads "nine". `risk.on_loss_breach: close_positions` is refused, at the pre-flight check and at the start, when a bound policy leaves the session close to the broker (FX-S, `bootstrap.py` `_loss_breach_refusal`); so a `SESSION_CLOSING` with reason `loss_breach` is never recorded for a day whose bound policies leave the close to the broker. Special trading sessions stay manual (D-048): a procedure, with no change to the calendar port or the session rules here. The `at` command catalog (D-051) adds no operation and no grant: each owner row keeps its door, and an agent gets `owner_confirmation_required` (see [security-and-operator](security-and-operator.md)).

> **Amendment 9 December 2026 (checked against agentic-desk c1fb855; record: [2026-12-09-reality-check](../consistency/2026-12-09-reality-check.md)):** D-053 (owner, 8 December 2026) adds two install modes. **Hardened** is the default (`install.mode` unset or `hardened`; `resources/defaults.yaml`) and is what this file describes, unchanged. **Simple** is opt-in, set in the profile file only (`platform/home.py` `install_mode`), one user and one home folder (`AT_HOME`), and is analyze and replay only. (1) In simple mode only, `Sessions` has a `mode_gate` (`kernel/lifecycle.py` `_mode_problem`, composed by `bootstrap.py` `simple_mode_gate`): while OpenAlgo says live, or cannot say, no session opens; it records `SESSION_OPEN_FAILED` with reason `simple_mode_live` or `simple_mode_unknown` (an error counts as unknown), once per scope and date, and adds one plain alert (`SIMPLE_MODE_LIVE_ALERT`). The event table below lists neither reason (nor D-030's mandate reasons, in the 27 November amendment above). Hardened composes no gate and never reads OpenAlgo's mode. (2) Lease store: hardened production takes `s3:` only, any S3-compatible store with conditional PUTs (R2 is the deployment's choice; `adapters/lease_store.py` `ObjectStoreLeaseStore`). In simple mode `recovery.lease_store` may be `dir:<absolute path>` (`bootstrap.py` `lease_store_for`, `DirectoryLeaseStore`): it keeps two kernels on one machine apart and protects nothing across machines; a `dir:` under hardened production is refused. (3) Review 9 December 2026 (MON-3), both modes: the kernel's local lease deadline (`confirmed_until`) starts from a monotonic reading taken before the store's clock is read and ends 1 s earlier (`kernel/recovery.py` `LEASE_CLOCK_MARGIN_NS`), because the store's clock is an HTTP `Date` in whole seconds; the kernel stops sending earlier, never later. (4) An `owner-cli` request may carry the identity `token:<name>`, produced only by a token-mode (simple) operator (`contracts/identity.py` `OperatorRequest`).

* **Status:** proposed (package spec), revised after EGM stages 5–7 ([review](../egm/sessions-authority-lifecycle/review.md)). Implements accepted master decisions; adds no new ones.
* **Precedence:** master README, then ROADMAP, then this file. A disagreement is an X item in [master-contradictions](../consistency/master-contradictions.md), never an edit here.
* **Specified here (exclusive), and where:**

  | Module | Section |
  |---|---|
  | `contracts/identity.py` | [Identity contract](#identity-contract-contractsidentitypy) |
  | `kernel/authority.py` | [Grants and the authority check](#grants-and-the-authority-check-kernelauthoritypy) |
  | `kernel/lifecycle.py` (session part) | [Bindings and sessions](#bindings-and-sessions-kernellifecyclepy-session-part) |
  | `contracts/clock.py`, `adapters/clocks.py` | [Clock contract](#clock-contract-contractsclockpy-adaptersclockspy) |
  | `kernel/recovery.py` | [Recovery stages](#recovery-stages-kernelrecoverypy) |

* **Contributors:** `interfaces/authorization.py` authenticates human and service principals and carries grant requests ([security-and-operator](security-and-operator.md)). `operations/backup.py` and `restore.py` supply recovery-set evidence and anchored heads ([migration-recovery-rollback-continuity](migration-recovery-rollback-continuity.md)).
* **Commits through:** the atomic transaction in [ledger-and-atomic-transaction](ledger-and-atomic-transaction.md); epoch activation through `LedgerWriter.activate_epoch()` in the same spec.
* **Master anchors:** ATA-05 (`README.md:450`); Combined-F1 (`:786`); A04-F1/F2 (`:792-794`); A06-F1 and Combined-F4 (`:863`, `:359-366`); A07-F4 (`:891`); A02-F3 (`:905`); Combined-F6 (`:909`); A03-F5 (`:924`); D13 (`:758`); AUD-01 (`:754`); Financial session row (`:730`).
* **Terms:** see the [package glossary](../README.md#terms-used-across-the-specs). The kill switch (POL-002), hold (POL-003), daily-loss latch (POL-004) and AI-management pause (POL-027) are rows of the [policy inventory](../02-policy-inventory.md). **D04** is the ledger's comparison of index tables with event-derived state. A **standing binding** is a `BINDING_AUTHORIZED` record; a **policy binding** is the bound policy document it names; the **release binding** is the ledger's record of the installed bundle. Legacy paths are at `OA@445eb116`; LD-nn rows are in [legacy-divergence](../legacy-divergence.md).

## Overview

Before the kernel acts, it must know four things:

1. **Who is acting, and what they may do.** Grants, recorded in the ledger and checked by `kernel.authority` (A06-F1).
2. **Whether this process is the one writer, and whether the old owner is excluded.** The writer lock and the active epoch prove local exclusivity; fence evidence proves the old owner cannot send (A04-F2).
3. **Which financial session a new entry belongs to.** A canonical, scoped session whose transitions `kernel.lifecycle` records (ATA-05).
4. **What time it is, in which clock domain** (Combined-F1).

Recovery stages separate "the process is running" from "the process may send" (A04-F1).

## The problem

In the legacy system these facts are implicit:

* A "session" is whatever the systemd start, the driver's calendar check and the IST date say. The daily-loss latch is keyed by IST trading date (LD-04).
* A restart re-creates in-memory state.
* Wall-clock readings and bar stamps are mixed.

The master accepted scoped financial sessions owned by the kernel (ATA-05), explicit clock domains (Combined-F1) and staged recovery (A04-F1).

## Goals

1. Every financial action is checked against a current grant at admission, and the admitted grant is checked again at dispatch (A06-F1 with D13).
2. Exactly one process writes a given ledger on its host, proved by the lock and the epoch; a replacement on another host sends only after fence evidence (A04-F2).
3. New entries are scoped to one canonical financial session. A restart never invents a new session. After the open it ends the day (`SESSION_CLOSING` `restarted`, D-007) (ATA-05).
4. Protective and owner actions on existing exposure never depend on a session being open. Their own rules decide them (AUD-01, `README.md:754`, `:773`).
5. Timed rules use declared clock domains. Deadlines survive restart without reset or extension (Combined-F1).

## Non-goals

* First-release accounts or strategies (decided: BuyerEdge on the current account, [Q-005 answer](../decisions/owner-answers-2026-10-27.md); its composition is written with SLICE-11).
* New emergency permissions or kill/latch matrix changes ([protection-and-safety](protection-and-safety.md)).
* Changing the decided routine-restart rule or the revocation effect ([Q-009, Q-010 answers](../decisions/owner-answers-2026-10-27.md)); RTO values (`README.md:333`).
* Cross-host fencing mechanisms themselves (operational; F9, `README.md:203`). This spec only requires their evidence.

## Requirement keys

| Key | Label | Decision (anchor) | Proof |
|---|---|---|---|
| REQ-SES-001 | Grants are checked for actor, action, account, validity, revocation and delegation at admission; the admitted grant is rechecked at dispatch | A06-F1 (`README.md:863`); D13 (`:758`) | PRF-SES-01, -02 |
| REQ-SES-002 | One active epoch per ledger. The writer lock and active-epoch check prove local exclusivity (`LED-R07`, `LED-R03`) | A04-F2 (`README.md:794`); F9 (`:203`) | PRF-SES-05 |
| REQ-SES-003 | Canonical scoped financial session: identity, scope, calendar version, bindings and transition evidence | ATA-05 (`README.md:450`); Financial session row (`:730`) | PRF-SES-03 |
| REQ-SES-004 | A restart is not a new session. Session-keyed state never carries into another session, and a binding recorded during a session applies only from the next opening | ATA-05 (`README.md:450`) | PRF-SES-03 |
| REQ-SES-005 | Session-scoped safety state (daily-loss latch, AI-management pause) is keyed by the canonical session | POL-004, POL-027; LD-04 | PRF-SES-08 |
| REQ-SES-006 | Clock contract: persisted times carry their domain and uncertainty; waits use a monotonic domain in process; deadlines persist origin and budget and are never extended; replay uses recorded clock advances | Combined-F1 (`README.md:786`) | PRF-SES-04 |
| REQ-SES-007 | Calendar and clock evidence trigger session transitions but grant no authority; the standing binding does | ATA-05 (`README.md:450`); `README.md:829` | PRF-SES-09 |
| REQ-SES-008 | Recovery stages: inspection, then exclusive recovery writing (never dispatches), then authorized operation; no blanket automatic activation | A04-F1 (`README.md:792`); A04-F2 (`:794`) | PRF-SES-05 |
| REQ-SES-009 | Proving old-owner exclusion is separate from resolving effects the old owner started; without that proof the replacement has no send authority | A04-F2 (`README.md:794`) | PRF-SES-10, PRF-SES-07 |
| REQ-SES-010 | After a restore, authorization is verified against its authoritative source, or the affected restored authorization is invalidated | Combined-F4 (`README.md:863`, `:365`) | PRF-SES-06 |
| REQ-SES-011 | A candidate or policy binding becomes effective only at a validated session opening | A07-F4 (`README.md:891`); A02-F3 (`:905`) | PRF-SES-09 |

## Critical user journeys

All times are IST (`Asia/Kolkata`). The NSE F&O calendar in the examples opens at 09:15 and closes at 15:30 (examples only; the live close is the recorded OpenAlgo session, 15:40 for NFO, D-005).

### CUJ-SES-1: Mid-session restart

> **Owner amendment, 18 November 2026 (D-007, source `17d6353`).** A restart mid-session now ends that day: at its
> first tick the kernel records `SESSION_CLOSING{session_id, reason: restarted, at}` (also in `RECOVERY_WRITING`) for an
> `OPEN` session opened by an earlier process epoch. From then entries are refused `SES-R07`; under
> `protection.session_close: square_off` protection squares off as at its square-off time; the session stays `OPEN` to
> its recorded close. A graceful stop records `kernel_stopped` and squares off within 40 s; the kernel's own book reads
> failing 120 s record `broker_unreachable`. The text below is the original design.

* **Given:**
  * session `S` for scope `(acct-1, NSE-FO)` on 2026-11-02 is `OPEN`;
  * the daily-loss latch for strategy `X` in `S` is tripped;
  * one command is `UNCERTAIN`.
* **When** the kernel restarts at 11:20 on the same date, on the same host.
* **Then:**
  * the process starts in `INSPECTING` and activates its epoch into `RECOVERY_WRITING`. This is a routine same-host restart, so once the previous epoch's send lease has expired (a crash) and the other routine checks hold, it advances to `OPERATING` under the standing authorization (`recovery.routine_advance: standing`, [Q-009 answer](../decisions/owner-answers-2026-10-27.md)); otherwise it waits for a human `RECOVERY_ADVANCED` (A04-F2);
  * while it waits, nothing is sent; broker-held stops remain the protection (A03-F5);
  * after the advance, the kernel continues in `S`; the latch stays tripped; the command stays `UNCERTAIN`; no session event is written (PRF-SES-03).

### CUJ-SES-2: Kernel down over the session close

* **Given** `S` (2026-11-02) is `OPEN`, and the kernel stops at 15:00. It returns at 09:05 on 2026-11-03, the next trading date.
* **When** recovery reaches its session step in `RECOVERY_WRITING`.
* **Then** lifecycle records `SESSION_CLOSED` for `S` with reason `closed_in_recovery` and `closed_at` set to the `close_time` recorded when `S` opened. `S`'s latch and pauses are keyed by `S`, so the next session never sees them (I-S2); outstanding obligations and their protection carry over unchanged (Combined-F6). The session for 2026-11-03 opens only in `OPERATING`, at or after 09:15 (PRF-SES-03).

### CUJ-SES-3: Grant revoked between admission and dispatch

* **Given** an admitted command whose admission recorded grant `G`.
* **When** `GRANT_REVOKED` for `G` commits before the dispatch claim.
* **Then** the dispatch recheck of `G` returns `SES-R03` (`grant_revoked`), even if another grant would cover the action; the coordinator records `DISPATCH_REFUSED`, and the reservation is released (PRF-SES-01).

### CUJ-SES-4: Protective close after the session closed

* **Given** `S` is `CLOSED` and a position carried from `S` is open.
* **When** an authenticated owner closes it.
* **Then** admission does not require an open session for a close. The safety matrix and the grant decide (POL-002 still applies under kill) (PRF-SES-03).

### CUJ-SES-5: Restore on a new host

* **Given** the ledger is restored from backup onto a new host after the old host failed.
* **When** recovery reaches `RECOVERY_WRITING`.
* **Then** the restore path activated this epoch with a restore marker and recorded `RECOVERY_GAP` for the lost interval; `RECOVERY_ADVANCED` is refused until `OLD_HOST_FENCED` is recorded in this epoch after that gap (PRF-SES-10).

## Technical plan

### Identity contract (`contracts/identity.py`)

| Type | Fields | Rule |
|---|---|---|
| `AccountId` | `broker`, `account` | Preserved from legacy configuration until authority scope is confirmed (`README.md:724`) |
| `SessionScope` | `account_id`, `calendar_id` (exchange-segment calendar) | ATA-05 scopes sessions by "market/account/policy contracts" (`README.md:450`); this package reads the policy contract as bound to the session at open rather than as a key field ([X-005](../consistency/master-contradictions.md#x-005)) |
| `FinancialSessionId` | `scope`, `trading_date` (`YYYY-MM-DD` in the calendar's timezone) | One session per scope per trading date. Wire and digest form follows the ledger's array rule: `[[[broker, account], calendar_id], trading_date]`; the `session` table key is the derived string `"<broker>:<account>:<calendar_id>:<trading_date>"` |
| `PolicyBindingId` | SHA-256 of the normalized policy document ([configuration spec](configuration-artifacts-release.md)) | Never changes once recorded |
| `CandidateId` | SHA-256 of the normalized candidate manifest. For a retained, hand-written strategy the manifest is `{"strategy": <name>, "strategy_version": <version>, "code_digest": <SHA-256 of the strategy package's files, sorted by path, LF-normalized>}`, defined here so SLICE-03, SLICE-04 and SLICE-14 do not depend on research; the [research spec](research-rl-custody-promotion.md) extends it for trained candidates (SLICE-12) | Never changes once recorded |
| `CommandKey` | Caller-supplied string | REQ-LED-004 |
| `EpochId` | Non-empty string chosen at writer open | One active per ledger |
| `Principal` | `value`; `kind`: `human`, `service` or `kernel` | Never taken from a payload claim (`README.md:863`). SLICE-01 builds `human` and `kernel`; SLICE-03 adds `service` |
| `Grant` | `grant_id`, `principal`, `actions`, `accounts`, `valid_from`, `valid_until`, `parent_grant_id`, `delegation_limit` | Shared by `interfaces.authorization` and `kernel.authority` (A06-F1). Immutable: narrowing is a revoke plus a new grant |

**Grant actions**, grouped:

* trading: `entry`, `cancel`, `modify`, `close`;
* safety controls: `kill_engage`, `kill_release`, `hold_engage`, `hold_release`, `latch_unlock`, `pause_clear`. `kill_release`, `latch_unlock`, `pause_clear`, and the cancel and close permitted under kill, may be held by the owner **and** by delegated human principals holding the named grant ([Q-014 answer](../decisions/owner-answers-2026-10-27.md); it supersedes the "authenticated owner" wording of POL-002 and POL-004). Kernel and service principals never hold them;
* administration: `binding_authorize`, `grant_admin`, `recovery_advance`, `attempt_resolve`, `position_reconcile` (D-044, 4 December 2026);
* research (SLICE-12 step 6): `promotion_record` (the day's promotion receipt), `promotion_approve` (the research service's automatic approval, accepted only where the owner switched the candidate's family to `automatic_when_bar_passes` and the record is on the real broker track) and `custody_witness` (the research custody chain's witness). A service principal may hold these three besides the trading actions. The operator operations gain `promotion_record`, `promotion_verify` and `promotion_mode_set`.

`attempt_resolve` lets a human principal resolve a timed-out entry place that has no broker ID and no verified client tag, by a recorded action naming the broker order or attesting that none exists ([Q-007 answer](../decisions/owner-answers-2026-10-27.md); [execution-domain spec](execution-domain-and-observations.md#reconciliation-kernelreconciliationpy)). It is used only if TASK-S07-05 finds that no place field round-trips as a tag.

The **bound accounts** are the accounts in the scopes of unrevoked standing bindings. For `recovery_advance`, which acts on the whole ledger, the grant's `accounts` must include every bound account; `authority.check` is called with each in turn.

**Principals:**

| Kind | Who | Authenticated by | Grants |
|---|---|---|---|
| `human` | The owner and delegated operators | `interfaces.authorization` | Recorded grants |
| `service` | Strategy workers and other processes outside the kernel | `interfaces.authorization` over the local authenticated channel (`adapters/unix_channel.py`) | Recorded grants, issued by a human with `grant_admin`; a strategy worker typically holds `entry` for its bound accounts |
| `kernel` | `kernel:protection`, `kernel:recovery`, `kernel:lifecycle`, `kernel:safety` | In process, by construction | Built-in, defined in code, covering every bound account, never expiring or revocable; only the safety matrix limits them. `kernel:protection`: `cancel`, `modify`, `close`. `kernel:recovery`: `hold_engage`; the routine advance under `recovery.routine_advance: standing`, with the send-lease operations (built-in capabilities, not grant actions); never `hold_release` (TASK-S06-03: legacy's recovery path never releases a hold, SLICE-06 step 4); and revocation with reason `restore_unverified` only (below), exempt from `grant_admin`. `kernel:lifecycle`: none (its session events are not action requests). `kernel:safety`: none (it records the latch and `SAFETY_CHECK_STATE`, SLICE-06 step 4) |

### Grants and the authority check (`kernel/authority.py`)

* **Source.** Grants are ledger events. `kernel.authority` records `GRANT_ISSUED` and `GRANT_REVOKED`, folded into the `grant` index table (`grant_id` PK, the `Grant` fields, `revoked_sequence`).
* **Administration.** Only a principal holding `grant_admin` issues or revokes grants; the one exception is `kernel:recovery`'s `restore_unverified` revocation. A delegated grant may be issued only by the holder of its parent, within the parent's actions, accounts, validity window and `delegation_limit`. The issuer of a grant, or the owner, may revoke it.
* **Owner root.** The owner's root grant comes from the owner credential path in `interfaces.authorization` ([security-and-operator](security-and-operator.md)), not from another grant. The same path re-establishes grants after a restore (REQ-SES-010).
* **Revocation** takes effect at the ledger sequence of `GRANT_REVOKED`, not at a wall time. Revoking or expiring a grant invalidates every grant delegated from it.
* **Expiry** is judged against the clock contract's ratchet: a grant is in its window while `valid_from ≤ effective_now < valid_until`. A backward wall jump therefore never revives an expired grant; a forward jump can only expire one early, which refuses and never permits.

```text
authority.check(verb, principal, account) -> Allowed(grant_id) | Refusal          # at admission
authority.recheck(grant_id, verb, account)  -> Allowed | Refusal                    # at dispatch
authority.validate_binding(scope, trading_date) -> BindingRef(binding_id, policy_binding_id, candidate_ids) | Refusal
```

`Refusal` is the ledger's `Refusal` type.

**`check` at admission.**

1. `SES-R01` (`unauthenticated_actor`) if the principal was not authenticated by its path in the principals table.
2. `SES-R09` (`recovery_stage`) if the current stage forbids the verb ([stage table](#actions-per-stage)).
3. Collect the principal's grants whose actions include the verb and whose accounts include the account. None: `SES-R02` (`grant_scope`).
4. A grant **passes** when it is not revoked, is in its window, and every ancestor also passes and contains it. If at least one passes, return `Allowed` for the passing grant with the lowest `grant_id`.
5. If none passes, test each collected grant's conditions in the order revoked, window, delegation, and return the code of the grant that got furthest: `SES-R03` (`grant_revoked`), `SES-R04` (`grant_expired`) or `SES-R05` (`delegation_exceeded`).

**`recheck` at dispatch** re-validates exactly the admitted grant: `SES-R03` if it was revoked, `SES-R04` if its window has closed, and `SES-R05` if an ancestor no longer passes. Grants are immutable, so a narrowed grant is a revoked one. Another covering grant never substitutes for it.

Revocation affects only queued, unattempted work. It never retracts an effect already started or erases reconciliation duties (`README.md:863`).

### Bindings and sessions (`kernel/lifecycle.py`, session part)

#### Standing bindings

An actor holding `binding_authorize` records `BINDING_AUTHORIZED`: scope, policy binding ID, candidate IDs, an inclusive range of trading dates, and (SLICE-12 step 6) two mappings keyed by exactly the candidate IDs: `requires_promotion` (`{candidate_id: bool}`) and `families` (`{candidate_id: family}`, a promotion family or `""`). The authorizer writes them from the registry row (a `model` decision method with `plan` or `trade` authority needs promotion, legacy `host_lifecycle.py:220-226`) and the candidate bundle's family; the kernel trusts them, never a value inside a promotion record. A binding built without them carries `{}` for both, and a `BINDING_AUTHORIZED` recorded before SLICE-12 has neither key: both read as every candidate `false` and `""` (**Deviation**: no model-driven candidate can have been bound before SLICE-12). The `standing_binding` and `session` rows store them in `TEXT NOT NULL DEFAULT '{}'` columns (migration 9); a `NULL`, empty or unparsable value reads as `false` / `""`. `validate_binding` returns them in `BindingRef`, and `SESSION_OPENED` copies them. It is recorded once per binding change, not daily, and ended by `BINDING_REVOKED`. For a scope and date, the binding that applies is the **latest** unrevoked `BINDING_AUTHORIZED` whose range covers the date (index table `standing_binding`, keyed by `binding_id`, with scope, range and `revoked_sequence`).

* A session's binding is fixed when `SESSION_OPENED` is recorded, so a standing binding recorded while a session is open applies from the next `SESSION_OPENED` (REQ-SES-011).
* **The session's binding is the only source** that consumers use. Admission checks that the intent's candidate is in the session's `candidate_ids` and that the application's policy version is the session's `policy_binding_id` ([intent spec](intent-to-admission.md#admission-kerneladmissionpy)); dispatch compares against the same.
* What `BINDING_REVOKED` does to an open session is an owner choice (A07-F4 leaves revocation consequences to the owner, `README.md:891`): the refusing parameter `binding.revocation_effect`. The first release binds `stop_entries` ([Q-010 answer](../decisions/owner-answers-2026-10-27.md)): new entries in that session are refused from the revocation's ledger sequence (admission check A3 and dispatch row 4 read the revocation), and open positions keep their protection.
* The release binding (which installed bundle runs) is separate; both are checked, and neither implies the other.

#### Calendar port

```text
Calendar.trading_day(calendar_id, date) -> TradingDay(open_time, close_time, version) | Holiday | Unavailable
```

Times are exchange-domain timestamps in the calendar's timezone (IST for NSE), converted to UTC for storage.

#### Session transitions

| From | Event | To | When | Validated by |
|---|---|---|---|---|
| — | `SESSION_OPENED` | `OPEN` | In `OPERATING`: the clock is at or after the trading day's `open_time` and before its `close_time`, and no session exists for the scope and date. A late start opens late | `validate_binding`; carried-obligation continuity when the binding differs from the scope's previous session's (below) |
| `OPEN` | `SESSION_CLOSED` | `CLOSED` | The clock reaches the `close_time` recorded at open: reason `calendar_close` when the kernel was `OPERATING` at that time, else `closed_in_recovery` | State guard: only from `OPEN` |
| — | `SESSION_OPEN_FAILED` | (none) | The calendar is unavailable, the date is a holiday inside a standing binding's range, `validate_binding` refuses, or the continuity check fails; recorded once per scope, date and reason | — |

* **Evaluation.** `kernel.lifecycle` evaluates sessions on every kernel tick: closes in `RECOVERY_WRITING` (only after recovery steps 1–3 below; step 4 is its first run) and `OPERATING`, opens only in `OPERATING`. In one evaluation it closes before it opens. While a date in a binding's range has no session and no holiday answer, each tick retries the calendar; the tick is the kernel's existing loop interval, not a new threshold.
* Because the close time is recorded at open, closing never needs the calendar again.
* **Clock for boundaries.** Closes are judged on the ratchet `effective_now`, so a backward jump never keeps a session open; a forward jump can only close it early, which refuses entries and never permits. Opens are judged on wall now, as legacy does; there is no clock-health wait (Combined-F1, `README.md:786`: no new clock-health financial gate).
* **Continuity hook** (Combined-F6, `README.md:909`). When the new session's `binding_id` differs from the scope's previous session's, lifecycle first checks that every carried protected leg can still run its recorded ladder and policy versions ([protection spec](protection-and-safety.md), PRF-PRT-12; REQ-MIG-008). If not, it records `SESSION_OPEN_FAILED` with reason `continuity`. `bootstrap` composes it with `protection.carried_runnable` (SLICE-06 step 5).

#### Event catalogue

| Event | Decided by | Payload | Index effect |
|---|---|---|---|
| `BINDING_AUTHORIZED` | `kernel.authority` | `binding_id`, `scope`, `policy_binding_id`, `candidate_ids`, `first_date`, `last_date`, `requires_promotion`, `families`, `principal` (the two mappings since SLICE-12 step 6; an earlier event folds as `{}`) | `standing_binding` |
| `BINDING_REVOKED` | `kernel.authority` | `binding_id`, `principal`, `reason` | `standing_binding` |
| `GRANT_ISSUED` / `GRANT_REVOKED` | `kernel.authority` (a revocation with reason `restore_unverified` has principal `kernel:recovery`) | the `Grant` fields / `grant_id`, `principal`, `reason` | `grant` |
| `SESSION_OPENED` | `kernel.lifecycle` | `session_id`, `scope`, `trading_date`, `calendar_version`, `open_time`, `close_time`, `opened_at`, `binding_id`, `policy_binding_id`, `candidate_ids`, `requires_promotion`, `families` (the binding's, as written; an earlier event folds as `{}`) | `session` |
| `PROMOTION_RECORDED` | `kernel.authority.promotion_record` (the owner, or a service holding `promotion_record`, in `OPERATING`) | `binding_id`, `candidate_id`, `family`, `trading_date`, `record_digest`, `evidence_track`, `reviewer`, `recorder` (the caller) | `promotion_record` |
| `PROMOTION_VERIFIED` | `kernel.authority.promotion_verify` (the owner over the owner credential; or the research service holding `promotion_approve`, only on the real broker track in a family in `automatic_when_bar_passes`) | `approval_id`, `binding_id`, `candidate_id`, `family` (the binding's), `record_digest`, `approver` (the caller), `approval_path` (`owner`, `automatic`), `reason` | `promotion_approval` (one per binding and candidate) |
| `PROMOTION_MODE_SET` | `kernel.authority.set_promotion_mode` (the owner only) | `family`, `from`, `to`, `principal`, `reason` | `promotion_mode` |
| `CUSTODY_WITNESSED` | `kernel.authority.custody_witness` (a service holding `custody_witness`) | `authority_id`, `sequence`, `event_hash`, `kind` | `custody_witness` |
| `SESSION_CLOSED` | `kernel.lifecycle` | `session_id`, `reason`, `closed_at` | `session` |
| `SESSION_CLOSING` | `kernel.lifecycle`, or the kernel host's stop (D-007, 2026-11-18) | `session_id`, `reason` (`broker_unreachable`, `kernel_stopped`, `restarted`, `loss_breach` (D-045)), `at` | none (read from the events; the session stays `OPEN`) |
| `SESSION_OPEN_FAILED` | `kernel.lifecycle` | `scope`, `trading_date`, `reason` (`calendar_unavailable`, `holiday`, `SES-R08`, `continuity`) | none |
| `RECOVERY_STAGE` | `kernel.recovery` | `from`, `to` (`OPERATING`, or `null` for a declined routine advance; `INSPECTING → RECOVERY_WRITING` is recorded by `EPOCH_ACTIVATED`), `principal`, `basis` (`human` or `routine_standing`), `release_binding_digest` (the `RELEASE_BOUND` receipt digest for a routine advance; `null` otherwise), `declined` (the failed routine check numbers, for `to` `null`), `unverified` (items for the human who advances), `leases` (accounts whose send lease was taken) | none |
| `RECOVERY_GAP` | `kernel.recovery`, from the restore path | `last_restored_sequence`, `lost_from`, `lost_to` (legacy `OA/src/tier1/events.py:86`) | none |
| `OLD_HOST_FENCED` | `kernel.recovery`, through `recovery.record_fence` by a human principal holding `recovery_advance`, in `RECOVERY_WRITING` | the `FenceEvidence` fields ([operator entry points](#operator-entry-points-kernelrecoverypy); legacy `recovery.py@445eb116:808-851`) | none |
| `CLOCK_QUALITY` | `kernel.recovery` (clock adapter) | `kind` (`backward_jump`, `forward_jump`), `wall_delta_ms`, `monotonic_delta_ms`, `detected_at` | none |

`RECOVERY_ADVANCED` is the `RECOVERY_STAGE` record whose `to` is `OPERATING`.

**`session` index table:** `session_id` (PK), `account`, `calendar_id`, `trading_date`, `state`, `binding_id`, `policy_binding_id`, `candidate_ids`, `close_time`, `opened_sequence`, `closed_sequence`, and since migration 9 `requires_promotion` and `families`. A partial unique index on (`account`, `calendar_id`) where `state = 'OPEN'` enforces I-S1. Exact DDL is written in the SLICE-03 slice file when that slice starts.

#### What a session close does and does not change

`SESSION_CLOSED` records only the transition. Session-keyed state (the daily-loss latch, POL-004; AI-management pauses, POL-027, whose `expires_at` is already bounded by the session end) is keyed by `FinancialSessionId`, so another session never reads it (I-S2). Nothing else is reset:

| State | At session close | Rule |
|---|---|---|
| Kill switch | Unchanged | POL-002 (no session expiry) |
| Holds | Unchanged | POL-003; automatic protection continues under a recovery hold ([Q-001 answer](../decisions/owner-answers-2026-10-27.md)) |
| Uncertain commands, open positions, protection | Carried unchanged | REQ-SES-004; Combined-F6 |
| Admitted entries not yet claimed | Refused at dispatch (revalidation row 4 of the [dispatch spec](dispatch-and-coordination.md#revalidation-at-dispatch), `SES-R07`) when they next become eligible, or at their deadline; the coordinator releases their reservations then | REQ-DSP-001 |
| A binding recorded during the session | Applies from the next `SESSION_OPENED` | REQ-SES-011 |

Session-close **exits** (square-off) belong to `kernel.protection`, which runs them while the session is still `OPEN` (POL-010).

#### Which session an entry belongs to

* The request names the session and the **kernel confirms** it: admission check A3 requires it to be the `OPEN` session for the account and the calendar of the intent's underlying, and no `SESSION_CLOSING` for that session (D-007).
* Admission check A3 tests the request's `session_id` before planning ([intent spec](intent-to-admission.md#admission-kerneladmissionpy)); check B6 confirms after planning that all plan legs belong to that session's calendar. A plan whose legs span two calendars is refused there (`ADM-R10`).
* Only new entries need an `OPEN` session, and no `SESSION_CLOSING` for that session (D-007) (`SES-R07` at admission check A3 and at dispatch). Cancel, modify, close, owner actions, protection and reconciliation follow their own safety, grant and conflict rules.

#### Invariants

* **I-S1:** at most one `OPEN` session per scope.
* **I-S2:** every session-scoped safety record (latch, pause) names a `FinancialSessionId`, and no session reads another session's.
* **I-S3:** no `SESSION_OPENED` without a standing binding that, at that sequence, covers the scope and date and is unrevoked.

Opening sessions automatically from a standing binding preserves the legacy behaviour: the desk starts each trading date from the calendar (production session calendar row, `README.md:1268`). This is a daily session transition, not financial activation after recovery.

### Clock contract (`contracts/clock.py`, `adapters/clocks.py`)

```text
Timestamp(utc_iso, domain: wall | exchange | recorded, uncertainty_ms: int | None)
Elapsed(monotonic_ns)                       # per-process origin; never persisted as a time of day
Deadline(origin: Timestamp (wall or recorded domain), budget_ms: int, started: Elapsed)
Clock.now() -> Timestamp ; Clock.elapsed() -> Elapsed
LiveClock     # now(): wall domain; elapsed(): time.monotonic_ns()
RecordedClock # now() and elapsed() advance only by recorded (Timestamp, Elapsed) steps; a test's advance(ms) appends one
```

* `utc_iso` is RFC 3339 UTC with microseconds and `Z`. `uncertainty_ms` comes from the host's time-sync status when available; `None` means unknown. Exchange time comes from market data (bar stamps) and is never produced by `LiveClock`.
* **Deadlines in process** are judged on the monotonic clock: expired when `elapsed() − started ≥ budget`. A wall jump, in either direction, does not move them.
* **Deadlines after a restart** (the monotonic origin is gone): elapsed so far = `max(wall now, latest wall time recorded in the ledger) − origin`, with `origin` in the wall domain. This never extends a deadline; a forward jump across a restart can only expire one early, which refuses and never permits.
* **The ratchet** `effective_now = max(wall now, latest wall-domain event_time recorded in the ledger)` is used for grant windows and after restarts only, never for in-process deadlines.
* **Jumps.** On every kernel tick the clock adapter compares the wall delta with the monotonic delta since the previous tick. A difference above `clock.jump_record_ms` records `CLOCK_QUALITY`. It is a measured value with no shipped default; it records and gates nothing (`README.md:786`: no clock-health money gate). If unbound, the adapter records no jumps; nothing else changes.
* Ordering uses ledger sequence and causal IDs, never wall time alone.

### Recovery stages (`kernel/recovery.py`)

Every process start begins at `INSPECTING`. The stage is held in memory; entering `RECOVERY_WRITING` is recorded by `EPOCH_ACTIVATED` and the advance by `RECOVERY_STAGE`. A running kernel never re-enters an earlier stage: a detected external write or a failed commit makes it exit, and the restart begins at `INSPECTING`.

| Stage | Purpose | Leaves by |
|---|---|---|
| `INSPECTING` | Read storage, chain, index tables, release compatibility, evidence and the anchored head | Epoch activation |
| `RECOVERY_WRITING` | Make the ledger consistent and record what happened while down; no dispatch | `RECOVERY_ADVANCED`, by a human, or by `kernel:recovery` for a routine restart |
| `OPERATING` | Normal admission and dispatch; the coordinator runs only here | Process exit |

* **`INSPECTING` → `RECOVERY_WRITING`.** `kernel.recovery` calls `LedgerWriter.activate_epoch()`: one transaction that retires the previous epoch and activates this one (legacy `epoch.activate`), recording this host's `host_id` on `EPOCH_ACTIVATED`. The writer lock was taken at open. If the bundle's release receipt differs from the latest recorded one, `RELEASE_BOUND` is recorded in the same transaction ([configuration spec](configuration-artifacts-release.md)). An anchored head, if supplied, is checked then (`LED-R11`). The restore path (`operations/restore.py`) activates with a restore marker on `EPOCH_ACTIVATED` (`restore: {source_backup, old_host} | None`) and records `RECOVERY_GAP` for any interval the restore lost (REQ-MIG-009).
* **`RECOVERY_WRITING` does these steps, in this order:**
  1. apply pending migrations (`MIGRATION_APPLIED`);
  2. run the D04 comparison and, on a mismatch, repair (`INDEX_REPAIRED`) before any other write;
  3. for each `CLAIMED` attempt, commit its outcome from the adapter result published for its command key and attempt number; `OUTCOME_AMBIGUOUS` with reason `interrupted` when none exists, or `evidence_unusable` when the rebuilt outcome is refused ([ledger CP-L3](ledger-and-atomic-transaction.md#failure-modes-and-crash-points));
  4. start session evaluation, whose first run commits owed session closes (CUJ-SES-2);
  5. check authorization continuity after a restore (below);
  6. list what recovery could not verify (an unresolved attempt, a missing evidence object, a grant without continuity evidence) as `unverified` items for the human who advances. They are resolved by reconciliation, D13–D16 and the continuity check, not by host fencing.
* **`RECOVERY_WRITING` → `OPERATING`** (`RECOVERY_ADVANCED`). `kernel.recovery` records it only when all hold:
  * **who advances:** a human principal holding `recovery_advance`, through `recovery.advance(principal)` ([operator entry points](#operator-entry-points-kernelrecoverypy)), or, for a **routine restart** only, `kernel:recovery` under the standing authorization (below);
  * D04 is clean;
  * **the fence rule**, extending legacy (`OA/src/tier1/recovery.py:117-133`). A fence (`OLD_HOST_FENCED`) is needed, and must be recorded after the event that caused it, when any of these exists without an `OLD_HOST_FENCED` after it:
    * an `EPOCH_ACTIVATED` with a restore marker (the obligation carries across later restarts; legacy checked only the current epoch);
    * a `RECOVERY_GAP`;
    * an `EPOCH_ACTIVATED` whose `host_id` differs from the `host_id` of the `EPOCH_ACTIVATED` before it (a host change; derived from the two events, so no crash can separate the change from its evidence).

    An ordinary same-host restart needs no fence. Without old-owner exclusion a replacement has no send authority (A04-F2); proving it is kept separate from resolving effects already started (REQ-SES-009);
  * **the send lease** of every bound account is taken by this epoch ([below](#send-lease-kernelrecoverypy));
  * A04-F2 forbids **blanket** automatic activation. The owner chose a narrow standing authorization for routine restarts ([Q-009 answer](../decisions/owner-answers-2026-10-27.md)), bound by the refusing setting `recovery.routine_advance` (`standing` or `human`; first release `standing`).
* **Routine restart** ([Q-009 answer](../decisions/owner-answers-2026-10-27.md)). `kernel:recovery` records `RECOVERY_ADVANCED` itself (`principal` `kernel:recovery`, `basis` `routine_standing`, `release_binding_digest`) only when **every** check below holds. The checks read the ledger by sequence and the send lease store:
  1. `recovery.routine_advance` is `standing` in the deployment configuration carried by the current release receipt (`RELEASE_BOUND`); session policy bindings do not carry it.
  2. The previous epoch exists and reached `OPERATING` (a `RECOVERY_ADVANCED` recorded in it).
  3. This epoch carries no restore marker, and its `host_id` equals the previous epoch's (exact string). `host_id` is `runtime.host_identity()`, the machine identity; when it cannot be read it is `unknown:<random>`, which never matches.
  4. The fence rule above needs no fence.
  5. Recovery steps 1–5 completed without a refusal; this epoch recorded no `INDEX_REPAIRED` and no `MIGRATION_APPLIED`; the current `RELEASE_BOUND.receipt_digest` is the one the previous epoch operated under.
  6. For every bound account, the send lease is held by this ledger's previous epoch, and it was either released `clean` or has expired without a release (a crash). A lease released `abnormal` (the previous process exited on a detected external write or a `CommitFailed`), held unexpired, or held by another ledger fails this check. The lease's last recorded head (`head_sequence`, `head_hash`) is present in this file, so the file is not behind the last renewal.
  7. Step 6 listed no missing evidence object. Unresolved attempts do **not** disqualify: dispatch never resends them, conflict row 1 holds their underlying, and reconciliation resolves them.
  8. Fewer than `recovery.routine_advance_limit` routine advances have an `event_time` within the 24 hours before `effective_now`, so a crash loop falls back to a human. When the previous run released every send lease `clean` (a planned stop), this count is not checked (D-042, 4 December 2026); an unbound limit still fails it. The limit is a refusing setting approved with the release binding (TASK-S11-07).
  9. The ledger holds no `ROLLBACK_CONTINUATION`: a ledger handed back to legacy never advances again (SLICE-14 step 1; `kernel/recovery.py` `Recovery.rollback_continued`). Nothing in the code writes that event since D-015 removed the cutover (added 7 December 2026; the code has checked it since SLICE-14 step 1).

  **When it runs.** Once, after step 6. If every check holds, `kernel:recovery` takes the leases (below) and records the advance. Otherwise it records `RECOVERY_STAGE` with `to` `null`, `basis` `routine_standing`, `release_binding_digest` `null` and `declined` listing the failed checks, which the supervisor alerts on; only a human `RECOVERY_ADVANCED` then leaves `RECOVERY_WRITING`, and the fence rule applies to it in full. A failed commit of either record exits the process; the restart begins at `INSPECTING`.

  **What depends on later slices.** Checks 1 and 6 need the release receipt and the lease store adapter, which SLICE-11 builds with the recovery set. SLICE-03 builds and proves the routine path against a fake lease store and a synthetic receipt; in a production composition the routine path is declined (check 6 cannot pass) until SLICE-11, so every restart before then waits for a human.
* **Authorization continuity** (REQ-SES-010). After a restore, each restored grant must be confirmed by `interfaces.authorization`'s authoritative store. For each unconfirmed grant, `kernel.recovery` records `GRANT_REVOKED` (reason `restore_unverified`), which also invalidates grants delegated from it. The owner root path re-establishes grants, so `recovery_advance` never depends on a restored grant.
* While no stage dispatches, broker-held stops are the only protection (A03-F5); the supervisor reports this ([runtime spec](runtime-isolation-observability-deployment.md)).
* Process liveness, repair access and send permission are three separate facts (`README.md:792`). Unrelated market warm-up is not a recovery gate.

#### Send lease (`kernel/recovery.py`)

The writer lock proves exclusivity only on one host and one file. A clone of the host, or a second copy of the ledger, can open its own file with its own lock. The **send lease** is the off-host evidence A04-F2 asks for: per account, at most one operating epoch may hold it.

```text
LeaseStore.read(account) -> Lease | None
LeaseStore.cas(account, expected: Lease | None, new: Lease | None) -> bool
Lease(holder_ledger, holder_epoch, head_sequence, head_hash, renewed_at, expires_at,
      released: clean | abnormal | None)
```

* **Where it lives.** With the off-host recovery set ([migration spec](migration-recovery-rollback-continuity.md)); the adapter is built in SLICE-11, and SLICE-03 uses an in-memory fake. `holder_ledger` is the `event_id` of the ledger's first event; times are the store's own clock.
* **Taking it.** Every `RECOVERY_ADVANCED` first takes the lease of every bound account by `cas`, with `expires_at` = now + `recovery.lease_secs`. The routine path takes it only as check 6 allows. A human advance takes it when it is absent, released, expired, or when `OLD_HOST_FENCED` recorded in this epoch names the holder as fenced; otherwise the human advance is refused (`SES-R10` `lease_held`). If any `cas` fails, the advance is not recorded and the leases already taken are released.
* **Renewing it.** While `OPERATING`, the kernel renews each lease every `recovery.lease_renew_secs` by `cas`, writing the current ledger head into it. A renewal that cannot reach the store leaves the kernel running and alerts; a renewal whose `cas` shows another holder means a second sender exists, so the kernel stops dispatch and exits (releasing nothing). The lease head is also the anchor the routine check compares, so a file rolled back behind the last renewal is detected; a rollback inside one renewal interval is not.
* **Releasing it.** A clean shutdown releases each lease `clean` with the final head. An exit on a detected external write or a `CommitFailed` releases it `abnormal`, best effort; if that write fails, the lease expires and the next restart is treated as a crash.
* **New accounts.** `BINDING_AUTHORIZED` for an account the kernel does not yet hold takes that account's lease first, in `OPERATING`; it is refused (`SES-R10`) if another holder has it.

#### Operator entry points (`kernel/recovery.py`)

Human actions in recovery reach the kernel through `interfaces.authorization` as typed calls; each records its event in one decision and returns the ledger's `Committed` or a `Refusal`. A repeated call that would change nothing is refused by the event's guard.

```text
recovery.record_fence(principal, FenceEvidence(old_host, old_host_state: stopped | isolated, method,
                      checked_at, credential_rotated_at, attested_by, book_observation_digest,
                      accounted: list[str], fenced_lease_holders: list[(account, holder_ledger, holder_epoch)]))
recovery.advance(principal)                                  # a human RECOVERY_ADVANCED
```

`OLD_HOST_FENCED`'s payload is the `FenceEvidence` fields. The protection and execution-domain specs define the other human actions: `safety.release_hold` ([protection](protection-and-safety.md#kill-and-holds-kernelsafetypy)) and `lifecycle.resolve_attempt` ([execution-domain](execution-domain-and-observations.md#reconciliation-kernelreconciliationpy)).

#### Actions per stage

| Action | `INSPECTING` | `RECOVERY_WRITING` | `OPERATING` |
|---|---|---|---|
| `entry`, `cancel`, `modify`, `close` | refused (`SES-R09`) | refused (`SES-R09`); the coordinator does not run, so admitted work waits | allowed |
| `kill_engage`, `hold_engage`, `grant_admin` (revoke only) | refused (no writes before activation) | allowed | allowed |
| `kill_release`, `hold_release`, `latch_unlock`, `pause_clear`, `binding_authorize`, `grant_admin` (issue) | refused | refused (`SES-R09`) | allowed |
| `recovery_advance` (including recording `OLD_HOST_FENCED`) | refused | allowed | not applicable |
| Routine advance by `kernel:recovery` under `recovery.routine_advance: standing` (not an `authority.check` action) | refused | allowed only when every routine check holds | not applicable |
| `attempt_resolve`, `position_reconcile` (D-044; superseded: "`attempt_resolve`") | refused | refused (`SES-R09`) | allowed |
| Reconciliation records (`RESOLVED_*`, `FILL`, `LEG_ASSIGNED`, `RESIDUAL_RECORDED` (never built), `COMPLETED`, `CONFLICT_RECORDED`, `FOREIGN_RECORDED`, `RECONCILIATION_ESCALATED`), by `kernel.lifecycle` | refused (no writes) | allowed after recovery steps 1–3 (A04-F1) | allowed |

Restrictions can be added while recovering; permissions are widened only in `OPERATING`.

### Refusal codes

| Code | Meaning | Emitted by |
|---|---|---|
| `SES-R01` (`unauthenticated_actor`) | The principal was not authenticated by its path | `authority.check` |
| `SES-R02` (`grant_scope`) | No grant covers the verb and account | `check` |
| `SES-R03` (`grant_revoked`) | The grant (or the admitted grant) is revoked | `check`, `recheck` |
| `SES-R04` (`grant_expired`) | The grant is outside its validity window | `check`, `recheck` |
| `SES-R05` (`delegation_exceeded`) | The delegation chain is broken or too deep | `check`, `recheck` |
| `SES-R07` (`session_not_open`) | A new entry with no `OPEN` session for its scope and date, or one with a `SESSION_CLOSING` for that session (D-007) | Admission check A3 and dispatch row 4, from `kernel.lifecycle` state |
| `SES-R08` (`binding_not_authorized`) | No standing binding covers the scope and date | `validate_binding`, at session open |
| `SES-R09` (`recovery_stage`) | The current stage forbids the action | `authority.check` |
| `SES-R10` (`lease_held`) | Another holder has an unexpired send lease for the account, and no fence names it | the send lease |
| `SES-R11` (`promotion_record_invalid`) | The record's bytes are not canonical `PromotionRecord/v1` (`resources/candidates.schema.json`, an exact key set), or its gate is not eligible or its bar not passed | `promotion_record` |
| `SES-R12` (`promotion_scope`) | The binding is missing or revoked; the candidate is not in it or not flagged; the record's family is not the binding's for it; the scope's account or calendar differs; the date is outside the binding's range or is not the kernel's exchange date (IST, from the calendar port; refused when none is composed); or, for an approval, no such record, or another record already approved for the binding and candidate | `promotion_record`, `promotion_verify` |
| `SES-R13` (`approver_not_permitted`) | The caller may not approve this record (any non-owner human; the research service on the estimated track, or in a family not in `automatic_when_bar_passes`), or may not switch a mode (anyone but the owner) | `promotion_verify`, `set_promotion_mode` |
| `SES-R14` (`mode_switch_invalid`) | Unknown family or mode, an empty reason, or a switch to the current mode | `set_promotion_mode` |
| `SES-R15` (`witness_regressed`) | A custody witness at a lower sequence, or the same sequence with another hash, than the one stored (**Deviation**) | `custody_witness` |

`SES-R06` is unused (its earlier meaning moved to the ledger's `LED-R07`).

**Promotion (SLICE-12 step 6).** Two acts, as legacy: the day's receipt (`PROMOTION_RECORDED`, any named reviewer, same exchange date) and the owner's approval for the binding (`PROMOTION_VERIFIED`, valid for every date of the binding). Admission check A3 needs both for a flagged candidate; each counts for every entry admitted after it is recorded, after the open and after a restart (slice Fork call 11). The same bytes again, or the same approval, return `Replayed` and write nothing (`request_id` `None` for a service). `ACTIONS_PER_STAGE["OPERATING"]` gains `promotion_record`, `promotion_verify`, `promotion_approve`, `promotion_mode_set` and `custody_witness`.

## Failure modes and crash points

| ID | Crash or failure | Durable state | Required behaviour | Proof |
|---|---|---|---|---|
| CP-S1 | During `SESSION_CLOSED` commit | `OPEN` | Re-evaluated after restart; the state guard allows exactly one close event | PRF-SES-03 |
| CP-S2 | Between `SESSION_CLOSED` and the next trading date's `SESSION_OPENED` | `CLOSED` | New entries refused (`SES-R07`); every other action follows its own rules (CUJ-SES-4) | PRF-SES-03 |
| CP-S3 | During epoch activation | Previous epoch active, or none | Activation is one transaction; no half-activated epoch | PRF-SES-05 |
| CP-S4 | During restore-time grant invalidation | Some grants revoked | Each revocation is its own transaction; recovery repeats the check and finishes | PRF-SES-06 |
| F-S4 | Two processes start as writer | One holds the lock | The second gets `LED-R07` and writes nothing | PRF-SES-05 |
| F-S5 | Restore of a snapshot taken before a grant revocation | Restored grant looks valid | Without continuity evidence: `GRANT_REVOKED` (reason `restore_unverified`); consumed confirmations never revive | PRF-SES-06 |
| F-S6 | Wall clock jumps back 10 min | Deadlines in flight | In process: unaffected (monotonic); grants: no revival (ratchet); `CLOCK_QUALITY` recorded | PRF-SES-04 |
| F-S7 | Wall clock jumps forward 10 min | Deadlines and sessions | In process: unaffected; a session may close up to 10 min early (entries refused, nothing permitted); `CLOCK_QUALITY` recorded | PRF-SES-04 |
| F-S8 | Calendar data unavailable at open | No session for the date | `SESSION_OPEN_FAILED`; retried each tick; no new entries meanwhile; other actions continue | PRF-SES-03 |
| F-S9 | Calendar unavailable at close | Session `OPEN` | Closes at the `close_time` recorded at open | PRF-SES-03 |
| F-S10 | Holiday inside a binding's range; binding missing or revoked | No session | `SESSION_OPEN_FAILED` (`holiday` or `SES-R08`) | PRF-SES-09 |
| F-S11 | Restore-marked epoch or `RECOVERY_GAP` without fence evidence | `RECOVERY_WRITING` | `RECOVERY_ADVANCED` refused | PRF-SES-10 |

## Risks and limits

| Risk or limit | Mitigation |
|---|---|
| Cross-host exclusion cannot be proved by a local lock or epoch | Fence evidence (`OLD_HOST_FENCED`) is required before advance after a restore or a recorded gap; the mechanism itself is operational (PRF-SES-07) |
| A routine restart advances without a human, so a wrong "routine" verdict would let the kernel send | Nine checks (superseded: "Eight checks") must all pass, including the off-host send lease, which a clone or a second ledger copy cannot take while the live kernel renews it; the advance is recorded with its basis; a decline is recorded and alerted ([Q-009 answer](../decisions/owner-answers-2026-10-27.md)) |
| `host_id` is the machine identity, which a cloned disk copies | It decides only whether a fence is needed; exclusion against a clone comes from the send lease, which the live kernel keeps renewing |
| A lease store outage leaves leases unrenewed | The kernel keeps running and alerts; leases expire, so a later restart is treated as a crash; a clone appearing during the same outage is a double fault the lease cannot catch |
| A rollback within one renewal interval is not detected by the lease head | `recovery.lease_renew_secs` bounds it; the anchored head of the recovery set (SLICE-11) is the backstop |
| A restore, host change or gap still waits for a human advance, during which only broker-held stops protect positions | The supervisor alerts at once |
| Grant expiry uses a wall-clock ratchet | Errors only expire early, which refuses; revocation does not depend on wall time |
| A forward clock jump can open or close a session early | A close only refuses entries; an early open matches legacy behaviour; both are visible as `CLOCK_QUALITY` |
| On the human path, unverified items do not block the advance on their own (A04-F1: an independent ambiguity is not a universal recovery gate); on the routine path, missing evidence and unconfirmed restored grants do | The dependent checks (D04, reconciliation, admission) still apply; the items are visible to the human who advances |

## Policy inputs

| Input | Source | Default |
|---|---|---|
| Calendar data and version | Recorded exchange calendar (OpenAlgo calendar in legacy) | None: no session opens without it |
| Standing binding | Recorded by an authorized actor | None |
| `binding.revocation_effect` | [Q-010 answer](../decisions/owner-answers-2026-10-27.md) | None: refusing; first release binds `stop_entries` |
| `clock.jump_record_ms` | Measured | None: jump recording off until bound |
| `recovery.routine_advance` (`standing` or `human`) | [Q-009 answer](../decisions/owner-answers-2026-10-27.md); deployment configuration recorded with the release binding | None: refusing; first release binds `standing` |
| `recovery.routine_advance_limit` | Approved with the release binding (TASK-S11-07) | None: refusing |
| `recovery.lease_secs`, `recovery.lease_renew_secs` | Measured (TASK-S11-07) | None: refusing |
| Lease store location | Deployment configuration, with the recovery set (SLICE-11) | None: refusing |

## Reuse evidence

* **Reuse/harden** (`README.md:1145`), all under `OA/src/tier1/`:
  * `epoch.py` `activate()` (`:22`), a single commit of state and events (`:54`): epoch activation (CP-S3);
  * `ledger.py` `_lock()` (`:83`) and `Ledger.open(mode="writer")`: one writer (F-S4);
  * `recovery.py` `fence_refusal` (`:117-133`: a recovery-marked epoch, or a `RECOVERY_GAP` without a later fence) and `fence()` (`:808-851`): the fence rule and its evidence; `status()` (`:1060`): stage evidence;
  * `proposal_contract.py` `validate_proposal(..., granted_kind, granted_principal)` (`:140`): starting point for `authority.check`.
* **Not reused:** process-start-as-session and in-memory session counters.
* **Divergences to keep in view:** LD-04 (the legacy latch keyed per IST date keeps its behaviour for the shipped calendar; the session ID is new).

## Alternatives considered

| Alternative | Why not selected |
|---|---|
| Session = process lifetime | A mid-session restart would reset session state (ATA-05) |
| Session derived from the calendar only, never recorded | The calendar would become activation authority (ATA-05) |
| An operator opens each session daily | Adds a daily manual workflow the legacy desk does not have; a standing binding keeps the legacy behaviour |
| A separate "closing" session state | Square-off is per strategy policy (protection), so the extra state had no effect of its own. Owner amendment, 18 Nov 2026 (D-007): an early close is recorded as the `SESSION_CLOSING` event, not a state; the session stays `OPEN` to its recorded close |
| Advance every restart to `OPERATING` automatically when recovery finds no gaps | A blanket automatic activation, which A04-F2 forbids. The chosen rule is narrower: same host, no restore, no unfenced gap, D04 clean, no unverified item ([Q-009 answer](../decisions/owner-answers-2026-10-27.md)) |
| Persist the recovery stage | A restart must re-inspect anyway; persisting would let a process that crashed in `OPERATING` resume without inspection |
| Deadlines judged by a wall-clock ratchet in process | A backward jump would stretch a deadline's real duration |
| Revocation by `revoked_at` wall time | A backward jump would revive a revoked grant |
| Accept any covering grant at dispatch | A revoked grant's command would still be sent under a different grant |
| Session scope including the policy | One session per account and calendar keeps the latch and pause scope simple; the policy is recorded in the session and fixed for its life ([X-005](../consistency/master-contradictions.md#x-005)) |

## Proofs

Class **T** is an automated test; **M** is a measurement. "Must fail if" names the defect the test must catch.

| Proof | Class | Test file | Expected outcome | Must fail if |
|---|---|---|---|---|
| PRF-SES-01 | T | `tests/unit/test_authority_grants.py` | Each check step fires for its case; a revoked G1 plus an expired G2 gives no `Allowed`; the grant choice is deterministic; CUJ-SES-3; a parent's revocation invalidates its children | authority is checked only at admission, or another grant substitutes at dispatch |
| PRF-SES-02 | T | `tests/unit/test_authority_grants.py` | A principal named in the payload but not authenticated gives `SES-R01`; kernel principals have only their built-in actions | the payload principal is trusted |
| PRF-SES-03 | T | `tests/recovery/test_session_transitions.py` | CUJ-SES-1 as amended (`SESSION_CLOSING` `restarted`), -2 and -4, CP-S1/S2, F-S8/F-S9 give exactly the tabled events; close before open; a late start opens late; the close reason is right | a session check applies to non-entry actions |
| PRF-SES-04 | T | `tests/unit/test_clock_contract.py` | Recorded and live clocks give identical deadline outcomes; backward and forward jumps leave in-process deadlines unchanged; after a restart no deadline is extended; a backward jump never keeps a session open past its close | a wall-clock ratchet is used in process |
| PRF-SES-05 | T | `tests/recovery/test_restore_fencing.py` | Second writer refused (`LED-R07`); a second ledger file for the same account cannot advance while the first holds the send lease (`SES-R10`); a lease `cas` lost while operating stops dispatch and exits; activation atomic; `INSPECTING` writes nothing; the actions-per-stage table, cell by cell; under `recovery.routine_advance: human`, no `OPERATING` without a human `RECOVERY_ADVANCED` | the lock or stage check is removed |
| PRF-SES-06 | T | `tests/recovery/test_restore_fencing.py` | A restored pre-revocation grant and its children are invalidated without continuity evidence; CP-S4 resumes; the owner root path still works | the snapshot grant is accepted |
| PRF-SES-07 | M | deployment record | Cross-host fencing: the old host cannot send after cutover | — (operational; SLICE-14) |
| PRF-SES-08 | T | `tests/recovery/test_session_transitions.py` | Latch and pause records carry the session ID; the next session never reads them (I-S2) | state is keyed by IST date |
| PRF-SES-09 | T | `tests/recovery/test_session_transitions.py` | A binding recorded mid-session applies only at the next open; an unbound candidate is refused at admission; the calendar alone never opens a session without a binding (I-S3); I-S1 refuses a second open; F-S10 | a binding takes effect inside the session it was recorded in |
| PRF-SES-10 | T | `tests/recovery/test_restore_fencing.py` | CUJ-SES-5 and F-S11: advance refused until `OLD_HOST_FENCED` follows the restore-marked epoch, every `RECOVERY_GAP` and every host change (consecutive `host_id`s differ), including after a crash between activation and the fence; a same-host restart with an `UNCERTAIN` command needs no fence; only a `recovery_advance` holder records the fence. Routine path, against a fake lease store and synthetic receipt: all nine checks (superseded: "all eight checks") holding gives an advance with basis `routine_standing` and the leases taken; each failing check gives one decline record and a wait, one case per check (setting `human`, previous epoch never operated, restore marker, other `host_id`, unfenced event, repair, migration, new receipt, lease unexpired, lease `abnormal`, lease of another ledger, lease head missing from the file, missing evidence, limit reached); a clone with the same `host_id` cannot advance while the original renews | a replacement advances without fence evidence, a clone advances while the original operates, or an ordinary restart demands a fence |

## Delivery

| Slice | Keys | Proofs |
|---|---|---|
| SLICE-01 | `contracts/identity.py` (without `Grant`; `Principal` kinds `human` and `kernel`), `contracts/clock.py` (with `Deadline.started`), `adapters/clocks.py` | PRF-SES-04 (clock types only) |
| SLICE-03 (after SLICE-02, for the D04 step) | REQ-SES-001…011: authority, grants, bindings, sessions, the calendar port, the clock rules and recovery stages | PRF-SES-01…06, -08…10 |
| SLICE-14 | Cross-host fencing in the real deployment | PRF-SES-07 |

See [plan/delivery-plan.md](../plan/delivery-plan.md).
