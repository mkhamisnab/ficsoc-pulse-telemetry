# FICSOC-PULSE-TELEMETRY
## System Specification — SPEC.md

**Document ID:** FPT-SPEC-001  
**Version:** 1.0.2  
**Status:** PROPOSED — PENDING INDEPENDENT REVIEW AND FOUNDER APPROVAL  
**Supersedes:** v1.0.1  
**Date:** 2026-12-05  
**Repository:** `ficsoc-pulse-telemetry`  
**Classification:** Internal / Security Architecture

> This specification is an engineering contract for a proof implementation. It is not a statement of regulatory certification, a substitute for legal advice, or evidence of an approved FICSOC integration. Provider-specific behaviour must be validated against current provider contracts and technical documentation before integration.

---

# 0. CHANGE CONTROL

## 0.1 v1.0.2 — architect rulings N1–N8

v1.0.2 incorporates binding architect rulings N1–N8 issued after the second Phase 0 preflight, together with the consequential amendments required to keep the specification internally consistent.

| Ruling | v1.0.2 resolution | Sections |
|---|---|---|
| N1 — two directives | `CLAUDE.md` is the permanent project constitution. `CLAUDE-IMPLEMENTATION-PROMPT.md` is a subordinate workflow directive and cannot relax `CLAUDE.md`, this specification or the threat model. | §3.1 |
| N2 — contradictory success on `FAILED` | `FAILED` remains `FAILED`. Contradictory evidence creates a separate immutable reconciliation exception case. `FAILED` has no outgoing transitions. | §4 FPT-C05, §11 |
| N3 — case origin | Reconciliation cases carry `origin_state`. Only `PENDING_PROVIDER`-origin cases may resolve the transaction to `SETTLED` or `FAILED`. Cases originating from `SETTLED`, `FAILED` or `REVERSED` never change transaction state. | §11.4–§11.5, §14.7–§14.9 |
| N4 — reconciliation approver | New role `RECONCILIATION_APPROVER`. Manual resolution requires distinct, independently authorized operator and approver identities. | §15.2, §16.3 |
| N5 — policy activation | `POLICY_APPROVER` approves and activates. The proposer may do neither. Approval and activation are separate operations and separate audit events. | §15.2–§15.3, §16.2, §14.11–§14.13 |
| N6 — velocity clock | Server-controlled `received_at` is the only velocity scoring clock. `occurred_at` is validated metadata. | §7.1, §9.2 |
| N7 — clock skew | Events outside the skew tolerance are excluded from velocity scoring and are preserved with a rejection reason in the security and audit trail. | §7.2 |
| N8 — `REPORTED` | `REPORTED` is an incident report-lifecycle status, separate from per-submission delivery states, and requires receiver evidence. | §17, §14.15–§14.16 |

### 0.1.1 Consequential amendments (derived; require architect confirmation)

The following follow from the rulings but were not stated in them verbatim. They are listed so the reviewer can confirm or overrule each one explicitly.

| ID | Amendment | Derived from |
|---|---|---|
| D-01 | `SETTLED → RECONCILIATION_REQUIRED`, `FAILED → RECONCILIATION_REQUIRED` and `REVERSED → RECONCILIATION_REQUIRED` are removed from the transaction state machine. Contradictions on those states are handled only by exception cases. `RECONCILIATION_REQUIRED` is reachable only from `PENDING_PROVIDER`. | N2, N3 ("preserve the original transaction state") |
| D-02 | Reconciliation cases and their lifecycle become first-class entities (`ReconciliationCase`, `ReconciliationCaseEvent`, `ManualResolutionProposal`). | N2, N3, N4 |
| D-03 | Automated workers may resolve only `PENDING_PROVIDER`-origin cases. Exception cases originating from `SETTLED`, `FAILED` or `REVERSED` require two-person human resolution. | N3, N4, threat-model Scenario E |
| D-04 | Delivery status moves from `FicsocIncident` to a new `IncidentSubmission` entity. `FicsocIncident` gains `report_status`. | N8 |
| D-05 | New role `INCIDENT_REPORTER` records controlled manual submissions and receiver evidence. Without it, no identity could lawfully move an incident to `REPORTED` while no approved FICSOC endpoint exists. | N8 |
| D-06 | New API endpoints for reconciliation cases and manual incident submissions. `POST /v1/transactions/{transaction_id}/reconcile` may only request automated reconciliation; it cannot set state. | N4, N8 |
| D-07 | An approval reference is consumed by one activation. Policy rollback (re-activating a previously approved version) therefore requires a fresh approval. | N5, v1.0.1 §16.2 single-use approval |
| D-08 | `BehaviouralEvent` gains `velocity_status` and `velocity_exclusion_reason`. | N7 |
| D-09 | Stable requirement identifiers are introduced (Appendix A) for traceability. They do not change requirement content. | Traceability instruction |

### 0.1.2 Open items

Items that the rulings do not settle are listed in §27. They must be ruled on before the affected tests are locked.

## 0.2 v1.0.1 — preflight resolutions C1–C7

v1.0.1 resolved the contradictions and omissions identified during the first Phase 0 preflight. Where v1.0.2 amends a v1.0.1 resolution, v1.0.2 prevails.

| Preflight item | v1.0.1 resolution |
|---|---|
| C1 — FAILED could reach SETTLED indirectly | A definitively confirmed `FAILED` transaction can never become `SETTLED`, directly or through reconciliation. Contradictory later evidence creates an exception and separate investigation record. (Strengthened in v1.0.2: `FAILED` is terminal.) |
| C2 — ALLOW precedence over DEGRADED | Required dependency health is evaluated before any `ALLOW`. A required dependency failure returns `DEGRADED`; institution-configured handling must not silently become `ALLOW`. |
| C3 — approval requirements inconsistent | Two distinct authorized people must approve production policy activation and exceptional manual reconciliation resolution. |
| C4 — policy-management endpoint absent | A protected policy administration API is specified, including proposal, approval and activation operations. |
| C5 — tests cannot fail meaningfully against an empty repository | Isolated, synthetic-data-only vulnerable fixtures are expressly permitted for exploit reproduction. Hardened contract tests must fail for meaningful missing behaviour, not merely import errors. |
| C6 — incomplete data model | Tenant identifiers, correlation and degradation fields, transition history, and audit-chain fields are added. |
| C7 — incomplete threat severity | Every STRIDE threat is assigned an initial severity in `threat-model.md` v1.0.1. |

This revision also defines initial engineering defaults. Defaults are not provider requirements and must be configurable where specified.

**Approval rule:** The status remains PROPOSED until independent review is complete and the founder explicitly approves both v1.0.2 documents. Claude Code must not begin Phase 1 until that approval is recorded in the repository.

# 1. PURPOSE

FICSOC-Pulse-Telemetry is a low-latency behavioural fraud detection, security telemetry and payment-event reconciliation middleware for Ghanaian financial institutions and payment service providers.

It is designed to support activity involving:
- Mobile Money channels, including MTN MoMo, Telecel Cash and ATMoney where provider contracts permit integration.
- USSD sessions.
- GhIPSS Instant Pay (GIP).
- GhQR.
- Bank and PSP transaction APIs.
- Agent and merchant payment interfaces.

The service detects suspicious distributed behaviour, produces explainable deterministic risk decisions, observes payment lifecycle evidence, reconciles ambiguous provider outcomes, and produces auditable incident evidence.

It is not:
- A banking core or general ledger.
- A payment processor.
- A source of truth for customer balances.
- A substitute for the institution's fraud operations function.
- A guarantee that an external payment has been blocked.
- An official FICSOC connection or certification.

# 2. SCOPE AND SYSTEM BOUNDARIES

## 2.1 Included

1. Authenticated event ingestion and normalization.
2. Privacy-preserving behavioural identity correlation.
3. Redis-backed distributed sliding-window detection.
4. Deterministic fraud policy evaluation.
5. Provider webhook verification adapters.
6. Payment lifecycle observation.
7. Provider-specific Transaction Status Query (TSQ) reconciliation.
8. Append-only decision, transition and audit evidence.
9. FICSOC incident packaging and delivery adapter.
10. Health, latency, capacity and detection metrics.
11. Tenant isolation and role-based administrative controls.

## 2.2 Excluded

1. Actual debit or credit posting.
2. Modification of customer balances.
3. Automatic payment initiation or retry after an ambiguous outcome.
4. Autonomous reversal of settled financial transactions.
5. AI-generated authorization decisions.
6. AI-controlled state transitions.
7. Unapproved production penetration testing.
8. Assumed provider APIs, signature schemes, TSQ semantics or FICSOC endpoints.

# 3. NORMATIVE LANGUAGE

`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT` and `MAY` are normative requirements.

A deviation from a MUST/MUST NOT requirement requires a specification amendment and explicit founder approval. Claude Code may not waive or reinterpret requirements.

## 3.1 Document hierarchy

