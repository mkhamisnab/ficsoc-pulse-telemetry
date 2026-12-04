# FICSOC-PULSE-TELEMETRY
## System Specification — SPEC.md

**Document ID:** FPT-SPEC-001
**Version:** 1.0.0
**Status:** PROPOSED — FOUNDER APPROVAL REQUIRED
**Classification:** Internal / Security Architecture
**Date:** 2026-12-04
**Repository:** ficsoc-pulse-telemetry

---

# 1. PURPOSE

FICSOC-Pulse-Telemetry is a low-latency behavioural fraud detection and payment-event reconciliation middleware for Ghanaian regulated financial institutions.

It detects coordinated suspicious activity across:
- Mobile Money channels.
- USSD sessions.
- GhIPSS Instant Pay (GIP).
- GhQR payment initiation and acceptance.
- Bank and PSP transaction APIs.
- Agent and merchant payment interfaces.

It provides deterministic risk decisions, security telemetry, payment-state observations, reconciliation workflows and incident evidence suitable for institutional security operations.

It is NOT:
- A banking core.
- A general ledger.
- A payment processor.
- A payment authorization authority unless explicitly integrated into an institution's authorization flow.
- A substitute for an institution's fraud operations team.
- A certified FICSOC connection.

# 2. SCOPE AND SYSTEM BOUNDARIES

## 2.1 Included

1. Event ingestion and normalization.
2. Privacy-preserving behavioural identity correlation.
3. Redis-backed distributed sliding-window detection.
4. Deterministic fraud policy evaluation.
5. Payment-event integrity verification.
6. Transaction lifecycle observation.
7. Provider Transaction Status Query (TSQ) reconciliation.
8. Append-only security decision and audit events.
9. FICSOC incident packaging and delivery adapter.
10. Operational health, latency and detection metrics.

## 2.2 Excluded

1. Actual debit or credit posting.
2. Direct modification of external customer balances.
3. Automatic reversal of settled financial transactions.
4. AI-generated authorization decisions.
5. Autonomous transfer of customer funds.
6. Provider credential storage in source code.
7. Unapproved production penetration testing.
8. Claims of official FICSOC certification or direct BoG integration.

# 3. CONSTITUTIONAL ENGINEERING REQUIREMENTS

The following requirements are mandatory.

### FPT-C01 — Monetary precision

All monetary amounts MUST be represented as integer pesewas.

Example:
GHS 100.00 = 10000 pesewas.

Floating-point arithmetic MUST NOT be used for:
- Amount comparisons.
- Thresholds.
- Balances.
- Transaction amounts.
- Fees.
- Reconciliation differences.

### FPT-C02 — Deterministic enforcement

Risk scoring and policy enforcement MUST be separate.

A model MAY generate a risk signal, but MUST NOT:
- Authorize transactions.
- Change balances.
- Settle transactions.
- Override a block.
- Change transaction state directly.

All enforcement MUST pass through a deterministic policy engine.

### FPT-C03 — Concurrency

Every shared mutable transaction record MUST use:
- Database row-level locking with SELECT FOR UPDATE; OR
- Serializable transactions; OR
- Explicit compare-and-swap with version checking.

Redis velocity counters MUST use atomic Lua scripts or equivalent atomic operations.

### FPT-C04 — Idempotency

Every externally submitted transaction event and provider callback MUST have an idempotency identity.

Duplicate submissions MUST NOT:
- Increment transaction settlement counts.
- Create duplicate state transitions.
- Produce duplicate financial effects.
- Emit duplicate logical incidents.

### FPT-C05 — Terminal-state integrity

A definitively FAILED transaction MUST NOT transition to SETTLED.

A conflicting late provider notification MUST create a reconciliation exception.

A SETTLED transaction MUST NOT silently return to PENDING_PROVIDER.

A reversal MUST be represented as a separately evidenced transition.

### FPT-C06 — Privacy

Raw Ghana Card numbers, MSISDNs, SSNIT numbers, TINs, account numbers and authentication secrets MUST NOT appear in:
- Application logs.
- Redis keys.
- Metrics labels.
- Traces.
- Incident payloads by default.
- External LLM prompts.

