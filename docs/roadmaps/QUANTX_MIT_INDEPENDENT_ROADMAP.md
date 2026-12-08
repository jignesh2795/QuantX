# QuantX MIT — Independent Architecture and Integration Roadmap

**Status:** Planning baseline; not implementation authorization  
**Workstream:** Independent MIT-licensed QuantX project  
**Repository baseline:** Remote QuantX main; verify exact HEAD before implementation  
**License boundary:** MIT project only; independently authored implementation  
**Execution preference:** Local-first; no paid APIs or hosted CI by default  
**Review date:** 2026-12-08

> This roadmap describes the MIT workstream independently of the OpenAlgo-derived AGPL fork. The remote QuantX main branch identifies itself as a local-first Python trading library with a vendor-neutral core, India as the only fully implemented market, digital assets as an interface-only placeholder, and LIVE dispatch blocked pending authoritative risk evidence. Reconfirm current status from the exact checkout before acting.

## 1. Mission and design principles

Build and evolve QuantX as an independently implemented, correctness-first trading infrastructure project. Its core should express market-neutral domain concepts; market-specific behavior belongs behind explicit market modules; broker/data vendors belong behind plugin/adapter boundaries.

Principles:
- MIT implementation is authored independently. Do not copy, port, translate, or adapt AGPL source, tests, comments, or distinctive implementation structure from OpenAlgo.
- Use public facts, independently written requirements, and neutral interface contracts only after license review.
- Local-first operation; no paid API, paid data feed, hosted CI, or cloud dependency without a separate decision.
- Deterministic domain contracts, explicit market context, ports-and-adapters, and fail-closed execution boundaries.
- Decimal/fixed-point money; UNKNOWN safety state blocks execution.
- Research, backtest, and paper workflows are distinct from LIVE execution.
- Preserve existing history, worktrees, rescue refs, and governance decisions.

## 2. Current baseline and constraints to preserve

Based on the repository README and status snapshot available during planning:
- QuantX is a modular, local-first Python trading library, not an OpenAlgo fork.
- The vendor-neutral core is separated from market-specific behavior under the market module boundary.
- India is the only fully implemented market; digital assets is an interface-only placeholder.
- Research, backtest, and paper select behavior using explicit MarketContext.
- Broker SDKs stay behind plugin/adapter boundaries.
- CLI is deferred; do not silently add it to scope.
- LIVE execution is India-only and public LIVE dispatch remains blocked by missing authoritative risk evidence.
- Production readiness must not be inferred from local tests, paper examples, or a successful package build.

Before implementation, capture exact main HEAD and reconcile these statements with docs/STATUS.md, architecture docs, ADRs, and current tests. This document does not override existing accepted ADRs.

## 3. Target architecture

```text
Applications / Research / Backtest / Paper
                  |
           Use-case services
                  |
       Universal QuantX domain core
       /          |             \
 MarketContext  Risk policy   Event/state contracts
      |             |             |
 Market modules  Execution gate  Persistence
      |             |
 Broker/data plugin ports
      |
 Vendor-specific adapters and transports
```

### Architectural rules
- Domain core must not import broker SDKs, web frameworks, UI modules, or vendor transports.
- Market modules own market-specific calendars, instrument rules, order constraints, and capabilities.
- Plugins implement declared ports; adapter details must not leak into domain entities.
- Strategy code emits typed intent/signals; it does not own broker credentials or submit orders.
- Risk authorization is a mandatory gate between intent and execution.
- Persistence and event contracts must make order state, reconciliation, and audit history recoverable.
- Rust components, if introduced, are optional bounded subsystems behind stable interfaces; Python remains the orchestration layer unless an ADR changes that decision.

## 4. Phase map