1. `CLAUDE.md` — permanent project constitution: roles, authority boundaries, phase gates and absolute prohibitions.
2. `SPEC.md` — normative system requirements.
3. `threat-model.md` — normative threats, controls and verification obligations.
4. `CLAUDE-IMPLEMENTATION-PROMPT.md` — subordinate implementation-workflow directive. It may add workflow detail and stricter checks. It MUST NOT relax, reinterpret or override documents 1–3.

Documents 1–3 are jointly authoritative. If they conflict, work MUST stop and an architect ruling MUST be requested. No document takes effect until it is founder-approved.

# 4. CONSTITUTIONAL ENGINEERING REQUIREMENTS

## FPT-C01 — Monetary precision

All monetary amounts, balances, fees and monetary thresholds MUST use integer minor units. For GHS, the unit is pesewas.

Example: GHS 100.00 = `10000` pesewas.

Floating-point arithmetic MUST NOT be used for monetary representation, comparison, thresholding, persistence or serialization. Decimal values received from external interfaces must be parsed using exact decimal-string logic and converted to integer pesewas only after currency-specific validation.

## FPT-C02 — Deterministic enforcement

Probabilistic models MAY provide signals or features. They MUST NOT authorize transactions, mutate ledger state, settle payments, override a deterministic block, or bypass policy gates.

All enforcement outcomes MUST be produced by a deterministic, versioned policy engine.

## FPT-C03 — Concurrency

Every shared mutable PostgreSQL transaction-observation record MUST be protected by row-level locking (`SELECT ... FOR UPDATE`), serializable transactions, or a rigorously implemented versioned compare-and-swap.

Redis velocity updates MUST be atomic, using Lua scripts or an equivalent atomic primitive.

## FPT-C04 — Idempotency

Every event and provider callback MUST have a stable idempotency identity. Duplicate delivery MUST NOT create duplicate logical events, transitions, decisions or incident submissions.

## FPT-C05 — Terminal-state integrity

A transaction whose provider outcome is definitively confirmed as `FAILED` MUST remain `FAILED` permanently. `FAILED` is a terminal state with no outgoing transitions. It MUST NEVER become `SETTLED` or `RECONCILIATION_REQUIRED`, whether directly, through a reconciliation case, or by manual resolution.

A contradictory later provider signal against a `FAILED`, `SETTLED` or `REVERSED` transaction MUST create a separate, immutable reconciliation exception case (§11.4) and preserve both observations. It MUST NOT change the transaction's state or rewrite its transition history.

A transaction in `SETTLED` MUST NOT return to `PENDING_PROVIDER` or `RECONCILIATION_REQUIRED`. A reversal is a separate, evidenced transition to `REVERSED`. `REVERSED` is terminal.

A timeout, connection reset, missing callback or ambiguous response is not a definitive failure. It MUST remain unresolved until authoritative evidence is obtained.

## FPT-C06 — Privacy

Raw Ghana Card identifiers, MSISDNs, SSNIT identifiers, TINs, account numbers, authentication secrets and provider credentials MUST NOT appear in application logs, Redis keys, metric labels, traces, default incident payloads or external LLM prompts.

Behavioural identities MUST use keyed pseudonymous references. Raw identifiers MUST be minimized at ingestion and discarded as early as practicable.

## FPT-C07 — Fail-closed security

Missing or invalid authentication, tenant mismatch, invalid signatures, expired credentials, unauthorized actions and unavailable mandatory dependencies MUST fail closed.

A dependency failure MUST NOT silently result in `ALLOW`. Where the system cannot safely evaluate a decision, it MUST return `DEGRADED` and invoke the institution's preconfigured handling for the relevant transaction class.

## FPT-C08 — Auditability

Every security decision MUST record:
- Unique decision ID.
- Event ID and correlation ID.
- Institution ID.
- Decision timestamp.
- Outcome.
- Rule-set version.
- Triggered rule identifiers.
- Evidence references.
- Processing duration.
- Degradation reason, where applicable.

Audit records MUST be append-only through application interfaces. Privileged database access MUST be restricted and monitored.

## FPT-C09 — Test-first development

Before production application implementation:
1. Founder-approved specification and threat model MUST exist.
2. Acceptance and adversarial tests MUST be authored.
3. The test suite MUST demonstrate meaningful failures against missing hardened behaviour.
4. Synthetic vulnerable fixtures MAY be created in the isolated test-fixture directory to reproduce specific vulnerabilities.
5. Concurrency and property-based invariants MUST be included.
6. Test traceability MUST map requirements and threats to tests.

# 5. INITIAL ENGINEERING DEFAULTS AND ASSUMPTIONS

These values are initial engineering defaults for the proof implementation, not statutory thresholds or provider requirements.

| Area | Default (v1.0.1, amended v1.0.2) | Rule |
|---|---|---|
| Runtime | Python 3.12+ | Pin exact supported runtime in project metadata and CI |
| Authentication | mTLS service identity plus short-lived JWT claims | Production issuer, audience, algorithm and key policy must be configured |
| Webhook freshness | 300 seconds | Provider adapter may override only with documented provider contract |
| Replay retention | 24 hours | Must be at least the provider's documented replay window; increase where required |
| TSQ attempts | Maximum 8 attempts per reconciliation job | Terminal escalation after budget exhausted; never initiate another payment |
| TSQ backoff | Exponential, base 1 second, cap 5 minutes, full jitter | Provider rate limits take precedence |
| Worker lease | 30 seconds | Renew every 10 seconds; fencing token required |
| Clock skew | 300 seconds, applied to `|occurred_at − received_at|` | Events outside tolerance are excluded from velocity scoring (§7.2). Provider-specific contract may require stricter handling |
| Velocity scoring clock | Server-controlled `received_at` | Not configurable per request; client time never scores windows |
| Metadata limit | 16 KiB serialized per event | Strict allowlist/schema and depth limits |
| Currency | GHS only in v1.0.2 | Other currencies require explicit specification extension |
| Redis windows | 1s, 10s, 60s, 5m, 15m, 60m | Configurable and versioned |
| Thresholds | Test-only synthetic values initially | Production thresholds require institution calibration and approval |
| Incident delivery states (per submission) | QUEUED, SENDING, ACKNOWLEDGED, RETRY_PENDING, FAILED | `ACKNOWLEDGED` requires receiver evidence (§17.3) |
| Incident report states (per incident) | DETECTED, PENDING_REPORT, REPORTED, NOT_REPORTED, CLOSED | `REPORTED` requires receiver evidence (§17.2) |
| Reconciliation case types | AMBIGUOUS_OUTCOME, CONTRADICTORY_EVIDENCE | `origin_state` is mandatory and immutable (§11.4) |
| Incident deduplication | Institution + incident type + rule family + bounded correlation window | Must not merge unrelated customers or unrelated events |
| Pseudonym key rotation | Versioned keys with controlled overlap | Cross-version correlation requires explicit dual-computation during overlap; no raw identity retention merely to preserve continuity |

If an actual provider contract conflicts with a default, the provider contract must be documented in a dedicated adapter decision record and the relevant configuration changed through approved change control. Claude must not fabricate provider semantics.

# 6. REFERENCE ARCHITECTURE

## 6.1 Components

A. Ingestion API  
B. Authentication and tenant-context middleware  
C. Event normalizer  
D. PII minimization and pseudonymization service  
E. Redis behavioural velocity engine  
F. Deterministic risk policy engine  
G. Transaction observation store  
H. Provider webhook verification adapters  
I. TSQ reconciliation worker  
J. Append-only audit event store  
K. Transactional outbox  
L. FICSOC incident adapter  
M. Metrics and operational health service  
N. Policy administration service

## 6.2 Logical detection flow

External channel  
→ Authenticated ingestion  
→ Schema and tenant validation  
→ PII minimization / pseudonymization  
→ Event normalization  
→ Durable event acceptance  
→ Redis behavioural aggregation  
→ Deterministic policy evaluation  
→ Decision audit  
→ Institutional authorization adapter

The payment-observation flow is separate:

Provider callback  
→ Provider-specific verification  
→ Replay/idempotency checks  
→ Durable provider-event observation  
→ Transaction state machine  
→ TSQ reconciliation when required  
→ Audit and exception records  
→ Incident/outbox adapter

The detection path and payment-state path MUST remain logically independent.

## 6.3 Technology baseline

- Python 3.12+
- FastAPI
- PostgreSQL
- Redis 7+
- SQLAlchemy 2.x
- Alembic
- Pydantic 2.x
- pytest
- pytest-asyncio
- Hypothesis
- httpx
- cryptography
- Prometheus-compatible metrics

Dependencies MUST be pinned in a committed lockfile. Production mode MUST NOT silently substitute in-memory security-critical dependencies.

# 7. EVENT CONTRACT

## 7.1 Normalized event

Conceptual schema:

