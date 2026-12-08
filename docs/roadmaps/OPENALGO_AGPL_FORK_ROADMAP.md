# OpenAlgo Fork (AGPL) — Phase-wise Development Roadmap

**Status:** Planning baseline; not implementation authorization  
**Workstream:** Existing OpenAlgo-derived fork  
**License boundary:** AGPL-3.0-or-later as applicable; verify exact notices and obligations in the local checkout  
**Execution:** Existing local fork worktree only  
**Publication:** Local-only unless separately authorized  
**Review date:** 2026-12-08

> This is a roadmap, not evidence that the remote MIT QuantX repository contains the OpenAlgo fork. Fork-specific files and the line/openalgo-gpl branch were reported as local-only. Before execution, reconcile every phase against the actual local fork HEAD, upstream pin, ADR index, derivation register, license inventory, and P0 gates.

## 1. Purpose and non-goals

Develop the existing OpenAlgo-derived application as a distinct AGPL workstream while preserving upstream attribution, license notices, and a traceable derivation record. This roadmap does not authorize implementation, publication, or release.

Non-goals:
- No merging, cherry-picking, copying, translating, or porting AGPL implementation code into MIT QuantX.
- No claim that a wheel build proves an installable or runnable application.
- No live trading until broker, exchange, regulatory, security, and risk gates are independently satisfied.
- No paid market-data/API dependency by default; no hosted CI requirement under current policy.
- No push, PR, release, publication, or distribution without explicit authorization.
- No destructive cleanup, history rewrite, or removal of rescue branches, stashes, or worktrees.

## 2. Governance and evidence rules

1. Record exact local HEAD, branch, upstream SHA, remotes, dirty state, worktree path, submodules, and toolchain before each phase.
2. Every task has an exact path allowlist. Scope expansion stops for review.
3. Preserve upstream license files, copyright headers, notices, third-party inventory, and derivation register. Obtain qualified license review before external distribution.
4. UNKNOWN is not PASS. A build is not a runtime test; passing tests do not authorize live trading.
5. Use Decimal or fixed-point representations for authoritative monetary values; do not use binary floating point for money.
6. Retain commands, exact outputs, exit codes, environment versions, test reports, and commit identifiers.
7. Make credentials, network access, broker connectivity, and market-data availability explicit test inputs.
8. Do not transfer AGPL implementation code, tests, comments, or protectable implementation expression into the MIT workstream.

## 3. Phase map

| Phase | Name | Outcome | Exit gate |
|---|---|---|---|
| A0 | Baseline and license integrity | Reproducible fork baseline | Provenance and license inventory reconciled |
| A1 | Runtime and architecture assessment | Verified application map | Credential-free offline startup and architecture report |
| A2 | Requirements and domain contracts | Approved behavior specifications | Requirements trace to tests and ADRs |
| A3 | Integration and execution boundaries | Safe adapter design | Contract and failure-semantics tests pass |
| A4 | Strategy and portfolio workflows | Controlled strategy lifecycle | Deterministic simulation and risk checks pass |
| A5 | Risk and operational controls | Fail-closed safety layer | Invariant and fault-injection tests pass |
| A6 | Research, backtesting, and paper | Reproducible evaluation loop | No-lookahead and reproducibility gates pass |
| A7 | ML/RL research integration | Offline bounded model experiments | Baselines and out-of-sample gates pass |
| A8 | Security and reliability | Diagnosable resilient system | Threat, recovery, and audit tests pass |
| A9 | Local release readiness | Reproducible local artifact | Acceptance dossier; publication separately gated |

Phases are sequential where dependencies require it. A6/A7 research may proceed only in isolated non-execution sandboxes after relevant contracts are approved. No phase inherits approval from another.

## 4. A0 — Baseline and license integrity

**Objective:** Establish exactly what exists in the local fork and prove the AGPL boundary.

Work:
- Record repository path, branch, full HEAD SHA, upstream SHA, parent, remotes (redact credentials), worktree state, tracked/untracked files, submodules, and toolchain.
- Verify the upstream pin and compare the fork against that exact upstream revision.
- Inventory root and upstream licenses, third-party notices, package metadata, copied assets, and source headers.
- Reconcile the derivation register against the actual tree; classify copied, modified, generated, and newly authored files.
- Verify the four local license gates: MIT-main protection, derived-file registration, import-graph boundary, and parity manifest. Preserve clean-run output and evidence that each gate detects its intended violation.
- Reconcile ADR-010 through ADR-027 and the canonical index, including owners, dates, scope, and supersession.
- Preserve branches, stashes, worktrees, and rescue refs.

Deliverables: A0 baseline report with exact SHAs; license/provenance inventory; derivation-register reconciliation; gate evidence; open-risk register.

Exit criteria: no unexplained unregistered derived files; notices intact; gates pass locally and their failure behavior is evidenced; MIT protected paths remain untouched; baseline is independently reviewable.

## 5. A1 — Runtime and architecture assessment

**Objective:** Determine whether the fork actually starts and map runtime behavior before feature work.