| Phase | Name | Outcome | Exit gate |
|---|---|---|---|
| M0 | MIT baseline and governance | Verified independent baseline | License/provenance and tests reconciled |
| M1 | Domain and contract foundation | Stable core contracts | State, money, market, and event invariants pass |
| M2 | Python core composition | Usable modular core | Clean imports and deterministic use cases |
| M3 | Market and adapter boundaries | Safe India-first integrations | Adapter contract suites pass |
| M4 | Strategy and research platform | Reproducible strategy workflows | Runtime parity and lifecycle gates pass |
| M5 | Risk, paper, and execution controls | Fail-closed paper execution | Fault and reconciliation tests pass |
| M6 | Data and backtesting | Reproducible historical evaluation | No-lookahead and accounting gates pass |
| M7 | ML/RL research | Measured optional model support | Out-of-sample evidence exceeds baselines |
| M8 | Rust foundation | Small, justified native components | ABI, correctness, and packaging gates pass |
| M9 | Security and operations | Reliable local operation | Threat and recovery acceptance passes |
| M10 | Packaging and release readiness | Verifiable MIT distribution | Clean install and release review pass |

## 5. M0 — MIT baseline and governance

Work:
- Record exact repository HEAD, branch, remotes, worktree state, Python/toolchain versions, and dependency lock state.
- Review LICENSE, notices, dependency licenses, SBOM if available, and contribution provenance.
- Reconcile current README, STATUS, roadmap, architecture map, implementation guide, and accepted ADRs.
- Identify completed, deferred, blocked, and unknown milestones; do not reopen accepted work without evidence.
- Verify test commands and local gates; preserve exact outputs and exit codes.
- Establish path-level boundaries that prevent AGPL-derived files or dependencies entering the MIT tree.

Deliverables: baseline snapshot; license/provenance inventory; architecture/ADR index; milestone reconciliation; local validation record.

Exit criteria: clean and understood baseline; all existing constraints represented; no unreviewed AGPL-derived content; known blockers and deferred scope recorded.

## 6. M1 — Domain and contract foundation

Work:
- Define core value objects and entities for instrument, market context, quote, bar, order intent, order, execution, position, balance, portfolio, risk decision, and audit event.
- Define exact money/quantity/price types, currency and precision rules, tick/lot validation, and rounding policy.
- Specify order lifecycle, idempotency, correlation, event ordering, timestamps, and unknown-state reconciliation.
- Define capability-driven market contracts without speculative empty interfaces.
- Define persistence boundaries, schema evolution, event durability, and transactional invariants.
- Use ADRs for changes to domain semantics or public contracts.

Deliverables: domain glossary; schemas/value objects; lifecycle state machines; event and persistence contracts; invariant test suite.

Exit criteria: monetary and state invariants are tested; market context is explicit; unknown order state is not guessed; public contracts are versioned.

## 7. M2 — Python core composition

Work:
- Keep a modular-monolith structure with explicit application/use-case, domain, infrastructure, and plugin layers.
- Establish dependency direction and import boundaries; core must remain vendor-neutral.
- Compose services through explicit configuration and dependency injection.
- Define typed errors and result semantics; do not swallow execution or persistence failures.
- Keep CLI deferred unless an ADR explicitly reopens it.
- Add deterministic unit tests and contract-level integration tests.

Deliverables: composition root; import-boundary tests; service contracts; typed error catalogue; developer workflow.

Exit criteria: core imports without vendor SDKs or external services; use cases are deterministic under controlled inputs; architecture tests enforce dependency direction.

## 8. M3 — Market and adapter boundaries

Work:
- Preserve India as the supported implementation and digital assets as a placeholder until its capability requirements are approved.
- Define market capabilities for calendars, sessions, instruments, order rules, price/quantity increments, and supported order types.
- Define broker/data ports and isolate vendor transport/SDK dependencies in plugins.
- Build fake adapters and reusable contract suites.
- Handle rate limits, pagination, retries, timeouts, reconnects, stale data, partial fills, and ambiguous submission outcomes.
- Separate market-data permissions from trading permissions.

Deliverables: India capability contract; plugin port specifications; fake adapters; broker/data capability matrix; adapter contract tests.

Exit criteria: India behavior passes contracts; placeholder markets cannot accidentally activate; adapters cannot bypass core risk or audit policy.

## 9. M4 — Strategy and research platform