```json
{
  "event_id": "UUID",
  "idempotency_key": "opaque-string",
  "correlation_id": "UUID",
  "institution_id": "UUID-from-authenticated-context",
  "channel": "MOMO|USSD|GIP|GHQR|BANK_API",
  "event_type": "PAYMENT_INITIATED|PAYMENT_ATTEMPT|PAYMENT_RESULT|AUTH_FAILURE|SESSION_CREATED|SESSION_ENDED",
  "occurred_at": "UTC ISO-8601",
  "received_at": "trusted-server UTC timestamp",
  "subject_ref": "keyed-pseudonymous-reference",
  "device_ref": "keyed-pseudonymous-reference",
  "session_ref": "keyed-pseudonymous-reference",
  "network_ref": "keyed-pseudonymous-reference",
  "transaction_ref": "opaque-reference",
  "amount_pesewas": 10000,
  "currency": "GHS",
  "metadata": {}
}
```

Rules:
1. `event_id` MUST be unique.
2. `institution_id` MUST be derived from authenticated context, never trusted from the request body.
3. Amounts MUST be non-negative integers.
4. Currency MUST be `GHS` in this version.
5. Timestamps MUST be timezone-aware.
6. `received_at` MUST be generated by the trusted service.
7. Untrusted metadata MUST NOT override trusted fields.
8. Metadata MUST be allowlisted, size-limited and depth-limited.
9. Raw protected identifiers MUST be transformed before persistence or telemetry emission.
10. `occurred_at` is client-asserted metadata. It MUST be validated against the clock-skew tolerance (§7.2). It MUST NOT replace `received_at` and MUST NOT be used as the velocity scoring clock.

## 7.2 Clock-skew handling (FPT-TS-02)

An event is out of tolerance when `|occurred_at − received_at|` exceeds the configured clock-skew tolerance (default 300 seconds). This applies to timestamps in the past and in the future.

An out-of-tolerance event that otherwise passes authentication, schema and tenant validation:
1. MUST NOT be inserted into, or counted by, any Redis velocity window.
2. MUST be durably recorded as a `BehaviouralEvent` with `velocity_status = EXCLUDED_CLOCK_SKEW` and a bounded `velocity_exclusion_reason` code.
3. MUST produce an append-only audit/security record carrying the event ID, correlation ID, institution ID, the skew magnitude band and the rejection reason, with no raw protected identifiers.
4. MUST increment `fpt_events_rejected_total` with a bounded `reason="clock_skew"` label.
5. MUST NOT receive an `ALLOW` decision on the basis of velocity rules it was never scored against. The exact decision outcome is open item OI-01 (§27).

Out-of-tolerance events MUST NOT be silently accepted as normal events.

# 8. PRIVACY-PRESERVING IDENTITY CORRELATION

The system MAY correlate activity using subject, device, USSD session, transaction-attempt and network pseudonyms.

## 8.1 Pseudonymization

Use HMAC-SHA256 with a secret held in an external secret manager or protected runtime secret facility.

Concept:

```text
HMAC-SHA256(
  institution_scoped_secret_version,
  identity_type || normalized_identity
)
```

Identity types MUST be domain-separated. Plain SHA-256 of phone numbers or Ghana Card identifiers is prohibited.

Pseudonym records MUST include key-version metadata, not key material.

## 8.2 Rotation

- Keys MUST be versioned.
- Rotation MUST be auditable.
- Old and new key versions MAY be used concurrently during a bounded migration window to preserve correlation.
- Dual-computation MUST occur only within the trusted pseudonymization boundary.
- Old keys MUST be retired according to an approved rotation and retention schedule.
- No raw identifier may be retained solely to simplify key rotation.

## 8.3 Cross-tenant correlation

Cross-tenant correlation is disabled by default. Any shared intelligence capability requires documented purpose, legal basis, privacy assessment, institutional authorization and controlled disclosure.

# 9. REDIS BEHAVIOURAL VELOCITY ENGINE

## 9.1 Purpose and dimensions

Detect distributed low-and-slow activity across:
- Subject pseudonym.
- Device pseudonym.
- USSD session cluster.
- Transaction attempt cluster.
- Network pseudonym.
- Channel.
- Institution.
- Time window.
- Amount band.
- Failure-to-success ratios.

## 9.2 Sliding-window algorithm

Use Redis sorted sets. Each member is a unique event ID; the score is the event's server-controlled `received_at` in milliseconds (FPT-TS-01). `occurred_at` MUST NOT be used as a score or to choose a window. Window boundaries are computed from the trusted service clock. Only events with `velocity_status = SCORED` are inserted.

The atomic operation MUST:
1. Remove expired members.
2. Insert the event idempotently.
3. Count entries in the configured window.
4. Retrieve bounded aggregate features.
5. Return measured velocity and rule inputs.
6. Apply expiry.

These operations MUST execute atomically through Lua or an equivalent Redis atomic primitive. Separate client-side `ZADD`, `ZREMRANGEBYSCORE` and `ZCOUNT` calls do not satisfy this requirement.

## 9.3 Redis Cluster

Related keys that must participate in one atomic script MUST use a deliberate shared hash tag so they map to the same Redis Cluster hash slot.

The implementation MUST:
- Compute or verify slot compatibility in tests.
- Avoid assuming cross-slot scripts are atomic.
- Document any operation that is not cluster-atomic.
- Test against a real multi-node cluster before claiming cluster deployment support.

A single-node Redis test does not establish multi-node cluster correctness.

## 9.4 Detection rules

Initial deterministic rules:

- `RULE-SW-001`: excessive failed authentication attempts across related subject pseudonyms.
- `RULE-SW-002`: distributed attempts sharing device or session characteristics.
- `RULE-SW-003`: rotating subject identifiers with a common device fingerprint.
- `RULE-SW-004`: correlated USSD session behaviour.
- `RULE-SW-005`: abnormal transaction velocity across correlated identities.
- `RULE-SW-006`: repeated low-value probing followed by a higher-value attempt.
- `RULE-SW-007`: abnormal failure-to-success ratio in a defined cluster.
- `RULE-SW-008`: distributed activity across multiple network pseudonyms.

A shared IP alone MUST NOT be sufficient for a BLOCK decision. Thresholds MUST be versioned and institution-configurable. Test-only thresholds MUST be conspicuously labelled and MUST NOT be loaded in production mode.

## 9.5 Resource controls

Scripts and input sizes MUST be bounded. Keys MUST include institution namespace and schema version. TTLs, quotas, cardinality limits, memory alarms and backpressure MUST be implemented.

Redis restart, eviction, failover or loss of velocity state MUST NOT silently reset the security posture to `ALLOW`.

# 10. FRAUD DECISION CONTRACT

Allowed outcomes:

- `ALLOW`
- `STEP_UP`
- `REVIEW`
- `BLOCK`
- `DEGRADED`

Every decision MUST include:
- `decision_id`
- `event_id`
- `correlation_id`
- `institution_id`
- `outcome`
- `triggered_rules`
- `rule_set_version`
- `evidence_refs`
- `evaluated_at`
- `latency_us`
- `degradation_reason` (nullable; required for `DEGRADED`)

## 10.1 Evaluation order

The following order is normative:

1. Authenticate caller and establish tenant context. Failure: reject.
2. Validate schema, event identity and trusted fields. Failure: reject.
3. Validate tenant/resource ownership. Failure: reject.
3a. Validate clock skew (§7.2). Out of tolerance: exclude from velocity scoring, record the exclusion, and do not evaluate an `ALLOW` path (outcome per OI-01).
4. Establish health of every dependency required by the applicable policy. If a mandatory dependency is unavailable: return `DEGRADED`; do not evaluate an `ALLOW` path.
5. Evaluate hard-block rules. Match: `BLOCK`.
6. Evaluate mandatory step-up rules. Match: `STEP_UP`.
7. Evaluate human-review rules. Match: `REVIEW`.
8. Evaluate approved normal policy. Only if all required checks succeeded: `ALLOW`.

`DEGRADED` is a system evaluation outcome, not a lower-priority policy decision. It MUST NOT be overridden by a later normal-policy `ALLOW`.

The institution MUST configure handling of `DEGRADED` by transaction class before production deployment. If no explicit handling exists, the integration MUST reject or hold the protected action rather than fail open.

## 10.2 Enforcement evidence

The service MUST distinguish:
1. Threat detected.
2. Decision generated.
3. Block instruction transmitted.
4. Block acknowledged by the institutional enforcement point.

The service MUST NOT claim that a payment was blocked unless the institutional enforcement point returns verifiable acknowledgement.

# 11. PAYMENT OBSERVATION STATE MACHINE

This service observes provider and institutional evidence. It does not post ledger entries.

The model has two separate state machines:
1. The **transaction observation state machine** (§11.1–§11.2). It records the authoritative payment outcome.
2. The **reconciliation case state machine** (§11.4–§11.5). It records ambiguity, contradiction, investigation and resolution.

Opening, progressing or resolving a reconciliation case MUST NOT change transaction state, except where §11.5 expressly permits it for `PENDING_PROVIDER`-origin cases.

## 11.1 Transaction states