Behavioural identities MUST use keyed pseudonymous identifiers.

### FPT-C07 — Fail-closed security

Missing authentication, invalid signatures, expired credentials, unavailable required policy dependencies and unauthorized administrative actions MUST fail closed.

Detection dependency failure MUST NEVER silently produce ALLOW.

### FPT-C08 — Auditability

Every security decision MUST have:
- Unique decision ID.
- Event correlation ID.
- Rule-set version.
- Decision timestamp.
- Decision outcome.
- Triggered rule identifiers.
- Pseudonymous subject references.
- Evidence references.
- Processing duration.

Audit records MUST be append-only.

### FPT-C09 — Test-first implementation

Implementation MUST NOT begin until:
1. Specifications are approved.
2. Threat model is approved.
3. Acceptance tests are written.
4. At least one test demonstrates each required security invariant failing against an intentionally vulnerable fixture.

# 4. REFERENCE ARCHITECTURE

## 4.1 Components

A. Ingestion API
B. Event Normalizer
C. Identity Pseudonymization Service
D. Redis Velocity Engine
E. Deterministic Risk Policy Engine
F. Transaction Observation Store
G. Provider Webhook Verification Adapter
H. TSQ Reconciliation Worker
I. Audit Event Store
J. FICSOC Incident Adapter
K. Metrics and Operational Health Service

## 4.2 Logical processing flow

External channel
    |
    v
Ingestion API
    |
    v
Authentication and Schema Validation
    |
    v
PII Pseudonymization
    |
    v
Event Normalization
    |
    +------> Append-only Event Record
    |
    v
Redis Behavioural Velocity Engine
    |
    v
Deterministic Risk Policy
    |
    +------> ALLOW
    +------> STEP_UP
    +------> REVIEW
    +------> BLOCK
    |
    v
Security Decision Audit
    |
    v
Institutional Authorization Adapter

Separate payment observation path:

Provider Callback
    |
    v
Signature Verification
    |
    v
Idempotency Verification
    |
    v
Transaction State Observation
    |
    v
TSQ Reconciliation
    |
    v
Reconciliation Exception / Confirmed State
    |
    v
Audit + Incident Adapter

The detection path and payment-state path MUST remain logically independent.

## 4.3 Recommended implementation stack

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
- Docker Compose for local development

Versions MUST be pinned in the dependency lockfile.

No infrastructure dependency may silently fall back to an insecure in-memory implementation in production mode.

# 5. EVENT CONTRACT

## 5.1 Normalized event

Every event MUST conform to the following conceptual structure:

{
  "event_id": "UUID",
  "idempotency_key": "string",
  "institution_id": "UUID",
  "channel": "MOMO|USSD|GIP|GHQR|BANK_API",
  "event_type": "PAYMENT_INITIATED|PAYMENT_ATTEMPT|PAYMENT_RESULT|AUTH_FAILURE|SESSION_CREATED|SESSION_ENDED",
  "occurred_at": "UTC ISO-8601",
  "received_at": "UTC ISO-8601",
  "subject_ref": "keyed-pseudonymous-reference",
  "device_ref": "keyed-pseudonymous-reference",
  "session_ref": "keyed-pseudonymous-reference",
  "network_ref": "keyed-pseudonymous-reference",
  "transaction_ref": "opaque-reference",
  "amount_pesewas": 10000,
  "currency": "GHS",
  "metadata": {}
}

Rules:

1. event_id MUST be globally unique.
2. institution_id MUST be validated against authenticated tenant context.
3. Amounts MUST be non-negative integers.
4. Currency MUST be an approved ISO currency code.
5. Event timestamps MUST be timezone-aware.
6. received_at MUST be generated by the trusted ingestion service.
7. Client-supplied metadata MUST NOT override trusted fields.
8. Metadata MUST be schema-limited and size-limited.
9. Raw MSISDNs MUST be transformed before persistence.
10. Events MUST have bounded clock-skew handling.

# 6. PRIVACY-PRESERVING IDENTITY CORRELATION

The system MUST correlate activity across:
- Rotating MSISDNs.
- Device fingerprints.
- USSD session clusters.
- Transaction attempts.
- Network-origin pseudonyms.

