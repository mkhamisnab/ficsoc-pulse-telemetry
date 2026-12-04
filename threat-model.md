# FICSOC-PULSE-TELEMETRY
## STRIDE Threat Model

**Document ID:** FPT-THREAT-001
**Version:** 1.0.0
**Status:** PROPOSED — FOUNDER APPROVAL REQUIRED
**Classification:** Confidential / Security Architecture

---

# 1. SECURITY OBJECTIVES

Protect:

1. Transaction-state integrity.
2. Detection-engine availability.
3. Tenant isolation.
4. Identity confidentiality.
5. Provider-event authenticity.
6. Audit-log integrity.
7. Reconciliation correctness.
8. Incident-report integrity.
9. Deterministic enforcement.
10. Operational resilience.

# 2. TRUST BOUNDARIES

TB-01: External customer and merchant channels.

TB-02: Institutional API gateway.

TB-03: FPT ingestion and processing services.

TB-04: Redis behavioural detection infrastructure.

TB-05: PostgreSQL persistence infrastructure.

TB-06: External payment providers.

TB-07: TSQ reconciliation workers.

TB-08: Institutional fraud authorization systems.

TB-09: FICSOC reporting boundary.

TB-10: Administrative and operational personnel.

Every boundary MUST authenticate its caller and validate its input.

# 3. ASSETS

| Asset | Security requirement |
|---|---|
| MSISDN-derived identity | Confidentiality |
| Ghana Card-derived identity | Confidentiality |
| Device/session pseudonyms | Confidentiality |
| Payment event | Integrity |
| Transaction state | Integrity |
| Provider callback | Authenticity |
| Redis velocity state | Integrity/availability |
| Fraud decision | Integrity |
| Rule configuration | Integrity |
| Institution identity | Isolation |
| Audit events | Integrity |
| FICSOC evidence | Integrity/confidentiality |
| HMAC secrets | Confidentiality |

# 4. STRIDE ANALYSIS

## S — SPOOFING

### S-001: Forged provider callback

Threat:
An attacker submits a fabricated SUCCESSFUL callback.

Impact:
False settlement observation, inaccurate fraud telemetry and downstream financial reconciliation errors.

Controls:
- Provider-specific signature validation.
- Constant-time digest comparison.
- Authenticated transport.
- Provider transaction-reference correlation.
- Timestamp freshness validation where supported.
- Replay protection.
- Idempotency.

Verification:
Submit forged and unsigned callbacks. No transaction may become SETTLED.

### S-002: Forged institutional identity

Threat:
A caller submits an event using another institution's identifier.

Controls:
- Derive institution identity from authenticated service context.
- Ignore untrusted tenant fields.
- Enforce tenant-scoped database access.
- Test cross-tenant identifiers.

Verification:
A valid institution-A token must never read or mutate institution-B records.

### S-003: Device identity spoofing

Threat:
An attacker rotates or fabricates device fingerprints.

Controls:
- Combine multiple behavioural signals.
- Track fingerprint reliability.
- Detect abrupt identity changes.
- Never treat one fingerprint as cryptographic proof of identity.

Verification:
Simulate fingerprint rotation and assess detection coverage.

## T — TAMPERING

### T-001: Redis velocity-counter manipulation

Threat:
An attacker attempts to reset or corrupt velocity state.

Controls:
- Redis ACLs.
- Network isolation.
- Atomic scripts.
- Namespaced keys.
- Bounded script inputs.
- Monitoring of unexpected key deletion and counter resets.

Verification:
Concurrent event injection and Redis failure tests.

### T-002: Transaction-state inversion

Threat:
A delayed or forged callback attempts FAILED -> SETTLED.

Controls:
- Explicit transition graph.
- Database transaction locks.
- Version checks.
- Immutable transition history.
- Reconciliation exceptions.

Verification:
Attempt every prohibited transition.

### T-003: Rule configuration tampering

Threat:
An attacker lowers detection thresholds or disables blocking rules.