| State | Meaning | Terminal |
|---|---|---|
| `PENDING_PROVIDER` | Outcome not yet authoritatively known. | No |
| `RECONCILIATION_REQUIRED` | Outcome ambiguous; an open `AMBIGUOUS_OUTCOME` case with `origin_state = PENDING_PROVIDER` is driving resolution. | No |
| `SETTLED` | Validated authoritative success evidence. | No (reversal only) |
| `FAILED` | Validated definitive provider failure evidence. An ambiguous timeout is never `FAILED`. | **Yes** |
| `REVERSED` | Validated reversal evidence following `SETTLED`. | **Yes** |

## 11.2 Permitted transitions (FPT-SM-01)

The following is the complete set of permitted transaction transitions. Every other transition, including any self-transition that changes the version, MUST be rejected.

| # | From | To | Condition |
|---|---|---|---|
| T1 | `PENDING_PROVIDER` | `SETTLED` | Authoritative success evidence |
| T2 | `PENDING_PROVIDER` | `FAILED` | Authoritative definitive failure evidence |
| T3 | `PENDING_PROVIDER` | `RECONCILIATION_REQUIRED` | Ambiguity policy triggered. Atomically opens an `AMBIGUOUS_OUTCOME` case with `origin_state = PENDING_PROVIDER` |
| T4 | `SETTLED` | `REVERSED` | Separately evidenced, authenticated reversal evidence |
| T5 | `RECONCILIATION_REQUIRED` | `SETTLED` | Resolution of a `PENDING_PROVIDER`-origin case on authoritative evidence (§11.5) |
| T6 | `RECONCILIATION_REQUIRED` | `FAILED` | Resolution of a `PENDING_PROVIDER`-origin case on authoritative evidence (§11.5) |

Explicitly prohibited (non-exhaustive, for test clarity):
- `FAILED` → any state (FPT-SM-02).
- `REVERSED` → any state (FPT-SM-03).
- `SETTLED` → `PENDING_PROVIDER`, `RECONCILIATION_REQUIRED` or `FAILED`.
- `RECONCILIATION_REQUIRED` → `PENDING_PROVIDER` or `REVERSED`.

Removed in v1.0.2 (D-01): `SETTLED → RECONCILIATION_REQUIRED`, `FAILED → RECONCILIATION_REQUIRED`, `REVERSED → RECONCILIATION_REQUIRED`. Contradictory evidence on those states is handled exclusively by exception cases (§11.4).

"Authoritative evidence" means a validated TSQ result or an authenticated, correlated provider callback that the provider's adapter contract classifies as authoritative. A callback body alone is never authoritative (§12).

Every transition MUST be applied under row lock or versioned compare-and-swap. A transition whose expected `state_version` does not match MUST be rejected without effect.

## 11.3 Transition evidence (FPT-SM-04)

Every transition MUST record:
- Transition ID.
- Transaction ID.
- Institution ID.
- Previous state.
- New state.
- Evidence type and reference.
- Provider event reference, where applicable.
- Reconciliation case ID, where applicable (T3, T5, T6).
- Correlation ID.
- Actor type and actor reference.
- Timestamp.
- Reason code.
- Previous and new version.

Transition history is append-only.

## 11.4 Reconciliation cases (FPT-SM-05)

A reconciliation case is a separate, tenant-owned record. Its identifying fields are immutable once created:
- `case_id`, `institution_id`, `transaction_id`.
- `case_type`: `AMBIGUOUS_OUTCOME` or `CONTRADICTORY_EVIDENCE`.
- `origin_state`: the transaction state when the case was opened. One of `PENDING_PROVIDER`, `SETTLED`, `FAILED`, `REVERSED`.
- `origin_state_version`.
- Triggering evidence reference(s).

Case progress and resolution are recorded only as append-only `ReconciliationCaseEvent` records. The current case status is derived from them.

Case opening rules:
1. **Ambiguous outcome.** Timeout, missing callback or ambiguous response on a `PENDING_PROVIDER` transaction, where policy requires reconciliation: open an `AMBIGUOUS_OUTCOME` case with `origin_state = PENDING_PROVIDER` and apply T3 in the same database transaction.
2. **Contradictory evidence.** Authenticated and correlated evidence that contradicts a `SETTLED`, `FAILED` or `REVERSED` transaction: open a `CONTRADICTORY_EVIDENCE` case with `origin_state` equal to the current transaction state. The transaction state, version and history MUST NOT change. Both observations MUST be preserved.
3. Unauthenticated or uncorrelated evidence MUST be rejected (§12) and MUST NOT open a case.
4. Case opening MUST be idempotent per logical evidence item. Duplicate or concurrent delivery of the same contradictory evidence MUST yield exactly one case.

A transaction has at most one open `PENDING_PROVIDER`-origin case. When authoritative sources disagree about a `PENDING_PROVIDER` or `RECONCILIATION_REQUIRED` transaction (for example, TSQ and callback), the disagreement is recorded as a `SOURCE_DISAGREEMENT` case event on that case. If the transaction is still `PENDING_PROVIDER`, the case is opened and T3 applied first. A case carrying an unresolved `SOURCE_DISAGREEMENT` MUST NOT be resolved automatically; it requires manual resolution under §16.3.

## 11.5 Case states and resolution (FPT-SM-06)

Case statuses: `OPEN`, `UNDER_INVESTIGATION`, `RESOLUTION_PROPOSED`, `ESCALATED`, `RESOLVED`.

Permitted case-status transitions:
- `OPEN` → `UNDER_INVESTIGATION` | `RESOLUTION_PROPOSED` | `ESCALATED` | `RESOLVED`.
- `UNDER_INVESTIGATION` → `RESOLUTION_PROPOSED` | `ESCALATED`.
- `ESCALATED` → `UNDER_INVESTIGATION` | `RESOLUTION_PROPOSED`.
- `RESOLUTION_PROPOSED` → `RESOLVED` (approved) | `UNDER_INVESTIGATION` (rejected or withdrawn).
- `RESOLVED` is terminal. A later correction is a new linked case.

`OPEN → RESOLVED` is permitted only for automated resolution of a `PENDING_PROVIDER`-origin case on authoritative evidence (rule A below).

Resolution rules by origin:

**A. `origin_state = PENDING_PROVIDER`**
- MAY resolve with outcome `RESOLVED_SETTLED` or `RESOLVED_FAILED`. This applies T5 or T6, or T1 or T2 if the transaction is still `PENDING_PROVIDER`.
- Permitted only when authoritative evidence supports the outcome, the transaction `state_version` is unchanged since the evidence was evaluated, and, for workers, the fencing token is current.
- MAY be resolved automatically by a `RECONCILIATION_WORKER` on authoritative TSQ evidence, unless the case carries an unresolved `SOURCE_DISAGREEMENT`. It MAY always be resolved manually under §16.3.
- MAY resolve `UNRESOLVED_ESCALATED` when the retry budget is exhausted. The transaction remains `RECONCILIATION_REQUIRED`, and exhaustion never establishes failure.

**B. `origin_state` ∈ {`SETTLED`, `FAILED`, `REVERSED`}**
- MUST NOT change the transaction state, version or transition history under any outcome.
- Permitted outcomes are only:
  - `ORIGINAL_STATE_CONFIRMED`.
  - `CONTRADICTION_UNSUBSTANTIATED`.
  - `REFERRED_FOR_EXTERNAL_CORRECTION`: creates a new linked case. A provider or institutional correction process, if legally and contractually available, never rewrites this transaction.
  - `UNRESOLVED_ESCALATED`.
- MUST be resolved only by two-person manual resolution (§16.3). Automated workers MUST NOT resolve these cases (D-03).
- No outcome, actor or approval may move a `FAILED` transaction to `SETTLED` (FPT-SM-02).

# 12. WEBHOOK SECURITY

Provider callbacks MUST pass:
1. Provider-specific authentication.
2. Signature verification where the provider contract supports it.
3. Constant-time digest comparison for MAC verification.
4. Timestamp freshness checks where supported.
5. Replay protection.
6. Idempotency verification.
7. Schema validation.
8. Tenant and transaction-reference validation.

The system MUST NOT assume that Ghanaian payment providers share a signature format, signing algorithm, header name, timestamp policy or retry behaviour.

Each provider requires a dedicated adapter contract supported by official provider documentation or an authorized sandbox specification.

Invalid signatures MUST be rejected and recorded as security telemetry. A callback saying `SUCCESSFUL` MUST NOT independently establish settlement without authenticity, correlation and state-transition validation.

# 13. TSQ RECONCILIATION

## 13.1 Purpose

Resolve ambiguous outcomes caused by network interruptions, provider timeouts, delayed or missing callbacks, duplicate callbacks and provider/institution disagreement.

## 13.2 Workflow