## 6.1 Pseudonymization

Use HMAC-SHA256 with a secret key held outside application configuration files.

Concept:

HMAC-SHA256(
    institution_scoped_secret,
    identity_type || normalized_identity
)

Identity types MUST be domain-separated.

The system MUST NOT use plain SHA256 hashing of phone numbers or Ghana Card identifiers.

## 6.2 Key rotation

- Version pseudonymization keys.
- Support controlled key rotation.
- Never expose keys in application responses.
- Never place keys in Redis key names.
- Retain only the minimum information needed for the defined retention purpose.

## 6.3 Cross-institution correlation

Cross-tenant correlation MUST be disabled by default.

Any shared fraud-intelligence capability requires explicit institutional authorization, documented legal basis, privacy assessment and controlled disclosure rules.

# 7. REDIS BEHAVIOURAL VELOCITY ENGINE

## 7.1 Purpose

Identify distributed low-and-slow activity that evades conventional single-IP rate limits.

## 7.2 Detection dimensions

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

## 7.3 Sliding-window design

Use Redis sorted sets (ZSET).

Member:
Unique event identifier.

Score:
Event timestamp in milliseconds.

Atomic operation MUST:
1. Remove expired entries.
2. Insert the current event.
3. Count entries within the relevant window.
4. Retrieve the applicable aggregate.
5. Return the measured velocity.
6. Enforce an expiry policy.

All operations MUST execute atomically.

Do not implement the operation as separate client-side ZADD, ZREMRANGEBYSCORE and ZCOUNT calls.

## 7.4 Initial detection windows

The following are configurable engineering defaults, not regulatory thresholds:

| Window | Purpose |
|---|---|
| 1 second | Immediate bursts |
| 10 seconds | Rapid probing |
| 60 seconds | Short coordinated activity |
| 5 minutes | Distributed low-and-slow activity |
| 15 minutes | Persistent session patterns |
| 60 minutes | Longer behavioural correlation |

Thresholds MUST be versioned and configurable per institution.

## 7.5 Detection rules

Initial deterministic rules:

RULE-SW-001:
Excessive failed authentication attempts against related subject pseudonyms.

RULE-SW-002:
Distributed attempts sharing device or session characteristics.

RULE-SW-003:
Rotating subject identifiers with a common device fingerprint.

RULE-SW-004:
Multiple USSD sessions showing correlated behavioural patterns.

RULE-SW-005:
Abnormal transaction velocity across correlated identities.

RULE-SW-006:
Repeated low-value probing followed by a higher-value attempt.

RULE-SW-007:
Abnormal failure-to-success ratio within a defined cluster.

RULE-SW-008:
Distributed activity across multiple network-origin pseudonyms.

A single shared IP MUST NOT be the only basis for a BLOCK decision.

## 7.6 Atomicity and cluster correctness

Redis scripts MUST use bounded input sizes.

All keys MUST include institution namespace and schema version.

Cluster deployments MUST account for Redis Cluster hash-slot constraints. Operations spanning multiple independent hash slots MUST NOT be assumed atomic.

Use deliberate hash tags for related atomic keys.

Redis restart, eviction and failover MUST NOT silently reset the security posture to ALLOW.

# 8. FRAUD DECISION CONTRACT

Allowed outcomes:

ALLOW
STEP_UP
REVIEW
BLOCK
DEGRADED

Every decision MUST include:
- decision_id
- event_id
- outcome
- triggered_rules
- rule_set_version
- evidence_refs
- evaluated_at
- latency_us
- degradation_reason, where applicable

BLOCK MUST be enforceable by an authorized institutional control point.

This service cannot claim to block an external payment unless the institutional authorization integration confirms that the block was applied.

## 8.1 Policy precedence

1. Invalid authentication: reject.
2. Invalid event schema: reject.
3. Tenant mismatch: reject.
4. Confirmed hard-block rule: BLOCK.
5. Mandatory step-up rule: STEP_UP.
6. Human-review requirement: REVIEW.
7. Approved normal policy: ALLOW.
8. Required dependency unavailable: DEGRADED.