Work:
- Separate strategy definition, validation, signal generation, workflow orchestration, portfolio allocation, risk decision, and execution.
- Version strategy definitions and workflow snapshots; make run identity and inputs reproducible.
- Define event/signal schemas and deterministic workflow semantics.
- Maintain separation between strategy platform and core execution authority.
- Preserve documented deferrals: cloud execution, cross-market strategy execution, streaming, external signals, AI/agents, and visual-flow editing remain out of scope unless explicitly approved.
- Validate runtime parity against the accepted milestone specification rather than expanding feature scope.

Deliverables: strategy lifecycle contracts; workflow runtime; versioned run records; parity report; regression suite.

Exit criteria: documented runtime-parity criterion passes; strategy execution cannot bypass risk; deferred capabilities remain disabled and documented.

## 10. M5 — Risk, paper, and execution controls

Work:
- Define risk policy inputs, policy versioning, pre-trade checks, exposure limits, order limits, and stale-data handling.
- Require deterministic risk authorization before any execution adapter receives an order intent.
- Implement paper execution with realistic lifecycle, partial fills, rejection, and reconciliation behavior.
- Define durable kill-switch semantics and recovery behavior.
- Persist order intent, authorization, broker response, fill, and reconciliation evidence.
- Keep LIVE dispatch blocked until authoritative risk evidence, operational controls, broker validation, and explicit owner approval are complete.

Deliverables: risk contracts; paper adapter; order-state persistence; kill-switch runbook; fault/reconciliation tests.

Exit criteria: missing/unknown risk input fails closed; paper path cannot dispatch live orders; restart and ambiguous-outcome recovery are tested; no LIVE readiness claim without its separate gate.

## 11. M6 — Data and backtesting

Work:
- Define point-in-time market data, provenance, quality, calendars, session boundaries, and adjustment policy.
- Validate missing/duplicate/out-of-order bars and timestamp correctness.
- Prevent lookahead and survivorship leakage; version features and labels.
- Model fees, taxes, spread, slippage, latency, lot/tick sizes, partial fills, and rejection behavior.
- Separate strategy signal, portfolio accounting, and simulated execution.
- Add chronological and walk-forward evaluation, out-of-sample holdouts, benchmark comparisons, and sensitivity analysis.
- Record dataset hash, code SHA, configuration, seed, and tool versions.

Deliverables: data-quality checks; backtest contract suite; cost model; benchmark reports; reproducibility manifest.

Exit criteria: no-lookahead tests pass; accounting reconciles; results reproduce from pinned inputs; performance is reported net of realistic costs.

## 12. M7 — ML/RL research

Work:
- Establish simple deterministic baselines before machine learning.
- Define prediction target, horizon, labels, leakage controls, and metrics before training.
- Use chronological splits, walk-forward validation, and purge/embargo where required.
- Version datasets, features, models, and experiments.
- Evaluate calibration, stability, drawdown, turnover, and net performance after costs.
- Ensure RL environments model realistic constraints and execution frictions.
- Expose model output only as typed signals/recommendations; deterministic risk remains authoritative.
- Define drift detection, model disable, rollback, and reproducibility policies.

Deliverables: experiment registry; feature/label specifications; baseline and model reports; model lifecycle policy.

Exit criteria: out-of-sample evidence demonstrates improvement over baselines after costs; failure or drift safely disables model influence; no model has direct broker credentials.

## 13. M8 — Rust foundation

Objective: introduce Rust only where a measured need justifies native implementation; do not create a parallel trading system.

Work:
- Start with a narrow library crate and a written responsibility boundary.
- Select one candidate based on profiling and stable contract requirements, not assumed performance benefits.
- Define Python/Rust boundary, data ownership, error mapping, cancellation, thread-safety, and ABI compatibility.
- Prefer a stable Python extension strategy such as abi3 only if supported by the chosen binding/toolchain and verified on target platforms.
- Keep money, timestamps, serialization, and enum semantics identical across Python and Rust.
- Build Windows wheel artifacts locally and inspect their contents and runtime import behavior.
- Add cross-language golden tests and property tests.

Deliverables: Rust crate architecture ADR; benchmark baseline; Python binding contract; Windows build/install evidence; cross-language tests.