1. Select eligible observations: transactions in `PENDING_PROVIDER` or `RECONCILIATION_REQUIRED` with an open `PENDING_PROVIDER`-origin case. Workers MUST NOT select or resolve cases whose `origin_state` is `SETTLED`, `FAILED` or `REVERSED`.
2. Acquire a distributed lease.
3. Obtain a monotonically increasing fencing token.
4. Read and lock or version-check the transaction observation.
5. Query the provider's authoritative status endpoint through its adapter.
6. Validate authentication, response integrity and correlation.
7. Normalize the provider response into a typed result.
8. Apply only a permitted state transition (§11.2) and case resolution (§11.5 rule A). Evidence contradicting a `SETTLED`, `FAILED` or `REVERSED` transaction opens a `CONTRADICTORY_EVIDENCE` case and changes no transaction state.
9. Append immutable evidence and audit events.
10. Emit exception or incident records where required.
11. Retry according to bounded policy, provider rate limits and the retry budget.

## 13.3 Retry defaults

- Maximum 8 attempts per reconciliation job.
- Exponential backoff beginning at 1 second.
- Backoff cap of 5 minutes.
- Full jitter.
- Provider rate limits take precedence.
- Exhausted retry budget records `UNRESOLVED_ESCALATED` on the case and escalates to human operations. It does not establish failure, and the transaction remains `RECONCILIATION_REQUIRED`.
- TSQ timeout never triggers a new payment initiation.

## 13.4 Lease defaults

- Initial lease TTL: 30 seconds.
- Renewal interval: 10 seconds.
- Each lease acquisition increments a fencing token.
- Every commit MUST validate the current fencing token and transaction version.
- An expired worker MUST NOT commit even if its network request later returns.

## 13.5 State handling

A provider query timeout or unavailable response is not authoritative failure. Stale query results MUST NOT overwrite newer evidence. Conflicting evidence MUST create a reconciliation exception case (§11.4). Provider-specific rate limits MUST be respected.

A `RECONCILIATION_WORKER` identity is scoped to one institution and to automated operations. It MUST NOT propose or approve manual resolutions, administer policies or act on another institution's records.

# 14. DATA MODEL

All tenant-owned entities MUST carry `institution_id` or have an enforced, unambiguous tenant ownership path. For security-sensitive evidence, case, approval and worker records, explicit `institution_id` is required.

## 14.1 Institution

- `institution_id`
- `name`
- `status`
- `policy_version`
- `created_at`

## 14.2 BehaviouralEvent

- `event_id`
- `institution_id`
- `correlation_id`
- `idempotency_key`
- `event_type`
- `channel`
- `subject_ref`
- `device_ref`
- `session_ref`
- `network_ref`
- `occurred_at` (client-asserted, validated metadata)
- `received_at` (server-controlled; velocity scoring clock)
- `velocity_status`: `SCORED` | `EXCLUDED_CLOCK_SKEW`
- `velocity_exclusion_reason` (bounded code; null when `SCORED`)
- `event_payload_hash`

## 14.3 RiskDecision

- `decision_id`
- `event_id`
- `institution_id`
- `correlation_id`
- `outcome`
- `rule_set_version`
- `triggered_rules`
- `evidence_refs`
- `latency_us`
- `evaluated_at`
- `degradation_reason`
- `created_at`

## 14.4 TransactionObservation

- `transaction_id`
- `institution_id`
- `provider`
- `provider_reference`
- `idempotency_key`
- `correlation_id`
- `amount_pesewas`
- `currency`
- `state`
- `state_version`
- `created_at`
- `updated_at`

## 14.5 ProviderEvent

- `provider_event_id`
- `institution_id`
- `provider`
- `provider_reference`
- `idempotency_key`
- `signature_valid`
- `payload_hash`
- `received_at`
- `processing_status`
- `correlation_id`

Raw provider payload storage is prohibited by default. If a documented integration requirement makes retention necessary, it requires separate approval, encryption, access controls, minimization and a retention schedule. The default record stores a payload hash and allowlisted normalized fields.

## 14.6 TransactionTransition

- `transition_id`
- `institution_id`
- `transaction_id`
- `case_id` (nullable; required for T3, T5, T6)
- `correlation_id`
- `previous_state`
- `new_state`
- `evidence_type`
- `evidence_ref`
- `actor_type`
- `actor_ref`
- `reason_code`
- `previous_version`
- `new_version`
- `created_at`

## 14.7 ReconciliationCase (immutable)

- `case_id`
- `institution_id`
- `transaction_id`
- `case_type`: `AMBIGUOUS_OUTCOME` | `CONTRADICTORY_EVIDENCE`
- `origin_state`: `PENDING_PROVIDER` | `SETTLED` | `FAILED` | `REVERSED`
- `origin_state_version`
- `triggering_evidence_refs`
- `evidence_idempotency_key` (unique per institution; enforces one case per logical evidence item)
- `linked_case_id` (nullable)
- `correlation_id`
- `opened_by_actor_type`
- `opened_by_actor_ref`
- `created_at`

No column of this record may be updated after insertion.

## 14.8 ReconciliationCaseEvent (append-only)

- `case_event_id`
- `institution_id`
- `case_id`
- `sequence`
- `previous_status`
- `new_status`
- `resolution_outcome` (nullable)
- `evidence_refs`
- `proposal_id` (nullable)
- `actor_type`
- `actor_ref`
- `reason_code`
- `created_at`

## 14.9 ManualResolutionProposal

- `proposal_id`
- `institution_id`
- `case_id`
- `proposed_outcome`
- `target_transaction_state` (nullable; only for `PENDING_PROVIDER`-origin cases)
- `expected_state_version`
- `reason_code`
- `rationale` (human-readable; free text MUST NOT contain raw protected identifiers and MUST be scanned)
- `evidence_refs`
- `proposer_ref`
- `approver_ref` (nullable until decided)
- `decision`: `PENDING` | `APPROVED` | `REJECTED` | `WITHDRAWN`
- `approval_nonce` (single-use)
- `created_at`
- `decided_at`

## 14.10 ReconciliationAttempt

- `reconciliation_id`
- `institution_id`
- `transaction_id`
- `case_id` (nullable)
- `provider_query_reference`
- `worker_id`
- `lease_id`
- `fencing_token`
- `attempt_number`
- `result`
- `result_evidence_ref`
- `created_at`

## 14.11 PolicyVersion

- `policy_id`
- `institution_id`
- `version`
- `content_hash` (canonical serialization)
- `status`: `DRAFT` | `SUBMITTED` | `APPROVED` | `ACTIVE` | `SUPERSEDED` | `REJECTED`
- `proposer_ref`
- `created_at`

Content is immutable from `SUBMITTED` onward. Any change creates a new version.

## 14.12 PolicyApproval

- `approval_id`
- `institution_id`
- `policy_id`
- `approved_content_hash`
- `approver_ref`
- `approval_nonce` (single-use)
- `consumed_by_activation_id` (nullable)
- `created_at`

## 14.13 PolicyActivation

- `activation_id`
- `institution_id`
- `policy_id`
- `approval_id`
- `activator_ref`
- `previous_active_policy_id`
- `created_at`

## 14.14 AuditEvent

- `audit_id`
- `institution_id`
- `correlation_id`
- `actor_type`
- `actor_ref`
- `action`
- `resource_type`
- `resource_ref`
- `previous_state`
- `new_state`
- `evidence_hash`
- `previous_chain_hash`
- `event_hash`
- `chain_sequence`
- `created_at`

Hash-chain writes MUST be serialized per institution or use an equivalent concurrency-safe sequencing design. Hashes MUST be calculated over a canonical, versioned serialization. Hash chaining detects modification only when the trusted chain head is protected; periodic external anchoring or independently controlled immutable storage SHOULD be used. Do not claim tamper-proofing solely because a hash field exists.

## 14.15 FicsocIncident

- `incident_id`
- `institution_id`
- `incident_type`
- `severity`
- `first_observed_at`
- `last_observed_at`
- `correlation_id`
- `evidence_bundle_ref`
- `report_status`: `DETECTED` | `PENDING_REPORT` | `REPORTED` | `NOT_REPORTED` | `CLOSED`
- `reported_at` (nullable)
- `report_evidence_ref` (nullable; required when `REPORTED`)
- `created_at`
- `updated_at`

## 14.16 IncidentSubmission

- `submission_id`
- `institution_id`
- `incident_id`
- `channel`: `ADAPTER` | `MANUAL_EXPORT`
- `outbox_id` (nullable for `MANUAL_EXPORT`)
- `export_schema_version`
- `evidence_bundle_hash`
- `delivery_status`: `QUEUED` | `SENDING` | `ACKNOWLEDGED` | `RETRY_PENDING` | `FAILED`
- `attempt_count`
- `receiver_acknowledgement_ref` (nullable; required when `ACKNOWLEDGED`)
- `recorded_by_ref` (for `MANUAL_EXPORT`)
- `created_at`
- `updated_at`

# 15. TENANT ISOLATION AND AUTHORIZATION

## 15.1 Authentication

Service-to-service requests MUST authenticate using mTLS service identity and short-lived JWT authorization claims. JWT validation MUST enforce signature algorithm allowlists, issuer, audience, expiry, not-before and key rotation. No `none` algorithm or caller-selected algorithm is permitted.

