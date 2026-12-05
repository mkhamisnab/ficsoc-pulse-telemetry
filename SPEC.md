# FICSOC-PULSE-TELEMETRY
## System Specification — SPEC.md

**Document ID:** FPT-SPEC-001  
**Version:** 1.0.1  
**Status:** PROPOSED — FOUNDER APPROVAL REQUIRED  
**Supersedes:** v1.0.0  
**Date:** 2026-12-05  
**Repository:** `ficsoc-pulse-telemetry`  
**Classification:** Internal / Security Architecture

> This specification is an engineering contract for a proof implementation. It is not a statement of regulatory certification, a substitute for legal advice, or evidence of an approved FICSOC integration. Provider-specific behaviour must be validated against current provider contracts and technical documentation before integration.

---

# 0. CHANGE CONTROL AND v1.0.1 RESOLUTIONS

This revision resolves the contradictions and omissions identified during the Phase 0 preflight.

| Preflight item | v1.0.1 resolution |
|---|---|
| C1 — FAILED could reach SETTLED indirectly | A definitively confirmed `FAILED` transaction can never become `SETTLED`, directly or through reconciliation. Contradictory later evidence creates an exception and separate investigation record. |
| C2 — ALLOW precedence over DEGRADED | Required dependency health is evaluated before any `ALLOW`. A required dependency failure returns `DEGRADED`; institution-configured handling must not silently become `ALLOW`. |
| C3 — approval requirements inconsistent | Two distinct authorized people must approve production policy activation and exceptional manual reconciliation resolution. |
| C4 — policy-management endpoint absent | A protected policy administration API is specified, including proposal, approval and activation operations. |
| C5 — tests cannot fail meaningfully against an empty repository | Isolated, synthetic-data-only vulnerable fixtures are expressly permitted for exploit reproduction. Hardened contract tests must fail for meaningful missing behaviour, not merely import errors. |
| C6 — incomplete data model | Tenant identifiers, correlation and degradation fields, transition history, and audit-chain fields are added. |
| C7 — incomplete threat severity | Every STRIDE threat is assigned an initial severity in `threat-model.md` v1.0.1. |

This revision also defines initial engineering defaults. Defaults are not provider requirements and must be configurable where specified.

**Approval rule:** The status remains PROPOSED until the founder explicitly approves both v1.0.1 documents. Claude Code must not begin Phase 1 until that approval is recorded.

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

A transaction whose provider outcome is definitively confirmed as `FAILED` MUST NEVER transition to `SETTLED`, whether directly, through `RECONCILIATION_REQUIRED`, or by manual resolution.

A contradictory later provider success signal MUST create a reconciliation exception and preserve both observations. It MUST NOT rewrite the definitive failed state.

A transaction in `SETTLED` MUST NOT silently return to `PENDING_PROVIDER`. A reversal is a separate, evidenced transition to `REVERSED`.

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

| Area | v1.0.1 default | Rule |
|---|---|---|
| Runtime | Python 3.12+ | Pin exact supported runtime in project metadata and CI |
| Authentication | mTLS service identity plus short-lived JWT claims | Production issuer, audience, algorithm and key policy must be configured |
| Webhook freshness | 300 seconds | Provider adapter may override only with documented provider contract |
| Replay retention | 24 hours | Must be at least the provider's documented replay window; increase where required |
| TSQ attempts | Maximum 8 attempts per reconciliation job | Terminal escalation after budget exhausted; never initiate another payment |
| TSQ backoff | Exponential, base 1 second, cap 5 minutes, full jitter | Provider rate limits take precedence |
| Worker lease | 30 seconds | Renew every 10 seconds; fencing token required |
| Clock skew | 300 seconds | Provider-specific contract may require stricter handling |
| Metadata limit | 16 KiB serialized per event | Strict allowlist/schema and depth limits |
| Currency | GHS only in v1.0.1 | Other currencies require explicit specification extension |
| Redis windows | 1s, 10s, 60s, 5m, 15m, 60m | Configurable and versioned |
| Thresholds | Test-only synthetic values initially | Production thresholds require institution calibration and approval |
| Incident delivery states | QUEUED, SENDING, ACKNOWLEDGED, RETRY_PENDING, FAILED | `ACKNOWLEDGED` requires receiver evidence |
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
10. `occurred_at` outside the configured clock-skew window MUST be flagged or rejected according to event class; it must not silently replace trusted receipt time.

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

Use Redis sorted sets. Each member is a unique event ID; score is a trusted event timestamp in milliseconds.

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

## 11.1 States

- `PENDING_PROVIDER`
- `SETTLED`
- `FAILED`
- `REVERSED`
- `RECONCILIATION_REQUIRED`

`FAILED` means definitive provider failure evidence has been validated. An ambiguous timeout is not `FAILED`.

## 11.2 Permitted transitions