DEGRADED MUST NOT be interpreted as ALLOW.

The institution MUST configure the handling of DEGRADED for each transaction class before production deployment.

# 9. TRANSACTION OBSERVATION STATE MACHINE

The system observes payment lifecycle events; it does not post ledger entries.

## 9.1 States

PENDING_PROVIDER
SETTLED
FAILED
REVERSED
RECONCILIATION_REQUIRED

## 9.2 Permitted transitions

PENDING_PROVIDER -> SETTLED
PENDING_PROVIDER -> FAILED
PENDING_PROVIDER -> RECONCILIATION_REQUIRED
SETTLED -> REVERSED
SETTLED -> RECONCILIATION_REQUIRED
FAILED -> RECONCILIATION_REQUIRED
REVERSED -> RECONCILIATION_REQUIRED

RECONCILIATION_REQUIRED may return to an authoritative state only through an explicit, audited reconciliation resolution referencing authoritative provider evidence.

FAILED MUST NOT transition directly to SETTLED.

REVERSED MUST NOT transition directly to SETTLED.

## 9.3 Critical distinction

A network timeout is NOT proof of failure.

A provider timeout MUST leave the transaction PENDING_PROVIDER or move it to RECONCILIATION_REQUIRED according to policy.

A definitive provider failure is different from an unknown provider outcome.

A late SUCCESSFUL callback conflicting with an already definitive FAILED observation MUST create an exception. It must not silently rewrite history.

Every state transition MUST retain:
- Previous state.
- New state.
- Provider evidence reference.
- Event ID.
- Timestamp.
- Reconciliation worker identity or initiating actor.
- Reason code.
- Version number.

# 10. WEBHOOK SECURITY

Provider callbacks MUST pass:

1. Provider-specific authentication.
2. HMAC-SHA256 verification where supported.
3. Constant-time digest comparison.
4. Timestamp freshness checks where supported.
5. Replay protection.
6. Idempotency verification.
7. Schema validation.
8. Tenant and transaction-reference validation.

The system MUST NOT assume all Ghanaian payment providers use identical signature schemes.

Each provider requires a dedicated adapter contract.

Invalid signatures MUST produce rejection and security telemetry.

Never mark a transaction SETTLED solely because a callback says SUCCESSFUL without validating its authenticity and correlation.

# 11. TSQ RECONCILIATION

## 11.1 Purpose

Resolve ambiguous payment outcomes caused by:
- Network interruptions.
- Provider timeouts.
- Delayed callbacks.
- Duplicate callbacks.
- Callback loss.
- Provider/system disagreement.

## 11.2 Workflow

1. Identify transactions awaiting authoritative resolution.
2. Acquire a distributed reconciliation lease.
3. Check the transaction's current version and state.
4. Query the authoritative provider status endpoint.
5. Validate provider authentication and response integrity.
6. Normalize the provider result.
7. Apply the permitted state transition.
8. Append immutable reconciliation evidence.
9. Emit an operational alert for unresolved discrepancies.
10. Retry according to bounded exponential backoff with jitter.

## 11.3 Reconciliation rules

- Do not treat query timeout as failure.
- Do not retry a financial payment initiation merely because TSQ timed out.
- Do not assume TSQ is globally standardized across providers.
- Do not use a stale query result to overwrite a newer authoritative observation.
- Every query MUST have an idempotency/correlation reference.
- Every reconciliation action MUST be auditable.
- Enforce provider-specific rate limits.
- Escalate unresolved cases to human operations.

## 11.4 Concurrency

Use database row locks or versioned compare-and-swap.

A reconciliation lease MUST have:
- Unique owner.
- Expiry.
- Renewal policy.
- Fencing token.

A worker holding an expired lease MUST NOT commit a stale transition.

# 12. DATA MODEL

Minimum logical entities:

## Institution
institution_id
name
status
policy_version
created_at

## BehaviouralEvent
event_id
institution_id
event_type
channel
subject_ref
device_ref
session_ref
network_ref
occurred_at
received_at
event_payload_hash

## RiskDecision
decision_id
event_id
institution_id
outcome
rule_set_version
triggered_rules
evidence_refs
latency_us
created_at