Provider callbacks use their provider-specific authentication contract and are not authenticated merely by the internal JWT mechanism.

## 15.2 Initial roles

- `INGEST_SERVICE`: submit events within its institution scope.
- `PROVIDER_ADAPTER`: submit verified provider events within its institution scope.
- `FRAUD_ANALYST`: read authorized decisions, cases and incidents; cannot alter production policies, transaction state or cases.
- `RECONCILIATION_WORKER`: perform bounded automated reconciliation and resolve only `PENDING_PROVIDER`-origin cases on authoritative evidence; cannot override state-machine invariants, propose or approve manual resolutions, or administer policy.
- `RECONCILIATION_OPERATOR`: request automated reconciliation; open investigation on cases; propose manual case resolutions; cannot approve any proposal.
- `RECONCILIATION_APPROVER` (new in v1.0.2): approve or reject manual resolution proposals proposed by a different identity; cannot propose a resolution for approval by themselves.
- `POLICY_EDITOR`: create and submit policy versions; cannot approve or activate any version they proposed.
- `POLICY_APPROVER`: after independent review, approve and separately activate submitted policy versions proposed by a different identity.
- `INCIDENT_REPORTER` (new in v1.0.2, D-05): authorize incident submission, record controlled manual submissions and their receiver evidence, and record a `NOT_REPORTED` determination with reason.
- `SECURITY_AUDITOR`: read audit evidence; cannot modify it.
- `INSTITUTION_ADMIN`: manage institution-scoped identities and role grants, subject to separation-of-duties controls. Cannot grant roles to itself. Every grant and revocation is audited.
- `PLATFORM_OPERATOR`: operate service infrastructure; no default permission to read customer-level data or bypass tenant boundaries.

Roles are scoped to an institution unless explicitly designated platform-level. Least privilege is mandatory.

## 15.3 Separation-of-duties rules (FPT-AZ-02)

The following are enforced per action, by authenticated identity and not by role name alone:

| Control | Rule |
|---|---|
| Policy approval | `approver_ref ≠ proposer_ref` of that policy version |
| Policy activation | `activator_ref ≠ proposer_ref`; activator holds `POLICY_APPROVER`; activation consumes a valid, unconsumed approval of the exact content hash |
| Manual case resolution | `approver_ref ≠ proposer_ref` of that proposal; proposer holds `RECONCILIATION_OPERATOR`; approver holds `RECONCILIATION_APPROVER` |
| Role grants | Grantor ≠ grantee |

Whether one identity may hold both proposing and approving roles for the same function is open item OI-02 (§27). Until it is ruled on, per-action identity distinctness above is mandatory in all cases.

## 15.4 Tenant enforcement

Tenant identity MUST derive from authenticated service context. Application queries MUST include tenant scope. PostgreSQL row-level security SHOULD be used as defence in depth. Tests MUST attempt cross-tenant access with valid identifiers belonging to another institution.

# 16. POLICY ADMINISTRATION AND TWO-PERSON CONTROL

## 16.1 API

Protected administrative endpoints:

- `POST /v1/admin/policies` — create a draft policy version (`POLICY_EDITOR`).
- `GET /v1/admin/policies/{policy_id}` — retrieve an authorized policy version.
- `POST /v1/admin/policies/{policy_id}/submit` — submit a draft for approval (`POLICY_EDITOR`).
- `POST /v1/admin/policies/{policy_id}/approve` — approve a submitted version (`POLICY_APPROVER`, not the proposer).
- `POST /v1/admin/policies/{policy_id}/activate` — activate an approved version (`POLICY_APPROVER`, not the proposer).
- `GET /v1/admin/policies/{policy_id}/audit` — retrieve policy change evidence.

Every operation MUST enforce tenant scope and role authorization. Unknown or unauthorized resources MUST NOT leak cross-tenant existence. Unauthorized operations on an authorized-visible resource return HTTP 403.

## 16.2 Two-person policy approval and activation (FPT-PA-01, FPT-PA-02)

Policy version lifecycle: `DRAFT` → `SUBMITTED` → `APPROVED` → `ACTIVE` → `SUPERSEDED`; `SUBMITTED` → `REJECTED`.

Production policy activation requires:
- An authenticated proposer with `POLICY_EDITOR`.
- Independent review and approval by a distinct authenticated identity with `POLICY_APPROVER`, bound to the exact immutable version and content hash.
- A separate activation operation by an authenticated identity with `POLICY_APPROVER` that is not the proposer. The activator MAY be the approver.
- A valid, unconsumed single-use approval reference. Activation consumes it.
- Separate audit events for proposal (submit), approval and activation. Approval and activation MUST NOT be combined into one operation or one audit event.

The proposer MUST NOT approve or activate their own policy version. Submitted content is immutable. A content change creates a new version, which requires a new approval.

Rollback means re-activating a previously approved version. It requires a fresh approval under the same rules, because approval references are single-use (D-07). Every activation MUST alert security monitoring.

## 16.3 Exceptional manual reconciliation (FPT-RC-03)

Manual case resolution requires:
- A `ManualResolutionProposal` by an authorized `RECONCILIATION_OPERATOR`.
- Approval by a distinct, independently authorized `RECONCILIATION_APPROVER`.
- A mandatory reason code and human-readable rationale.
- Authoritative evidence references.
- A resolution outcome permitted for the case's `origin_state` (§11.5).
- For `PENDING_PROVIDER`-origin cases, a target transaction state that is state-machine-valid, plus `expected_state_version` and lease/fencing checks at commit.
- Separate immutable audit events for proposal, approval or rejection, and resolution.

Neither proposer nor approver may bypass the permanent `FAILED`-to-`SETTLED` prohibition. No manual resolution of a case originating from `SETTLED`, `FAILED` or `REVERSED` may change transaction state.

# 17. FICSOC INCIDENT EMITTER

The emitter supports incident classification, severity, detection times, affected service/channel, pseudonymous references, evidence references, triggered rules, mitigation status, incident owner, report status, delivery state and acknowledgement.

Adapter interface:

```text
FicsocReporter:
    submit_incident()
    check_delivery_status()
    retrieve_acknowledgement()
```

Do not invent an unofficial FICSOC API, schema or endpoint.

Until an approved reporting interface and schema are supplied, support:
- Versioned JSON export.
- Signed evidence bundles.
- Controlled manual submission.
- Delivery audit trail.

Use a transactional outbox. Deduplication MUST be tenant-scoped and must not merge unrelated subjects merely because they triggered the same rule.

## 17.1 Two separate lifecycles

1. **Report status** (per `FicsocIncident`): whether the incident has been reported to the receiving authority.
2. **Delivery status** (per `IncidentSubmission`): the transport state of one submission attempt series.

Delivery status never implies report status on its own. Report status changes only under §17.2.

## 17.2 Report status (FPT-IN-01, FPT-IN-02)

| Status | Meaning |
|---|---|
| `DETECTED` | Incident created from evidence; not yet authorized for reporting. |
| `PENDING_REPORT` | Submission authorized by an `INCIDENT_REPORTER`; evidence bundle sealed and hashed; at least one `IncidentSubmission` exists. |
| `REPORTED` | Receiver evidence confirms the receiving authority received the submission. |
| `NOT_REPORTED` | Authorized determination that the incident will not be reported, with reason code. |
| `CLOSED` | Incident handling complete. |

Permitted transitions:
- `DETECTED` → `PENDING_REPORT` | `NOT_REPORTED`.
- `PENDING_REPORT` → `REPORTED`.
- `PENDING_REPORT` → `NOT_REPORTED`, only by `INCIDENT_REPORTER` with reason, and only if no submission is `ACKNOWLEDGED`.
- `REPORTED` → `CLOSED`.
- `NOT_REPORTED` → `CLOSED`.

`REPORTED` is irreversible. Supplementary information after `REPORTED` is a new `IncidentSubmission` linked to the same incident and does not change report status.

`PENDING_REPORT` → `REPORTED` is permitted only when one of the following is true:
- An `ADAPTER` submission reaches `ACKNOWLEDGED` with a `receiver_acknowledgement_ref` retrieved from the receiver through an approved interface.
- A `MANUAL_EXPORT` submission is recorded by an `INCIDENT_REPORTER` with receiver evidence, such as a receiver-issued reference.

`reported_at` and `report_evidence_ref` MUST be set from that evidence. Queueing, sending, HTTP 2xx without receiver acknowledgement semantics, or export file generation MUST NOT set `REPORTED`.

No approved FICSOC interface exists in v1.0.2. Therefore `REPORTED` is reachable only through the manual path.

## 17.3 Delivery status (FPT-IN-03)

Per `IncidentSubmission`: `QUEUED` → `SENDING` → `ACKNOWLEDGED` | `RETRY_PENDING` | `FAILED`; `RETRY_PENDING` → `SENDING`.