- `PENDING_PROVIDER` → `SETTLED`
- `PENDING_PROVIDER` → `FAILED`
- `PENDING_PROVIDER` → `RECONCILIATION_REQUIRED`
- `SETTLED` → `REVERSED`
- `SETTLED` → `RECONCILIATION_REQUIRED`
- `FAILED` → `RECONCILIATION_REQUIRED`
- `REVERSED` → `RECONCILIATION_REQUIRED`

A `RECONCILIATION_REQUIRED` case originating from a definitively confirmed `FAILED` state MUST NOT resolve to `SETTLED`. It may resolve to a confirmed `FAILED` disposition or remain an exception requiring human investigation. A separate provider or institutional correction process, if legally and contractually available, must be represented as a new linked case and must not rewrite this transaction's terminal history.

A `RECONCILIATION_REQUIRED` case originating from an ambiguous `PENDING_PROVIDER` state MAY resolve to `SETTLED` or `FAILED` only when authoritative provider evidence supports that result and the state version has not changed.

`REVERSED` MUST NOT transition directly to `SETTLED`.

## 11.3 Transition evidence

Every transition MUST record:
- Transition ID.
- Transaction ID.
- Institution ID.
- Previous state.
- New state.
- Evidence type and reference.
- Provider event reference, where applicable.
- Correlation ID.
- Actor type and actor reference.
- Timestamp.
- Reason code.
- Previous and new version.

Transition history is append-only.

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

1. Select eligible unresolved observations.
2. Acquire a distributed lease.
3. Obtain a monotonically increasing fencing token.
4. Read and lock or version-check the transaction observation.
5. Query the provider's authoritative status endpoint through its adapter.
6. Validate authentication, response integrity and correlation.
7. Normalize the provider response into a typed result.
8. Apply only a permitted state transition.
9. Append immutable evidence and audit events.
10. Emit exception or incident records where required.
11. Retry according to bounded policy, provider rate limits and the retry budget.

## 13.3 Retry defaults

- Maximum 8 attempts per reconciliation job.
- Exponential backoff beginning at 1 second.
- Backoff cap of 5 minutes.
- Full jitter.
- Provider rate limits take precedence.
- Exhausted retry budget moves the case to operational escalation; it does not establish failure.
- TSQ timeout never triggers a new payment initiation.

## 13.4 Lease defaults

- Initial lease TTL: 30 seconds.
- Renewal interval: 10 seconds.
- Each lease acquisition increments a fencing token.
- Every commit MUST validate the current fencing token and transaction version.
- An expired worker MUST NOT commit even if its network request later returns.

## 13.5 State handling

A provider query timeout or unavailable response is not authoritative failure. Stale query results MUST NOT overwrite newer evidence. Conflicting evidence MUST create an exception. Provider-specific rate limits MUST be respected.

# 14. DATA MODEL

All tenant-owned entities MUST carry `institution_id` or have an enforced, unambiguous tenant ownership path. For security-sensitive evidence and worker records, explicit `institution_id` is required.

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
- `occurred_at`
- `received_at`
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

## 14.7 ReconciliationAttempt

- `reconciliation_id`
- `institution_id`
- `transaction_id`
- `provider_query_reference`
- `worker_id`
- `lease_id`
- `fencing_token`
- `attempt_number`
- `result`
- `result_evidence_ref`
- `created_at`

## 14.8 AuditEvent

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

## 14.9 FicsocIncident

- `incident_id`
- `institution_id`
- `incident_type`
- `severity`
- `first_observed_at`
- `last_observed_at`
- `correlation_id`
- `evidence_bundle_ref`
- `delivery_status`
- `receiver_acknowledgement_ref`
- `created_at`
- `updated_at`

# 15. TENANT ISOLATION AND AUTHORIZATION

## 15.1 Authentication

Service-to-service requests MUST authenticate using mTLS service identity and short-lived JWT authorization claims. JWT validation MUST enforce signature algorithm allowlists, issuer, audience, expiry, not-before and key rotation. No `none` algorithm or caller-selected algorithm is permitted.

Provider callbacks use their provider-specific authentication contract and are not authenticated merely by the internal JWT mechanism.

## 15.2 Initial roles

- `INGEST_SERVICE`: submit events within its institution scope.
- `PROVIDER_ADAPTER`: submit verified provider events within its institution scope.
- `FRAUD_ANALYST`: read authorized decisions and incidents; cannot alter production policies or transaction state.
- `RECONCILIATION_WORKER`: perform bounded automated reconciliation operations; cannot override state-machine invariants.
- `RECONCILIATION_OPERATOR`: propose exceptional manual resolution; cannot approve their own proposal.
- `POLICY_EDITOR`: propose policy versions; cannot approve or activate their own proposal.
- `POLICY_APPROVER`: approve eligible policy versions; must be distinct from proposer.
- `SECURITY_AUDITOR`: read audit evidence; cannot modify it.
- `INSTITUTION_ADMIN`: manage institution-scoped identities and permissions, subject to separation-of-duties controls.
- `PLATFORM_OPERATOR`: operate service infrastructure; no default permission to read customer-level data or bypass tenant boundaries.