## TransactionObservation
transaction_id
institution_id
provider
provider_reference
idempotency_key
amount_pesewas
currency
state
version
created_at
updated_at

## ProviderEvent
provider_event_id
provider
provider_reference
signature_valid
payload_hash
received_at
processing_status

## ReconciliationAttempt
reconciliation_id
transaction_id
provider_query_reference
worker_id
fencing_token
attempt_number
result
created_at

## AuditEvent
audit_id
institution_id
actor_type
actor_ref
action
resource_type
resource_ref
previous_state
new_state
evidence_hash
created_at

## FicsocIncident
incident_id
institution_id
incident_type
severity
first_observed_at
last_observed_at
evidence_bundle_ref
delivery_status
created_at

All tenant-owned records MUST enforce tenant isolation at the database and application layers.

# 13. FICSOC INCIDENT EMITTER

The incident emitter MUST support:
- Incident classification.
- Severity.
- Detection time.
- Affected service/channel.
- Pseudonymous entity references.
- Evidence references.
- Triggered rules.
- Mitigation status.
- Institutional incident owner.
- Delivery and acknowledgement status.

Use an adapter interface:

FicsocReporter:
    submit_incident()
    check_delivery_status()
    retrieve_acknowledgement()

Do not invent or hardcode an unofficial FICSOC API.

Until an approved endpoint and reporting schema are provided, support:
- Versioned JSON export.
- Signed evidence bundles.
- Controlled manual submission.
- Delivery audit trail.

An incident MUST NOT be marked REPORTED merely because it was added to an outbound queue.

Use a transactional outbox to prevent event loss between database commit and delivery scheduling.

# 14. PERFORMANCE REQUIREMENTS

The engineering target is:

- Local risk evaluation: p99 < 50ms under the declared benchmark workload.
- End-to-end middleware latency: separately measured.
- Event ingestion: configurable load profile.
- No unbounded synchronous provider queries in the fraud decision path.
- Bounded Redis script execution.
- Bounded queue depth and backpressure.
- Graceful degradation when dependencies fail.

The 50ms target is a product performance objective, not a statutory threshold.

Benchmark reports MUST disclose:
- Hardware.
- CPU and memory.
- Redis topology.
- PostgreSQL configuration.
- Dataset size.
- Concurrent clients.
- Warm-up period.
- Sample count.
- p50, p95 and p99.
- Error rate.
- Dropped-event count.

No performance claim is accepted without reproducible evidence.

# 15. SECURITY AND OPERATIONAL REQUIREMENTS

- TLS for service communications.
- Authentication between services.
- Least-privilege service identities.
- Secrets from a proper secret manager.
- No secrets in Git.
- No raw PII in logs.
- No customer PII in metric labels.
- Database encryption at rest where supported.
- Redis network isolation and authentication.
- Administrative MFA at institutional integration points.
- Append-only audit architecture.
- Configurable retention schedules.
- Backup and restore verification.
- Dependency vulnerability scanning.
- SAST, DAST and dependency security testing.
- Security event monitoring.
- Documented incident response procedures.

# 16. MULTI-TENANCY

Every event, decision, transaction observation, audit record and incident MUST belong to an institution.

Tenant identity MUST come from authenticated service context, never an untrusted request-body field.

Cross-tenant reads and writes MUST be rejected.

Tests MUST attempt cross-tenant access using valid identifiers belonging to another institution.

# 17. API CONTRACT

Initial endpoints:

POST /v1/events
POST /v1/provider-events/{provider}
GET /v1/transactions/{transaction_id}
POST /v1/transactions/{transaction_id}/reconcile
GET /v1/decisions/{decision_id}
GET /v1/incidents/{incident_id}
GET /health/live
GET /health/ready
GET /metrics

Administrative endpoints MUST require explicit authorization.

Manual reconciliation MUST require a distinct privileged permission and a reason.

Public-facing endpoints MUST NOT expose raw internal provider payloads.

# 18. TESTING AND ACCEPTANCE

The implementation MUST provide:

A. Unit tests
B. Integration tests
C. Redis atomicity tests
D. PostgreSQL concurrency tests
E. Property-based tests using Hypothesis
F. Security and adversarial tests
G. Failure-injection tests
H. Performance tests
I. Multi-tenant isolation tests
J. Migration and backup/restore tests

## 18.1 Mandatory property invariants

1. A definitive FAILED state never becomes SETTLED.
2. Duplicate provider events never create duplicate logical transitions.
3. No unauthorized tenant can access another tenant's events.
4. No invalid signature creates a valid settlement observation.
5. No monetary operation uses floating-point arithmetic.
6. All persisted amounts are non-negative integers unless an explicitly defined adjustment model permits otherwise.
7. A timeout never becomes an authoritative failure without provider evidence.
8. Redis velocity updates remain correct under concurrency.
9. Every accepted event is either durably processed or explicitly recoverable.
10. No raw protected identifier appears in security logs.
11. A stale reconciliation worker cannot commit after losing its fencing authority.
12. Risk decisions always identify the rule-set version used.

The statement SUM(debits) == SUM(credits) is NOT a property of this middleware because it does not operate a general ledger. It belongs in the ledger reference repository.

## 18.2 Concurrency stress tests

Minimum:
- 25 simultaneous attempts against the same logical transaction.
- 100 concurrent duplicate provider callbacks.
- 100 simultaneous velocity events across related pseudonymous identities.
- 25 concurrent reconciliation attempts against one transaction.
- Redis failure during an active detection window.

Tests MUST use asyncio.Barrier or an equivalent explicit synchronization mechanism.

## 18.3 Acceptance conditions

The implementation is rejected if:
- Any mandatory test fails.
- Any required test is skipped without approved justification.
- Any security invariant can be violated.
- The performance target is unsupported by benchmark evidence.
- Secrets or raw PII are exposed.
- Tenant isolation is incomplete.
- Provider-specific behaviour is fabricated.
- The service silently allows transactions during a required dependency failure.

# 19. OBSERVABILITY

Required metrics:

fpt_events_received_total
fpt_events_rejected_total
fpt_risk_decisions_total
fpt_risk_decision_latency_seconds
fpt_swarm_clusters_detected_total
fpt_provider_signature_failures_total
fpt_duplicate_events_total
fpt_reconciliation_attempts_total
fpt_reconciliation_exceptions_total
fpt_reconciliation_latency_seconds
fpt_incident_delivery_failures_total
fpt_dependency_degraded_total

Labels MUST use bounded categorical values.

Never use MSISDNs, Ghana Card IDs, account numbers, session IDs or transaction IDs as Prometheus labels.

# 20. DEPLOYMENT MODES

DEVELOPMENT:
Local Docker Compose environment.

TEST:
Isolated ephemeral dependencies and deterministic fixtures.

STAGING:
Authorized institutional staging environment.

PRODUCTION:
Explicit configuration, verified secrets, persistent database, authenticated Redis, monitored dependencies, approved policies and operational runbooks.

Production startup MUST fail when mandatory security configuration is absent.

# 21. DOCUMENTATION DELIVERABLES

The repository MUST contain:

README.md
CLAUDE.md
SPEC.md
threat-model.md
SECURITY.md
PRIVACY.md
API.md
OPERATIONS.md
INCIDENT-RESPONSE.md
RECONCILIATION-RUNBOOK.md
PERFORMANCE.md
CHANGELOG.md

# 22. VERSIONING AND CHANGE CONTROL

This specification is versioned.

Any amendment affecting:
- Transaction state transitions.
- Privacy boundaries.
- Risk decision precedence.
- Provider authentication.
- Reconciliation.
- Tenant isolation.
- Audit integrity.

Requires formal review and approval before implementation.

# 23. FINAL ACCEPTANCE

Production-readiness is not established by a successful local demonstration.

Acceptance requires:
1. Approved specification.
2. Approved STRIDE threat model.
3. Locked failing tests.
4. Implementation traceability.
5. Passing security and concurrency tests.
6. Independent code review.
7. Deployment and rollback evidence.
8. Performance benchmark evidence.
9. Privacy and retention review.
10. Institutional integration validation.
11. Operational ownership.
12. Controlled pilot sign-off.

END OF SPECIFICATION