- `ACKNOWLEDGED` requires `receiver_acknowledgement_ref`.
- `FAILED` (retry budget exhausted or permanent rejection) leaves report status at `PENDING_REPORT`, increments `fpt_incident_delivery_failures_total`, and escalates to operations.
- Duplicate delivery of one submission MUST be idempotent at the receiver interface where supported, and MUST NOT create duplicate logical submissions on our side.

# 18. API CONTRACT

Initial endpoints:

- `POST /v1/events`
- `POST /v1/provider-events/{provider}`
- `GET /v1/transactions/{transaction_id}`
- `POST /v1/transactions/{transaction_id}/reconcile` — request automated TSQ reconciliation (`RECONCILIATION_OPERATOR`). It MUST NOT accept a target state and MUST NOT change state directly.
- `GET /v1/reconciliation-cases/{case_id}`
- `POST /v1/reconciliation-cases/{case_id}/proposals` — propose a manual resolution (`RECONCILIATION_OPERATOR`).
- `POST /v1/reconciliation-cases/{case_id}/proposals/{proposal_id}/approve` (`RECONCILIATION_APPROVER`, not the proposer).
- `POST /v1/reconciliation-cases/{case_id}/proposals/{proposal_id}/reject` (`RECONCILIATION_APPROVER`).
- `GET /v1/decisions/{decision_id}`
- `GET /v1/incidents/{incident_id}`
- `POST /v1/incidents/{incident_id}/authorize-submission` (`INCIDENT_REPORTER`).
- `POST /v1/incidents/{incident_id}/manual-submissions` — record a manual submission and receiver evidence (`INCIDENT_REPORTER`).
- `GET /health/live`
- `GET /health/ready`
- `GET /metrics`

Administrative policy endpoints are specified in §16. Endpoints added in v1.0.2 are derived amendment D-06.

Manual reconciliation endpoints MUST require distinct privileged permissions, a reason and two-person approval.

Public-facing endpoints MUST NOT expose raw internal provider payloads or protected identifiers.

# 19. PERFORMANCE REQUIREMENTS

Engineering target: isolated local fraud evaluation p99 below 50 ms under the declared benchmark workload.

End-to-end middleware latency MUST be measured separately. Provider TSQ calls MUST NOT run synchronously in the fraud-decision path.

Benchmarks MUST disclose:
- Hardware and CPU.
- Memory.
- Redis topology and configuration.
- PostgreSQL configuration.
- Dataset size and distribution.
- Concurrent clients.
- Warm-up period.
- Sample count.
- p50, p95 and p99.
- Throughput.
- Error rate.
- Dropped-event count.
- Dependency latency.

No performance claim is accepted without reproducible evidence. The 50 ms figure is an engineering target, not a representation of a statutory BoG threshold.

# 20. OBSERVABILITY

Required metrics:

- `fpt_events_received_total`
- `fpt_events_rejected_total`
- `fpt_risk_decisions_total`
- `fpt_risk_decision_latency_seconds`
- `fpt_swarm_clusters_detected_total`
- `fpt_provider_signature_failures_total`
- `fpt_duplicate_events_total`
- `fpt_reconciliation_attempts_total`
- `fpt_reconciliation_exceptions_total`
- `fpt_reconciliation_latency_seconds`
- `fpt_incident_delivery_failures_total`
- `fpt_dependency_degraded_total`

Labels MUST be bounded categorical values. Never use MSISDN, Ghana Card ID, account number, session ID, transaction ID, raw IP or other high-cardinality/customer-identifying values as metric labels.

Logs MUST use structured allowlisted fields and must not contain secrets or raw protected identifiers.

# 21. SECURITY AND OPERATIONAL REQUIREMENTS

- TLS for service communications.
- mTLS for internal service identity.
- Least-privilege service identities.
- Secrets from an approved secret manager or protected runtime secret facility.
- No secrets in Git or test output.
- No raw PII in logs.
- Database encryption at rest where supported and configured.
- Redis network isolation and ACLs.
- MFA for privileged human access at the institutional boundary.
- Append-only application audit interface.
- Retention and deletion schedules approved for the processing purpose.
- Backup and restore verification.
- Dependency vulnerability scanning.
- SAST, DAST and dependency security testing.
- Security monitoring and documented incident response.
- Production configuration validation at startup.

# 22. TESTING AND ACCEPTANCE

The implementation MUST provide:
- Unit tests.
- Integration tests.
- Real Redis atomicity tests.
- PostgreSQL concurrency tests.
- Hypothesis property-based tests.
- Security and adversarial tests.
- Failure-injection tests.
- Performance tests.
- Multi-tenant isolation tests.
- Migration and backup/restore tests.

## 22.1 Mandatory invariants

Invariant numbers 1–17 are retained from v1.0.1 for traceability stability. Amended text is marked [v1.0.2].

1. [v1.0.2] `FAILED` is terminal. It never becomes `SETTLED`, `RECONCILIATION_REQUIRED` or any other state, whether directly, through a reconciliation case or by manual resolution.
2. [v1.0.2] `REVERSED` is terminal. It never becomes `SETTLED` or any other state.
3. Duplicate provider events never create duplicate logical transitions.
4. Unauthorized tenants cannot access another tenant's records.
5. Invalid signatures never create a settlement observation.
6. Monetary amounts are integers in pesewas.
7. Timeout never becomes authoritative failure without provider evidence.
8. Redis velocity updates remain correct under concurrent operations.
9. Every accepted event is durably processed or explicitly recoverable.
10. No raw protected identifier appears in prohibited outputs.
11. A stale reconciliation worker cannot commit after losing fencing authority.
12. Every decision identifies its rule-set version.
13. Mandatory dependency failure never silently returns `ALLOW`.
14. [v1.0.2] A policy proposer can neither approve nor activate their own policy version.
15. [v1.0.2] A manual-resolution proposer cannot approve their own proposal. Every approver holds `RECONCILIATION_APPROVER`.
16. Audit chain sequencing is concurrency-safe and verifiable.
17. [v1.0.2] No submission is `ACKNOWLEDGED` and no incident is `REPORTED` without receiver evidence.
18. [new] Contradictory evidence against a `SETTLED`, `FAILED` or `REVERSED` transaction never changes its state, version or transition history, and creates exactly one exception case per logical evidence item.
19. [new] Every reconciliation case carries an immutable `origin_state`. Only cases with `origin_state = PENDING_PROVIDER` can change transaction state.
20. [new] Automated workers never resolve cases originating from `SETTLED`, `FAILED` or `REVERSED`.
21. [new] Velocity window membership is determined only by server-controlled `received_at`. Client-supplied `occurred_at` never changes window membership or counts.
22. [new] Events outside the clock-skew tolerance never enter a velocity window, never receive a velocity-based `ALLOW`, and are preserved with their rejection reason in the security/audit trail.
23. [new] Policy approval and activation are separate operations and separate audit events. An approval is bound to a content hash and consumed by exactly one activation.
24. [new] Reconciliation case records are immutable, and case events are append-only.

`SUM(debits) == SUM(credits)` is not an invariant of this middleware because it is not a general ledger. It belongs in the ledger reference repository.

## 22.2 Concurrency stress tests

Minimum:
- 25 simultaneous attempts against the same transaction.
- 100 concurrent duplicate provider callbacks.
- 100 concurrent velocity events across correlated pseudonymous identities.
- 25 concurrent reconciliation attempts against one transaction.
- Concurrent audit-chain append attempts for the same institution.
- Stale worker commit after lease expiry and reacquisition.
- [new] 100 concurrent deliveries of the same contradictory success evidence against a `FAILED` transaction: exactly one case, with the transaction unchanged.
- [new] Concurrent activation attempts consuming one approval: exactly one activation.
- [new] Concurrent approval of one manual-resolution proposal by multiple approvers: exactly one decision.

Use `asyncio.Barrier` or an equivalent explicit synchronization primitive. Tests MUST inspect durable state after all workers complete. Sleeps alone do not establish concurrency.

## 22.3 Property-based tests

Hypothesis MUST generate event sequences, duplicate callbacks, invalid transitions, integer amounts, `occurred_at`/`received_at` pairs including out-of-tolerance skew, tenant identifiers, provider status disagreements, case origin states and resolution attempts, lease/fencing sequences, policy proposal/approval/activation sequences and incident delivery/acknowledgement sequences.

Prove all applicable invariants in §22.1.

## 22.4 Test-first fixture rules

The test suite MAY include intentionally vulnerable reference fixtures only under `tests/fixtures/vulnerable/`.

They MUST:
- Use synthetic data only.
- Be clearly labelled as intentionally vulnerable.
- Be excluded from production packages and runtime imports.
- Never be exposed by an API or deployment artifact.
- Contain no real credentials, real PII or live provider endpoints.
- Be used only to demonstrate that a specific exploit can reproduce.
- Be paired with hardened contract tests that assert the exploit is rejected by the production implementation.

A vulnerability-reproduction test may PASS when it successfully demonstrates the weakness in the vulnerable fixture. The corresponding hardened acceptance test MUST fail meaningfully before the hardened implementation exists and pass after it is implemented. Import errors, collection failures, missing dependencies or unconfigured services do not count as meaningful security-test failures.