Controls:
- Privileged RBAC.
- Version-controlled policy changes.
- Two-person approval for production changes.
- Audit events.
- Rollback capability.

Verification:
Unauthorized policy changes must return HTTP 403.

### T-004: Audit-record modification

Threat:
An administrator or compromised service modifies historical decisions.

Controls:
- Append-only logical interface.
- Restricted database permissions.
- Hash-chained or externally anchored evidence.
- Independent audit storage.
- Monitoring of privileged changes.

Verification:
Attempt UPDATE and DELETE using the application service identity.

## R — REPUDIATION

### R-001: Institution denies a security decision

Threat:
An institution disputes whether an event was blocked or detected.

Controls:
- Unique event IDs.
- Unique decision IDs.
- Trusted timestamps.
- Rule-set versions.
- Evidence hashes.
- Signed incident bundles.

Verification:
Reconstruct a decision from persisted evidence.

### R-002: Provider disputes callback delivery

Threat:
A provider or institution disputes the origin or receipt of an event.

Controls:
- Provider event references.
- Signature-verification results.
- Raw payload hash.
- Trusted receipt timestamp.
- Correlation IDs.

Verification:
Reconstruct the callback verification and processing history without exposing raw PII.

## I — INFORMATION DISCLOSURE

### I-001: Raw MSISDN leakage

Threat:
Sensitive phone numbers appear in logs, Redis keys or metrics.

Controls:
- HMAC pseudonymization.
- Structured logging allowlist.
- Log scrubbing.
- Metrics label restrictions.
- Automated leakage tests.

Verification:
Inject synthetic +233 numbers and scan all outputs.

### I-002: Cross-tenant information leakage

Threat:
An institution retrieves another institution's behavioural or transaction evidence.

Controls:
- Tenant-scoped queries.
- Database row-level security where applicable.
- Authenticated tenant context.
- Object-level authorization.

Verification:
IDOR and cross-tenant enumeration tests.

### I-003: Ghana Card disclosure

Threat:
A raw Ghana Card identifier appears in security telemetry.

Controls:
- Input minimization.
- Pseudonymization.
- Redaction.
- No raw PII in incident payloads.

Verification:
Search persisted data and application logs for synthetic Ghana Card patterns.

### I-004: HMAC secret disclosure

Threat:
Pseudonymization keys leak through configuration, diagnostics or exception traces.

Controls:
- External secret management.
- Secret rotation.
- Restricted access.
- No secret serialization.
- Startup validation.

Verification:
Inspect logs, exceptions, process configuration and repository history.

## D — DENIAL OF SERVICE

### D-001: Distributed low-and-slow swarm

Threat:
Automated agents distribute activity across multiple MSISDNs, sessions and network identities.

Controls:
- Multi-dimensional behavioural aggregation.
- Sliding windows.
- Correlation scoring.
- Adaptive but deterministic policy thresholds.
- Backpressure.

Verification:
Run controlled multi-identity swarm simulation.

### D-002: Redis exhaustion

Threat:
High-cardinality event injection exhausts memory or CPU.

Controls:
- Bounded key cardinality.
- TTLs.
- Per-tenant quotas.
- Maximum event sizes.
- Admission controls.
- Memory alerts.

Verification:
Generate high-cardinality synthetic identities and monitor resource ceilings.

### D-003: Reconciliation worker exhaustion

Threat:
Large numbers of ambiguous transactions trigger uncontrolled TSQ requests.

Controls:
- Bounded queues.
- Provider rate limits.
- Exponential backoff with jitter.
- Distributed leases.
- Retry budgets.
- Dead-letter queues.

Verification:
Simulate provider outage and ensure query traffic remains bounded.

### D-004: Detection dependency outage

Threat:
Redis or the policy engine becomes unavailable.

Controls:
- Explicit DEGRADED result.
- Institution-defined fail-closed handling.
- Circuit breakers.
- Health checks.
- No implicit ALLOW fallback.

Verification:
Disable Redis during event processing and verify that critical transactions are not silently permitted.

## E — ELEVATION OF PRIVILEGE