Exit criteria: measured benefit or required isolation is demonstrated; ABI and supported Python/platform matrix are explicit; wheel installs and imports in a clean environment; Python fallback remains safe where required.

## 14. M9 — Security and local operations

Work:
- Threat-model local API exposure, authentication, secrets, broker credentials, webhooks, plugins, dependencies, and data files.
- Keep secrets out of source and logs; apply least privilege and secure defaults.
- Add structured logs, correlation IDs, health checks, metrics, and audit records.
- Define database backup/restore, migrations, crash recovery, and upgrade procedures.
- Test process crash, storage exhaustion, corrupted state, network outage, and adapter failure.
- Pin dependencies and review licenses; produce a local SBOM where practical.

Deliverables: threat model; security checklist; local deployment guide; observability and incident runbooks; recovery evidence.

Exit criteria: no critical unresolved security issue; secrets are protected; restore/recovery is demonstrated; failures cannot silently bypass execution controls.

## 15. M10 — Packaging and release readiness

Work:
- Decide the supported distribution model: Python library, local application, or separately packaged components.
- Ensure build configuration includes intended Python modules; explicitly revisit any packages=[] setting when adding the seam package.
- Inspect wheel/sdist contents, metadata, license files, dependencies, entry points, and import behavior.
- Resolve version and lineage metadata in actual artifacts, not comments alone.
- Verify clean-environment installation, imports, examples, tests, and platform matrix.
- Confirm MIT license and third-party obligations; keep AGPL dependencies and source out of the MIT distribution.
- Prepare release notes, compatibility policy, known limitations, and rollback plan.

Deliverables: packaging ADR; artifact manifest; metadata/provenance report; clean-install validation; release checklist.

Exit criteria: package contains the intended modules and imports correctly; version/provenance is verifiable; license inventory is clean; release authorization remains a separate owner decision.

## 16. AGPL integration boundary — allowed and prohibited

Potentially acceptable after legal review:
- Independently authored high-level requirements based on product needs.
- Neutral interface specifications that describe behavior without copying source expression.
- Public protocol/API facts and independently written compatibility tests.
- Separate process/network integration where each side communicates through a documented, license-reviewed protocol.

Prohibited by this plan:
- Copying or porting OpenAlgo source, tests, comments, algorithms, or distinctive architecture expression into MIT QuantX.
- Rewriting AGPL code line-by-line or using it as a blueprint for an equivalent implementation.
- Sharing internal implementation modules or build artifacts across license boundaries.
- Treating a separate repository, branch, or process as automatic proof that licensing obligations disappear.

Any proposed cross-workstream interface must have an ADR describing data exchanged, process boundary, ownership, dependencies, and license review. If uncertain, stop and obtain qualified legal advice.

## 17. Cross-phase acceptance checklist

- [ ] Exact MIT baseline SHA and worktree state recorded.
- [ ] MIT provenance and dependency license inventory reviewed.
- [ ] No AGPL implementation or derived tests entered the repository.
- [ ] Existing accepted ADRs and completed milestones preserved.
- [ ] Market context and broker capability boundaries remain explicit.
- [ ] Money and order-state invariants are tested.
- [ ] UNKNOWN risk state blocks execution.
- [ ] Paper and LIVE dispatch are technically separated.
- [ ] Research results include reproducibility metadata and realistic costs.
- [ ] Rust additions are justified by measured need and stable contracts.
- [ ] Package contents and import behavior are verified.
- [ ] LIVE and publication decisions remain separately gated.

## 18. Immediate next action

Do not begin a new implementation phase from this document alone. First reconcile this roadmap with the current remote main HEAD, docs/STATUS.md, architecture/implementation/roadmap documentation, and accepted ADRs. Identify already completed milestones and open blockers. Then select the next smallest MIT-scoped task with exact paths, tests, and acceptance criteria.

## 19. Relationship to the AGPL roadmap

The OpenAlgo AGPL roadmap is a separate planning artifact for the existing local fork. It does not define MIT QuantX architecture and does not authorize code transfer. The two workstreams may coordinate at the product-requirements and license-reviewed protocol level only; implementation, tests, dependency trees, release artifacts, and governance remain independent.