## 22.5 Acceptance conditions

Reject implementation if:
- Any mandatory invariant fails.
- A mandatory test is skipped without approved justification.
- A security test is satisfied only by a mock that bypasses the property.
- Tenant isolation is incomplete.
- Raw PII or secrets are exposed.
- Redis failure silently permits protected actions.
- Provider-specific behaviour is fabricated.
- A stale worker can commit.
- Two-person approval can be bypassed.
- A contradiction case changes `SETTLED`, `FAILED` or `REVERSED` transaction state.
- Client time influences velocity window membership.
- An incident is represented as `REPORTED` without receiver evidence.
- Performance claims lack reproducible evidence.

# 23. DEPLOYMENT MODES

- `DEVELOPMENT`: local development dependencies.
- `TEST`: isolated dependencies and deterministic synthetic fixtures.
- `STAGING`: explicitly authorized institutional staging.
- `PRODUCTION`: persistent database, authenticated Redis, approved policies, managed secrets, monitoring, operational ownership and tested rollback.

Production startup MUST fail if mandatory security configuration is absent. Test-only thresholds and vulnerable fixtures MUST NOT be included or activated in production.

# 24. REQUIRED REPOSITORY DOCUMENTS

- `README.md`
- `CLAUDE.md`
- `SPEC.md`
- `threat-model.md`
- `SECURITY.md`
- `PRIVACY.md`
- `API.md`
- `OPERATIONS.md`
- `INCIDENT-RESPONSE.md`
- `RECONCILIATION-RUNBOOK.md`
- `PERFORMANCE.md`
- `CHANGELOG.md`
- `TEST-TRACEABILITY.md`

# 25. VERSIONING AND CHANGE CONTROL

Any change affecting transaction states, privacy, policy precedence, provider authentication, reconciliation, tenant isolation, audit integrity, two-person controls or test acceptance requires a documented specification amendment and founder approval before implementation.

Provider adapters MUST have separate versioned contracts. A provider-specific assumption MUST NOT be generalized to other providers.

# 26. FINAL ACCEPTANCE

Production-readiness is not established by a successful local demonstration.

Acceptance requires:
1. Founder-approved specification and threat model.
2. Locked test suite and traceability.
3. Implementation traceability.
4. Passing security, concurrency and property tests.
5. Independent code audit.
6. Reproducible performance evidence.
7. Privacy and retention review.
8. Provider sandbox/integration validation.
9. Deployment, backup, restore and rollback evidence.
10. Institutional authorization integration validation.
11. Operational ownership and incident procedures.
12. Controlled pilot sign-off.

# 27. OPEN ITEMS REQUIRING ARCHITECT RULING

| ID | Item | Blocks |
|---|---|---|
| OI-01 | Decision outcome for an event excluded for clock skew (§7.2). Options include rejecting the request with an error response, `REVIEW` with a dedicated rule ID, or `DEGRADED` with `degradation_reason = CLOCK_SKEW`. v1.0.2 fixes only that the outcome is never `ALLOW` on velocity grounds. | Exact assertion in hardened skew tests |
| OI-02 | Whether one identity may simultaneously hold both a proposing role and its matching approving role (`POLICY_EDITOR` + `POLICY_APPROVER`; `RECONCILIATION_OPERATOR` + `RECONCILIATION_APPROVER`). Per-action distinctness (§15.3) applies regardless. | Role-grant tests |
| OI-03 | Confirmation or overruling of derived amendments D-01 to D-09 (§0.1.1). D-01 materially changes the permitted-transition set. | State-machine, API and incident tests |
| OI-04 | Whether skew tolerance is symmetric (past and future, as written), and whether channels with legitimate delayed delivery (for example, offline or batched USSD/agent events) need a class-specific tolerance. | Skew tests; operational false exclusions |
| OI-05 | Whether `SETTLED → REVERSED` remains permitted while a `CONTRADICTORY_EVIDENCE` case with `origin_state = SETTLED` is open. v1.0.2 does not prohibit it; the case keeps its recorded `origin_state_version`. | Case/transition interaction tests |
| OI-06 | Real provider webhook/TSQ contracts and FICSOC reporting interface remain unavailable (external dependency). Synthetic adapters only. | Provider-specific integration acceptance, not test authoring |

# APPENDIX A — REQUIREMENT IDENTIFIER INDEX

Stable identifiers for traceability (D-09). Invariant numbers refer to §22.1; threat IDs refer to `threat-model.md` v1.0.2.

| Requirement ID | Summary | SPEC § | Invariants | Threats |
|---|---|---|---|---|
| FPT-C01 | Integer minor-unit money; no floats | §4 | 6 | T-002 |
| FPT-C02 | Deterministic enforcement; no model-driven mutation | §4 | 12 | T-003, E-002 |
| FPT-C03 | Row lock / serializable / CAS; atomic Redis | §4 | 3, 8 | T-001, T-002 |
| FPT-C04 | Idempotency of events and callbacks | §4 | 3, 18 | S-001, T-002 |
| FPT-C05 | Terminal-state integrity | §4 | 1, 2, 7, 18 | T-002 |
| FPT-C06 | Privacy of protected identifiers | §4 | 10 | I-001, I-003, I-004 |
| FPT-C07 | Fail closed | §4 | 13 | D-004, S-001, S-002 |
| FPT-C08 | Decision auditability | §4 | 12 | R-001 |
| FPT-C09 | Test-first development | §4, §22.4 | — | all Critical/High |
| FPT-EV-01 | Event contract; trusted fields; tenant from context | §7.1 | 4, 6 | S-002, I-001 |
| FPT-TS-01 | `received_at` is the velocity scoring clock | §9.2 | 21 | T-005, D-001 |
| FPT-TS-02 | Out-of-skew events excluded and audited | §7.2 | 22 | T-005, R-001 |
| FPT-PS-01 | Keyed, versioned pseudonymization | §8 | 10 | I-001, I-003, I-004 |
| FPT-VE-01 | Atomic sliding-window script | §9.2 | 8 | T-001 |
| FPT-VE-02 | Cluster hash-tag discipline | §9.3 | 8 | T-001 |
| FPT-VE-03 | Resource bounds; no reset to ALLOW | §9.5 | 13 | D-002, D-004 |
| FPT-DC-01 | Decision contract fields | §10 | 12 | R-001 |
| FPT-DC-02 | Evaluation order; DEGRADED before ALLOW | §10.1 | 13, 22 | D-004 |
| FPT-DC-03 | Enforcement acknowledgement evidence | §10.2 | — | R-001 |
| FPT-SM-01 | Complete permitted transition set | §11.2 | 1, 2 | T-002 |
| FPT-SM-02 | `FAILED` terminal | §11.2 | 1 | T-002, E-001 |
| FPT-SM-03 | `REVERSED` terminal | §11.2 | 2 | T-002 |
| FPT-SM-04 | Append-only transition evidence | §11.3 | 3 | T-002, R-002 |
| FPT-SM-05 | Case creation; immutable `origin_state`; idempotent | §11.4 | 18, 19, 24 | T-002, R-002 |
| FPT-SM-06 | Origin-based case resolution | §11.5 | 19, 20 | T-002, E-001, E-003 |
| FPT-SM-07 | Timeout is never failure | §4, §13.5 | 7 | T-002, D-003 |
| FPT-WH-01 | Provider-specific webhook verification | §12 | 5 | S-001, R-002 |
| FPT-RC-01 | Leases and fencing | §13.4 | 11 | E-003, T-002 |
| FPT-RC-02 | Bounded TSQ retries | §13.3 | — | D-003 |
| FPT-RC-03 | Two-person manual resolution | §16.3 | 15 | E-001 |
| FPT-AZ-01 | Authentication and tenant enforcement | §15.1, §15.4 | 4 | S-002, I-002 |
| FPT-AZ-02 | Separation of duties per action | §15.3 | 14, 15 | E-001, E-002, T-003 |
| FPT-PA-01 | Two-person policy activation | §16.2 | 14 | T-003, E-002 |
| FPT-PA-02 | Separate approval/activation events; single-use approval | §16.2 | 23 | T-003, E-002, T-004 |
| FPT-AU-01 | Concurrency-safe audit hash chain | §14.14 | 16 | T-004 |
| FPT-IN-01 | Incident report lifecycle | §17.2 | 17 | R-003 |
| FPT-IN-02 | `REPORTED` requires receiver evidence | §17.2 | 17 | R-003 |
| FPT-IN-03 | Delivery states; outbox; idempotent delivery | §17.3 | 9, 17 | R-003 |
| FPT-OB-01 | Bounded metric labels; structured logs | §20 | 10 | I-001, I-003 |
| FPT-PF-01 | Performance evidence | §19 | — | D-001, D-002 |
| FPT-DM-01 | Production excludes test thresholds and vulnerable fixtures | §22.4, §23 | — | T-003, I-004 |

**END OF SPECIFICATION**