### E-001: Unauthorized manual reconciliation

Threat:
A low-privilege user forces a transaction state change.

Controls:
- Separate reconciliation permission.
- Reason requirement.
- Strong authentication.
- Dual approval for exceptional resolution.
- Immutable audit evidence.

Verification:
Attempt manual reconciliation using a read-only identity.

### E-002: Rule administrator privilege abuse

Threat:
A compromised administrator disables fraud controls.

Controls:
- Least privilege.
- MFA at the institutional boundary.
- Two-person production policy approval.
- Alerting on security-control changes.

Verification:
A single unapproved administrator cannot activate a production policy change.

### E-003: Worker identity abuse

Threat:
A compromised reconciliation worker modifies unrelated records.

Controls:
- Worker-specific database identity.
- Transaction-scoped permissions.
- Fencing tokens.
- Limited provider credentials.

Verification:
Attempt unrelated tenant and transaction mutation.

# 5. CROSS-CUTTING ATTACK SCENARIOS

## Scenario A: Delayed MoMo callback

1. Customer initiates payment.
2. Provider processes request.
3. Callback is delayed.
4. Middleware retains PENDING_PROVIDER.
5. TSQ returns authoritative result.
6. State is updated using a valid versioned transition.
7. Late callback is recorded idempotently.

Expected:
No duplicate settlement and no false failure.

## Scenario B: Agent swarm

1. Automated clients rotate subject identifiers.
2. Sessions originate from multiple network identities.
3. Low-value attempts occur over multiple windows.
4. Device and behavioural correlations emerge.
5. Deterministic policy generates a block or step-up decision.
6. Institutional authorization adapter confirms enforcement.
7. Evidence is retained for investigation.

Expected:
Distributed behaviour is detected without relying exclusively on source IP.

## Scenario C: Replay of a valid callback

1. Valid callback is captured.
2. Same callback is submitted repeatedly.
3. Signature may remain valid.
4. Idempotency and replay controls reject duplicate logical processing.

Expected:
One logical provider event and one permitted state transition.

## Scenario D: Redis outage

1. Detection dependency becomes unavailable.
2. Ingestion observes dependency failure.
3. Decision becomes DEGRADED.
4. Institutional fallback policy is invoked.
5. Alert is emitted.

Expected:
No silent fail-open behaviour.

# 6. RISK REGISTER

| ID | Risk | Initial severity |
|---|---|---|
| S-001 | Forged provider callback | Critical |
| S-002 | Tenant spoofing | Critical |
| T-002 | Transaction-state inversion | Critical |
| T-003 | Rule tampering | High |
| T-004 | Audit tampering | Critical |
| I-001 | MSISDN disclosure | High |
| I-002 | Cross-tenant leakage | Critical |
| I-004 | Secret compromise | Critical |
| D-001 | Distributed swarm | High |
| D-002 | Redis exhaustion | High |
| D-003 | TSQ exhaustion | High |
| E-001 | Unauthorized reconciliation | Critical |
| E-002 | Privileged policy abuse | Critical |

Severity must be reassessed using likelihood, exposure, business impact and existing controls.

# 7. SECURITY ACCEPTANCE

The system MUST NOT be approved if:
- Any critical threat has an unmitigated exploitable path.
- Provider authenticity is not verified.
- Cross-tenant isolation fails.
- Terminal-state invariants can be bypassed.
- Raw sensitive identifiers are persisted in prohibited locations.
- Redis failure produces an implicit ALLOW.
- Audit history can be silently rewritten.
- Reconciliation can commit using stale worker authority.

# 8. RESIDUAL RISK

The following remain outside the repository's independent control:

- Provider API availability.
- Provider TSQ correctness.
- Institutional payment authorization implementation.
- Mobile network reliability.
- External device-fingerprint reliability.
- FICSOC endpoint availability and reporting specifications.
- Institutional operational response.
- Regulatory interpretation and legal approval.

These must be explicitly documented during each institutional engagement.

END OF THREAT MODEL