Roles are scoped to an institution unless explicitly designated platform-level. Least privilege is mandatory.

## 15.3 Tenant enforcement

Tenant identity MUST derive from authenticated service context. Application queries MUST include tenant scope. PostgreSQL row-level security SHOULD be used as defence in depth. Tests MUST attempt cross-tenant access with valid identifiers belonging to another institution.

# 16. POLICY ADMINISTRATION AND TWO-PERSON CONTROL

## 16.1 API

Protected administrative endpoints:

- `POST /v1/admin/policies` — create a draft policy version.
- `GET /v1/admin/policies/{policy_id}` — retrieve an authorized policy version.
- `POST /v1/admin/policies/{policy_id}/submit` — submit a draft for approval.
- `POST /v1/admin/policies/{policy_id}/approve` — approve a submitted version.
- `POST /v1/admin/policies/{policy_id}/activate` — activate only after valid approval.
- `GET /v1/admin/policies/{policy_id}/audit` — retrieve policy change evidence.

Every operation MUST enforce tenant scope and role authorization. Unknown or unauthorized resources MUST not leak cross-tenant existence.

## 16.2 Two-person policy approval

Production policy activation requires:
- An authenticated proposer with `POLICY_EDITOR`.
- A distinct authenticated approver with `POLICY_APPROVER`.
- Explicit approval of the exact immutable policy version and content hash.
- A valid approval nonce or equivalent single-use approval reference.
- Audit records for proposal, approval and activation.

The proposer MUST NOT approve or activate their own policy version. Any content change after approval invalidates that approval.

## 16.3 Exceptional manual reconciliation

Manual exception resolution requires:
- A proposal by an authorized `RECONCILIATION_OPERATOR`.
- A distinct approver with the appropriate approval permission.
- A mandatory reason code and human-readable rationale.
- Authoritative evidence references.
- A state-machine-valid target.
- Transaction version and fencing checks.
- Immutable audit records.

Neither proposer nor approver may bypass the permanent `FAILED`-to-`SETTLED` prohibition.

# 17. FICSOC INCIDENT EMITTER

The emitter supports incident classification, severity, detection times, affected service/channel, pseudonymous references, evidence references, triggered rules, mitigation status, incident owner, delivery state and acknowledgement.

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

An incident MUST NOT be marked `ACKNOWLEDGED` or `REPORTED` merely because it entered an outbound queue. Acknowledgement requires receiver evidence.

Use a transactional outbox. Deduplication MUST be tenant-scoped and must not merge unrelated subjects merely because they triggered the same rule.

# 18. API CONTRACT

Initial endpoints:

- `POST /v1/events`
- `POST /v1/provider-events/{provider}`
- `GET /v1/transactions/{transaction_id}`
- `POST /v1/transactions/{transaction_id}/reconcile`
- `GET /v1/decisions/{decision_id}`
- `GET /v1/incidents/{incident_id}`
- `GET /health/live`
- `GET /health/ready`
- `GET /metrics`

Administrative policy endpoints are specified in §16.

Manual reconciliation endpoints MUST require distinct privileged permissions, a reason and two-person approval for exceptional resolution.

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

1. Definitively confirmed `FAILED` never becomes `SETTLED`.
2. `REVERSED` never becomes `SETTLED`.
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
14. Policy proposer cannot approve their own production policy.
15. Manual reconciliation proposer cannot approve their own exception.
16. Audit chain sequencing is concurrency-safe and verifiable.
17. An incident is not acknowledged without receiver evidence.

`SUM(debits) == SUM(credits)` is not an invariant of this middleware because it is not a general ledger. It belongs in the ledger reference repository.

## 22.2 Concurrency stress tests

Minimum:
- 25 simultaneous attempts against the same transaction.
- 100 concurrent duplicate provider callbacks.
- 100 concurrent velocity events across correlated pseudonymous identities.
- 25 concurrent reconciliation attempts against one transaction.
- Concurrent audit-chain append attempts for the same institution.
- Stale worker commit after lease expiry and reacquisition.

Use `asyncio.Barrier` or an equivalent explicit synchronization primitive. Tests MUST inspect durable state after all workers complete. Sleeps alone do not establish concurrency.

## 22.3 Property-based tests

Hypothesis MUST generate event sequences, duplicate callbacks, invalid transitions, integer amounts, timestamps, tenant identifiers, provider status disagreements, lease/fencing sequences and policy approval sequences.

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

**END OF SPECIFICATION**