Work:
- Attempt credential-free, offline startup with safe configuration. Disable or stub broker, webhook, market-data, and notification calls; prove startup cannot submit orders.
- Record startup command, environment, listening interfaces, process lifecycle, logs, and shutdown behavior.
- Map HTTP/API, authentication, broker adapters, data providers, strategy/configuration, persistence, schedulers/background jobs, and UI.
- Identify mutable global state, shared database access, implicit network calls, secret handling, and error propagation.
- Trace a read-only request and a simulated order path using mocks only.
- Produce dependency, data-flow, and trust-boundary diagrams; distinguish observed facts from inference.

Deliverables: runtime smoke report; architecture/dependency map; data-flow diagram; risk register with evidence and owners.

Exit criteria: credential-free startup and shutdown demonstrated without broker access or order submission; external side effects identified and controllable; critical paths traceable to code and tests. If startup fails, record the blocker and keep the gate UNKNOWN/FAIL as appropriate.

## 6. A2 — Requirements and domain contracts

**Objective:** Specify behavior before changing trading semantics.

Work:
- Specify users, account model, supported markets/instruments, order types, sessions, and broker capabilities.
- Define account, instrument, quote, candle, order intent, order, fill, position, balance, strategy run, risk decision, and audit event.
- Define order lifecycle transitions: requested, accepted, partially filled, filled, cancelled, rejected, expired, and unknown.
- Define idempotency, correlation IDs, timestamps/time zones, precision, rounding, and stale-data semantics.
- Isolate market-specific rules behind explicit market context.
- Version strategy configuration; separate strategy intent from broker-specific payloads.
- Record architectural decisions in indexed ADRs.

Deliverables: prioritized requirements and non-goals; domain glossary and schemas; state-machine diagrams; API/event contracts; requirements-to-test matrix.

Exit criteria: high-risk behavior has explicit preconditions, postconditions, and failure behavior; unknown order states are reconciled rather than guessed; contract changes are versioned and reviewed.

## 7. A3 — Integration and execution boundaries

**Objective:** Make broker and market-data integrations replaceable, testable, and safe.

Work:
- Define adapter ports for sessions/authentication, instruments, quotes, candles, order submission/status, fills, positions, and balances.
- Keep broker SDK imports and transport code inside adapters.
- Normalize broker responses without discarding raw evidence needed for reconciliation.
- Specify rate limits, retries, backoff, timeouts, pagination, reconnects, and circuit breakers.
- Treat timeout after submission as ambiguous; reconcile by broker order ID/client idempotency key before retry.
- Build deterministic fake adapters and contract suites; never require real credentials in tests.
- Separate market-data permissions from order permissions; document broker-specific capability gaps.

Deliverables: adapter contracts; fake broker/data adapters; contract and fault-injection tests; broker capability matrix.

Exit criteria: adapters pass common contracts; duplicate submission, timeout, disconnect, stale quote, partial fill, and rejection scenarios are tested; no adapter bypasses risk authorization or audit.

## 8. A4 — Strategy and portfolio workflows

**Objective:** Control the lifecycle from strategy definition to simulated execution.

Work:
- Separate strategy definition, parameter validation, signal generation, allocation, risk approval, order intent, and execution.
- Specify deterministic inputs/outputs, candle boundaries, and timezone conventions.
- Version strategy definitions and configuration snapshots; identify every run and use reproducible seeds where relevant.
- Define account/portfolio partitioning and test against cross-account state leakage.
- Support simulation and paper modes before any live mode.
- Specify pause, resume, stop, and emergency-disable behavior.
- Add sizing and exposure controls only after domain contracts are approved.

Deliverables: strategy lifecycle specification; registry/validation contract; portfolio isolation tests; simulation/paper examples.

Exit criteria: reproducibility is demonstrated; strategies cannot submit orders directly; all orders pass risk and execution gates; account isolation tests pass.

## 9. A5 — Risk and operational controls

**Objective:** Make unsafe execution fail closed.

Work:
- Specify pre-trade checks: session eligibility, instrument validity, price/quantity bounds, buying power, exposure, order rate, and data freshness.
- Specify post-trade reconciliation, P&L accounting, exposure refresh, and exception handling.
- Define kill-switch scope, authorization, persistence, propagation, idempotency, and recovery.
- Use decimal/fixed-point money and explicit currency, lot, tick, and rounding rules.
- Define loss, drawdown, concentration, leverage, and order-size limits with units and authoritative inputs.
- Missing, stale, contradictory, or unknown safety inputs block execution.
- Audit every allow/deny decision with policy version and input snapshot.
- Test process crash, database outage, stale clock, missing quote, ambiguous broker response, and partial fill.

Deliverables: risk policy/schema; kill-switch and recovery runbooks; risk-decision audit model; fault-injection report.

Exit criteria: safety inputs fail closed; kill switch survives restart and blocks all order paths in scope; monetary invariants pass; local tests are not represented as live authorization.

## 10. A6 — Research, backtesting, and paper trading

**Objective:** Build a reproducible evaluation loop without lookahead or execution leakage.

Work:
- Define candle/event schemas, calendars, session boundaries, corporate-action policy where applicable, and data provenance.
- Validate missing, duplicate, and out-of-order bars; timezone conversion and adjustment policy.
- Use point-in-time data; prohibit future information in features and labels.
- Model fees, taxes, slippage, spread, latency, lot/tick sizes, partial fills, and rejections with explicit assumptions.
- Separate signal generation, portfolio accounting, and simulated execution.
- Add walk-forward/out-of-sample evaluation, benchmark comparisons, and parameter sensitivity.
- Paper mode uses the same order/risk contracts as simulation and cannot reach live submission.
- Record dataset hashes, code revision, configuration, seed, and report metadata.

Deliverables: data-quality specification; backtest validation suite; cost/slippage assumptions; reproducibility manifest; paper report.

Exit criteria: no-lookahead tests pass; results reproduce from pinned data/configuration; benchmarks and negative results are reported; paper cannot submit live orders.

## 11. A7 — ML and RL research integration

**Objective:** Treat models as optional research components, never privileged execution authorities.

Work:
- Establish rule-based and statistical baselines before ML.
- Define targets, horizons, label construction, leakage controls, class balance, and metrics.
- Use chronological splits, walk-forward validation, and purge/embargo where labels overlap.
- Version datasets, features, models, and experiments.
- Compare calibrated outputs against no-model baselines after transaction costs.
- Model realistic costs, constraints, partial fills, and terminal conditions in RL environments.
- Constrain model output to typed signals/recommendations; deterministic risk and execution gates remain authoritative.
- Define drift monitoring, disable conditions, and rollback; prohibit unreviewed online updates.

Deliverables: experiment registry; feature/label specification; offline evaluation reports; deployment/rollback policy.

Exit criteria: reproducible out-of-sample evidence shows incremental value net of costs; model failure, drift, missing output, or timeout safely becomes no-trade; models have no broker credentials or order authority.

## 12. A8 — Security, reliability, and observability

**Objective:** Make local operation diagnosable and resilient.

Work:
- Threat-model secrets, authentication, sessions, local network exposure, webhooks, uploads, dependencies, and broker credentials.
- Keep secrets outside source control; redact tokens and account data from logs.
- Apply least privilege, secure defaults, validation, appropriate CSRF/CORS policy, and dependency pinning.
- Add structured logs, correlation IDs, metrics, health/readiness checks, and audit trails.
- Define backup/restore, migrations, crash recovery, and upgrade/downgrade procedures.
- Test termination, storage exhaustion, corrupt state, network loss, and broker outage.
- Pin toolchain/dependencies and generate local SBOM/license inventory where practical.

Deliverables: threat model; security checklist; observability/incident runbooks; recovery evidence; dependency/license audit.

Exit criteria: no critical unresolved security issue; secrets absent from repository/logs; recovery demonstrated in disposable local environment; failures are visible and cannot authorize execution.

## 13. A9 — Local release readiness

**Objective:** Produce a reproducible local build without implying publication approval.

Work:
- Decide packaging model explicitly: source application, installable library, or both. Metadata-only wheel output is not a working application.
- Verify artifact contents include intended modules and exclude secrets, local databases, caches, and unrelated files.
- Resolve version and upstream lineage in actual artifact metadata, not comments alone.
- Verify normalized version/tag policy and provenance.
- Run local tests, gates, build, clean-environment install, smoke, and rollback checks.
- Review license notices, third-party inventory, attribution, and distribution obligations.
- Prepare release notes and known limitations; publication remains disabled without separate authorization.

Deliverables: build/install manifest; artifact inventory; version/provenance check; local validation dossier; license/release review.

Exit criteria: artifact installs and starts in a clean supported environment if that is the selected model; provenance is verifiable; tests/gates pass; local readiness is distinct from publication authorization.

## 14. Cross-phase acceptance checklist

- [ ] Exact baseline and source provenance recorded.
- [ ] License notices and derivation register reconciled.
- [ ] MIT protected paths untouched.
- [ ] No AGPL implementation copied into MIT workstream.
- [ ] UNKNOWN safety/provenance conditions remain blocking.
- [ ] Monetary calculations use exact decimal/fixed-point semantics.
- [ ] Broker/network side effects disabled in local smoke tests.
- [ ] Experiments and builds carry reproducibility metadata.
- [ ] Each phase has evidence and reviewer sign-off.
- [ ] Publication remains separately authorized.

## 15. Immediate next action

Do not start feature implementation from this roadmap. First perform read-only reconciliation of the actual local line/openalgo-gpl worktree: exact HEAD, P0 evidence, documentation paths, startup status, package state, and license gates. Then propose a bounded A0/A1 task with exact file scope and commands for approval.

## 16. Relationship to the MIT roadmap

This roadmap is specific to the OpenAlgo-derived application. The MIT workstream has independent architecture, repository history, implementation, tests, and acceptance gates. Shared concepts may be expressed as independently authored requirements or neutral interface contracts only after legal review. This roadmap is not permission to transfer AGPL code or protectable implementation expression.