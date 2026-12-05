# FICSOC-PULSE-TELEMETRY
## STRIDE Threat Model — threat-model.md

**Document ID:** FPT-THREAT-001  
**Version:** 1.0.2  
**Status:** PROPOSED — PENDING INDEPENDENT REVIEW AND FOUNDER APPROVAL  
**Supersedes:** v1.0.1  
**Companion:** FPT-SPEC-001 v1.0.2  
**Date:** 2026-12-05  
**Classification:** Confidential / Security Architecture

---

# 0. CHANGE LOG

## v1.0.2

Aligns the threat model with architect rulings N1–N8 and SPEC v1.0.2.

| Change | Threats affected | SPEC refs |
|---|---|---|
| `FAILED` and `REVERSED` are terminal. Contradictory evidence opens an immutable exception case and never changes transaction state (N2, D-01). | T-002, E-001, Scenario E | §4 FPT-C05, §11 |
| Reconciliation cases carry immutable `origin_state`. Only `PENDING_PROVIDER`-origin cases change transaction state. Workers cannot resolve other cases (N3, D-03). | T-002, E-001, E-003 | §11.4–§11.5, §13 |
| `RECONCILIATION_APPROVER` role; per-action identity separation (N4). | E-001 | §15.2–§15.3, §16.3 |
| `POLICY_APPROVER` approves and separately activates. Approval and activation are separate audit events (N5). | T-003, E-002, T-004 | §16.2 |
| `received_at` is the only velocity scoring clock (N6). | New T-005, D-001 | §9.2 |
| Out-of-skew events are excluded from scoring and audited (N7). | New T-005, R-001 | §7.2 |
| Incident report lifecycle separated from delivery; `REPORTED` requires receiver evidence (N8). | New R-003 | §17 |
| Every threat now lists its SPEC requirement IDs (§7). | All | Appendix A |

New threats: **T-005** (event timestamp manipulation, High) and **R-003** (false incident reporting status, High).

# 1. PURPOSE AND METHOD

This document identifies threats to FICSOC-Pulse-Telemetry using STRIDE, with additional attention to payment-state integrity, distributed fraud, provider ambiguity, multi-tenancy and operational resilience.

Severity is an initial engineering assessment:
- **Critical:** compromise can directly undermine transaction integrity, tenant isolation, privileged control or protected data at material scale.
- **High:** substantial confidentiality, integrity or availability impact, or a credible route to financial harm.
- **Medium:** bounded impact or a threat requiring additional preconditions.
- **Low:** limited impact with effective compensating controls.

Severity must be reassessed for each institutional deployment using likelihood, exposure, business impact and existing controls. These labels are not a formal regulatory risk rating.

# 2. SECURITY OBJECTIVES

Protect:
1. Transaction observation integrity.
2. Detection-engine availability and correctness.
3. Tenant isolation.
4. Identity confidentiality.
5. Provider-event authenticity.
6. Audit integrity and reconstructability.
7. Reconciliation correctness.
8. Incident evidence integrity.
9. Deterministic enforcement.
10. Administrative separation of duties.

# 3. TRUST BOUNDARIES

- **TB-01:** External customer, merchant, agent and channel interfaces.
- **TB-02:** Institutional API gateway and service identity.
- **TB-03:** FPT ingestion and processing services.
- **TB-04:** Redis behavioural detection infrastructure.
- **TB-05:** PostgreSQL persistence infrastructure.
- **TB-06:** External payment providers.
- **TB-07:** TSQ reconciliation workers.
- **TB-08:** Institutional fraud authorization/enforcement systems.
- **TB-09:** FICSOC reporting boundary.
- **TB-10:** Human administrators, analysts and operators.
- **TB-11:** Secret-management and cryptographic key boundary.

Every boundary MUST authenticate its caller, validate inputs and enforce least privilege.

# 4. ASSETS

| Asset | Primary security requirement |
|---|---|
| MSISDN-derived identity | Confidentiality |
| Ghana Card-derived identity | Confidentiality |
| SSNIT/TIN/account identifiers | Confidentiality |
| Device/session pseudonyms | Confidentiality and integrity |
| Payment event | Integrity |
| Transaction observation/state | Integrity |
| Provider callback | Authenticity and integrity |
| Redis velocity state | Integrity and availability |
| Fraud decision and policy version | Integrity and auditability |
| Institution identity and tenant scope | Isolation |
| HMAC and signing secrets | Confidentiality |
| Audit chain and evidence | Integrity and availability |
| FICSOC incident bundle | Integrity and confidentiality |
| Policy approval and activation record | Integrity and non-repudiation evidence |
| Reconciliation case and resolution record | Integrity, immutability and non-repudiation evidence |
| Incident report status and receiver evidence | Integrity and non-repudiation evidence |
| Trusted receipt clock (`received_at`) | Integrity |

# 5. STRIDE THREAT REGISTER

## S — SPOOFING

### S-001 — Forged provider callback
**Severity: CRITICAL**

Threat: An attacker submits a fabricated `SUCCESSFUL` callback or impersonates a provider.

Impact: False settlement observation, misleading reconciliation and downstream operational or financial harm.

Controls:
- Provider-specific authentication and signature validation where supported.
- Constant-time MAC comparison.
- Authenticated transport.
- Transaction and tenant reference correlation.
- Timestamp freshness and replay controls where supported.
- Idempotency and durable provider-event evidence.
- No settlement based solely on callback body text.

Verification:
- Unsigned and forged callback tests.
- Altered payload tests.
- Valid-looking reference with wrong tenant tests.
- Replayed valid callback tests.
- No invalid event may establish `SETTLED`.

### S-002 — Forged institutional identity
**Severity: CRITICAL**

Threat: Caller submits another institution's ID or manipulates tenant claims.

Impact: Cross-tenant disclosure or unauthorized mutation.

Controls:
- mTLS service identity and short-lived JWT claims.
- Issuer, audience, expiry, not-before and algorithm validation.
- Tenant derived from authenticated context.
- Tenant-scoped application queries and database controls.
- No trust in request-body tenant fields.

Verification:
- Institution-A credential attempts to read/write Institution-B records.
- Forged, expired and wrong-audience JWT tests.

### S-003 — Device identity spoofing or rotation
**Severity: HIGH**

Threat: Attacker rotates or fabricates device fingerprints to evade correlation, or causes false linkage between unrelated customers.

Impact: Reduced detection effectiveness, false positives or inappropriate blocks.

Controls:
- Treat fingerprints as probabilistic signals, not cryptographic identity.
- Correlate multiple independent dimensions.
- Track fingerprint confidence and change patterns.
- Do not block solely on one fingerprint.
- Calibrate false-positive rates in institution-specific staging.

Verification:
- Fingerprint rotation and spoofing simulations.
- False-linkage tests with unrelated synthetic subjects.
- Detection robustness tests across multiple identity dimensions.

## T — TAMPERING

### T-001 — Redis velocity-state manipulation
**Severity: HIGH**

Threat: Attacker or compromised service resets, corrupts or evicts counters, or exploits non-atomic updates.

Impact: Swarm activity evades detection or produces false positives.

Controls:
- Redis ACLs and network isolation.
- Atomic Lua scripts/equivalent primitives.
- Tenant/version namespacing and bounded TTLs.
- Resource limits and keyspace monitoring.
- Explicit degraded state on Redis failure.
- Durable accepted-event evidence and recovery policy.

Verification:
- Concurrent insertion tests.
- Duplicate member tests.
- Key deletion/eviction tests.
- Redis outage and restart tests.
- Cluster hash-slot compatibility tests.

### T-002 — Transaction-state inversion
**Severity: CRITICAL**

Threat: Delayed, forged or conflicting callback, TSQ result, worker or human attempts an invalid state transition. This includes definitive `FAILED` to `SETTLED`, and "laundering" a terminal state through `RECONCILIATION_REQUIRED` or a reconciliation case.

Impact: Incorrect payment status and downstream financial/operational harm.

Controls:
- Explicit, complete state machine (SPEC §11.2). `FAILED` and `REVERSED` are terminal.
- No transition from `SETTLED`, `FAILED` or `REVERSED` into `RECONCILIATION_REQUIRED`.
- Contradictory evidence opens a separate, immutable `CONTRADICTORY_EVIDENCE` case with immutable `origin_state`. The transaction state, version and history are unchanged.
- Only `PENDING_PROVIDER`-origin cases can change transaction state.
- Idempotent case creation per logical evidence item.
- Row lock or versioned compare-and-swap.
- Immutable transition history and append-only case events.
- No timeout-to-failure inference.

Verification:
- Attempt all prohibited transitions directly, through reconciliation cases and through manual resolution.
- Race concurrent callbacks and TSQ responses.
- Verify a `FAILED` transaction remains `FAILED`, with an unchanged version and history, when contradictory success arrives. Exactly one exception case exists, with `origin_state = FAILED`.
- Verify the same for `SETTLED` and `REVERSED` origins.
- Attempt to resolve a `FAILED`-origin case with a target of `SETTLED`. It must be rejected.
- Attempt to update a case's `origin_state`. It must be rejected.

### T-003 — Rule configuration tampering
**Severity: HIGH**

Threat: Unauthorized person lowers thresholds, disables rules or changes decision precedence.

Impact: Fraud detection bypass, false blocks or institutional control failure.

Controls:
- Tenant-scoped RBAC.
- Policy versioning and immutable approved content hash.
- Two-person production approval.
- Proposer cannot approve or activate own version. Only `POLICY_APPROVER` may approve or activate.
- Approval and activation are separate operations and separate audit events.
- Single-use approval bound to the exact content hash. Activation consumes it.
- Audit of proposal, approval and activation.
- Rollback to a previously approved version, requiring fresh approval.
- Alert on production policy changes.

Verification:
- Unauthorized edit/approval/activation returns 403.
- Self-approval fails. Self-activation fails.
- `POLICY_EDITOR` cannot activate.
- Mutation after approval invalidates approval.
- Reuse of a consumed approval fails, including under concurrent activation.
- Approval and activation produce two distinct audit events.
- Cross-tenant policy access fails.

### T-004 — Audit-record modification or chain fork
**Severity: CRITICAL**

Threat: Compromised service or administrator modifies/deletes history, reorders events or creates competing chain heads.

Impact: Loss of trustworthy investigation and repudiation evidence.

Controls:
- Append-only application interface.
- Least-privilege database roles.
- Per-institution concurrency-safe chain sequence.
- Canonical versioned serialization.
- Previous hash and event hash.
- Protected chain head.
- Periodic external anchoring or independently controlled immutable storage.
- Monitoring privileged database actions.

Verification:
- Application identity cannot UPDATE/DELETE audit history.
- Concurrent appends produce one verifiable sequence.
- Tampered payload, reordered sequence and altered chain head are detected.
- Reconciliation case records and incident report evidence cannot be updated or deleted by the application identity.
- External anchor mismatch is detectable where anchoring is deployed.

### T-005 — Event timestamp manipulation
**Severity: HIGH**

Threat: A client back-dates or forward-dates `occurred_at` to move events out of, or into, velocity windows. The aim is to evade swarm detection or inflate another subject's velocity.

Impact: Distributed swarm evasion, false positives or poisoned velocity state.

Controls:
- Server-controlled `received_at` is the only velocity scoring clock (SPEC §9.2, FPT-TS-01).
- `occurred_at` is validated metadata, never a ZSET score.
- Events outside the skew tolerance are excluded from scoring, durably recorded with `EXCLUDED_CLOCK_SKEW` and audited (SPEC §7.2, FPT-TS-02).
- Excluded events never receive a velocity-based `ALLOW`.
- Bounded `clock_skew` rejection metric and alerting on exclusion rates.

Verification:
- Submit events with past and future `occurred_at` inside and outside tolerance. ZSET scores equal `received_at`, and window counts are unaffected by `occurred_at`.
- Out-of-tolerance events are absent from every ZSET, present in durable storage and the audit trail with their reason, and never `ALLOW` on velocity grounds.
- Property test: arbitrary `occurred_at` values never change window membership.

## R — REPUDIATION

### R-001 — Institution disputes security decision
**Severity: MEDIUM**

Threat: Institution or operator disputes that an event was evaluated, blocked, reviewed or degraded.

Impact: Investigation delay, contractual dispute or inability to evidence control operation.

Controls:
- Unique event, decision and correlation IDs.
- Trusted timestamps.
- Rule-set version and triggered rules.
- Evidence references and hashes.
- Distinguish detection, decision, transmission and acknowledged enforcement.
- Signed/exportable incident evidence.

Verification:
- Reconstruct a decision from stored evidence.
- Prove whether the institutional enforcement point acknowledged a block.
- Detect missing or inconsistent decision evidence.

### R-002 — Provider disputes callback receipt or content
**Severity: MEDIUM**

Threat: Provider/institution disputes callback origin, delivery, content or processing.

Impact: Delayed reconciliation and disputed payment status.

Controls:
- Provider event reference.
- Signature-validation outcome.
- Payload hash.
- Trusted receipt timestamp.
- Correlation and idempotency references.
- Retain only contractually justified, minimized evidence.

Verification:
- Reconstruct callback validation and processing without raw PII.
- Verify payload hash and timestamp evidence.

### R-003 — False incident reporting status
**Severity: HIGH**

Threat: An incident is represented as reported to the receiving authority when it was only queued, sent or exported. Or a reported status is fabricated, altered or retracted.

Impact: Misrepresentation of regulatory or institutional reporting, missed reporting obligations and disputed evidence.

Controls:
- Report status (per incident) is separate from delivery status (per submission) (SPEC §17.1).
- `REPORTED` requires receiver evidence: either an adapter acknowledgement reference or a manual receiver reference recorded by `INCIDENT_REPORTER` (SPEC §17.2).
- Queueing, sending, HTTP success without acknowledgement semantics, and export generation never set `REPORTED` or `ACKNOWLEDGED`.
- `REPORTED` is irreversible. Supplementary submissions do not alter it.
- Transactional outbox and idempotent submissions.
- Audit events for authorization, submission, acknowledgement and report-status change.

Verification:
- Queue, send and export an incident without receiver evidence. It stays `PENDING_REPORT`.
- `ACKNOWLEDGED` without `receiver_acknowledgement_ref` is rejected.
- A delivery `FAILED` leaves `PENDING_REPORT` and escalates.
- A non-`INCIDENT_REPORTER` cannot record a manual submission.
- `REPORTED` cannot transition back.

## I — INFORMATION DISCLOSURE

### I-001 — Raw MSISDN leakage
**Severity: HIGH**

Threat: Raw phone numbers appear in logs, Redis keys, traces, metrics or incident payloads.

Impact: Customer privacy breach and misuse of personal data.

Controls:
- HMAC pseudonymization.
- Structured logging allowlist.
- Redaction and minimization.
- Metric label restrictions.
- Automated leakage scanning.

Verification:
- Inject synthetic `+233` values and scan all output surfaces.

### I-002 — Cross-tenant information leakage
**Severity: CRITICAL**

Threat: Institution retrieves another institution's events, transactions, decisions, policies or incident evidence.

Impact: Material confidentiality breach and possible regulatory consequences.

Controls:
- Authenticated tenant context.
- Tenant-scoped queries.
- Database row-level security as defence in depth.
- Object-level authorization.
- Non-enumerating error behaviour for unauthorized resources.

Verification:
- IDOR, enumeration, forged tenant and cross-tenant reference tests.

### I-003 — Ghana Card, SSNIT, TIN or account identifier disclosure
**Severity: HIGH**

Threat: Protected identifiers appear in stored events, logs, traces, metrics, provider evidence or incident exports.

Impact: Identity misuse and personal-data exposure.

Controls:
- Input minimization.
- Identifier-specific normalization and pseudonymization.
- No raw protected identifier in default payloads.
- Encrypted, access-controlled exceptional retention only where approved.
- Retention and deletion schedule.

Verification:
- Synthetic pattern scans across every persistence and output surface.
- Test malformed and alternate-format identifiers.

### I-004 — HMAC or provider secret disclosure
**Severity: CRITICAL**

Threat: Pseudonymization keys, webhook secrets, JWT signing keys or provider credentials leak through source, logs, diagnostics or exception traces.

Impact: Identity correlation compromise, callback forgery or service impersonation.

Controls:
- External secret manager/protected runtime facility.
- Key versioning and rotation.
- Restricted access and service separation.
- No secret serialization or debug output.
- Startup validation without printing secret values.
- Secret scanning in CI and repository history.

Verification:
- Inspect logs, exceptions, configuration output, build artifacts and Git history using synthetic canary secrets.

## D — DENIAL OF SERVICE

### D-001 — Distributed low-and-slow agent swarm
**Severity: HIGH**

Threat: Automated clients distribute attempts across rotating MSISDNs, device signals, network identities and USSD sessions to evade single-IP rate limits.

Impact: Fraud probing succeeds or detection capacity is overwhelmed.

Controls:
- Multi-dimensional behavioural aggregation.
- Multiple sliding windows.
- Deterministic versioned thresholds.
- Per-tenant quotas and backpressure.
- Bounded Redis scripts and cardinality.
- Human-review/step-up policies for uncertain clusters.

Verification:
- Controlled synthetic swarm simulation.
- Compare single-IP baseline with distributed identity pattern.
- Measure detection latency and false-positive behaviour.

### D-002 — Redis exhaustion/high-cardinality attack
**Severity: HIGH**

Threat: High-cardinality event injection exhausts Redis memory or CPU.

Impact: Loss of behavioural detection and degraded event processing.

Controls:
- Per-tenant quotas.
- Key cardinality limits.
- TTLs and bounded scripts.
- Event size limits.
- Redis memory alarms and capacity controls.
- Explicit degraded handling.

Verification:
- Synthetic high-cardinality load.
- Verify memory bounds, rejection/backpressure and no implicit ALLOW.

### D-003 — Reconciliation worker/provider exhaustion
**Severity: HIGH**

Threat: Large numbers of ambiguous transactions cause unbounded TSQ calls or exhaust provider rate limits.

Impact: Provider/API outage, delayed resolution and operational backlog.

Controls:
- Bounded queues.
- Per-provider rate limits.
- Retry budget of 8 attempts by default.
- Exponential backoff with full jitter.
- Distributed leases and fencing tokens.
- Dead-letter/escalation workflow.
- No payment re-initiation because TSQ timed out.

Verification:
- Provider outage simulation.
- Verify bounded request rate and eventual escalation.

### D-004 — Mandatory detection dependency outage
**Severity: CRITICAL**

Threat: Redis or another required policy dependency becomes unavailable and the service defaults to ALLOW.

Impact: Protected transactions may proceed without required fraud evaluation.

Controls:
- Explicit `DEGRADED` outcome.
- Dependency readiness checks before ALLOW.
- Institution-configured handling per transaction class.
- No implicit fail-open.
- Circuit breaker and alerting.
- Recovery and state-rebuild procedure.

Verification:
- Disable Redis and required policy dependencies during active load.
- Prove no protected action receives an unqualified ALLOW.

## E — ELEVATION OF PRIVILEGE

### E-001 — Unauthorized manual reconciliation
**Severity: CRITICAL**

Threat: Low-privilege user forces a transaction state change, approves their own proposal, or uses manual resolution to change the state of a `SETTLED`, `FAILED` or `REVERSED` transaction.

Impact: Transaction-state corruption and misleading payment evidence.

Controls:
- Distinct proposal (`RECONCILIATION_OPERATOR`) and approval (`RECONCILIATION_APPROVER`) roles.
- Per-action identity separation: approver ≠ proposer.
- Two-person approval for every manual case resolution.
- Resolution outcomes constrained by immutable `origin_state`.
- Mandatory reason and evidence.
- State-machine validation.
- Version/fencing checks.
- Immutable audit trail.
- Permanent FAILED-to-SETTLED prohibition.

Verification:
- Read-only user cannot propose.
- Operator cannot approve own proposal.
- `RECONCILIATION_OPERATOR` without `RECONCILIATION_APPROVER` cannot approve anyone's proposal.
- `RECONCILIATION_APPROVER` approval of a self-authored proposal fails.
- An approved resolution of a `FAILED`-, `SETTLED`- or `REVERSED`-origin case leaves transaction state unchanged.
- Invalid target state is rejected.
- Stale version/fencing token is rejected.
- `POST /v1/transactions/{id}/reconcile` with a target state is rejected.

### E-002 — Policy administrator privilege abuse
**Severity: CRITICAL**

Threat: Compromised or malicious administrator disables controls or activates a weakened production policy.

Impact: Fraud controls bypassed across an institution.

Controls:
- Least privilege.
- Strong human authentication/MFA at institutional boundary.
- Two-person production approval.
- Immutable content hash and single-use approval.
- Proposer cannot approve/activate. Activation restricted to `POLICY_APPROVER`.
- Approval and activation as separate audit events.
- `INSTITUTION_ADMIN` cannot grant roles to itself.
- Policy activation alerts and rollback.
- Audited change history.

Verification:
- Self-approval and unauthorized activation tests.
- Post-approval content alteration test.
- Unauthorized role escalation test, including administrator self-grant.

### E-003 — Reconciliation worker identity abuse
**Severity: HIGH**

Threat: Compromised worker uses broad credentials to mutate unrelated transactions or tenants.

Impact: Unauthorized state changes, data exposure or denial of service.

Controls:
- Worker-specific identity and scoped database permissions.
- Tenant and transaction scope.
- Fencing tokens and short-lived leases.
- Provider credentials limited to required operations.
- No administrative policy permissions.
- No manual-resolution permissions. Workers cannot resolve cases originating from `SETTLED`, `FAILED` or `REVERSED`, or cases with unresolved source disagreement.
- Worker actions fully audited.

Verification:
- Worker attempts cross-tenant and unrelated transaction operations.
- Expired worker attempts stale commit.
- Worker attempts policy administration.
- Worker attempts to resolve a `FAILED`-origin case.
- Worker attempts to propose or approve a manual resolution.

# 6. CROSS-CUTTING ATTACK SCENARIOS

## Scenario A — Delayed Mobile Money callback

1. Customer initiates payment.
2. Provider processes request.
3. Callback is delayed or lost.
4. Observation remains `PENDING_PROVIDER` or moves to `RECONCILIATION_REQUIRED`.
5. TSQ obtains authoritative status.
6. Worker validates transaction version and fencing token.
7. Permitted transition is appended.
8. Late callback is independently authenticated and idempotently recorded.

Expected: no duplicate transition and no timeout-based false failure.

## Scenario B — Distributed agent swarm

1. Automated clients rotate subject identifiers.
2. Attempts span multiple network identities and sessions.
3. Low-value probes occur across several time windows.
4. Device/session/behavioural correlations accumulate.
5. Deterministic policy returns BLOCK, STEP_UP or REVIEW.
6. Institutional enforcement point returns an acknowledgement or failure.
7. Evidence is retained with pseudonymous references.

Expected: detection does not depend solely on source IP and the system does not claim enforcement without acknowledgement.

## Scenario C — Replay of valid callback

1. A valid callback is captured.
2. The callback is submitted repeatedly.
3. Signature remains valid but idempotency/replay identity is unchanged.
4. Duplicate logical processing is rejected.

Expected: one logical provider event and one permitted state transition.

## Scenario D — Redis outage

1. Required detection dependency becomes unavailable.
2. Health evaluation detects the outage.
3. Decision returns `DEGRADED`.
4. Institution-specific handling is invoked.
5. Operational alert is emitted.

Expected: no silent ALLOW.

## Scenario E — Definitive FAILED followed by contradictory SUCCESSFUL

1. Provider failure evidence is authenticated and validated.
2. Observation becomes definitively `FAILED`.
3. Later success callback arrives.
4. Callback authenticity and correlation are evaluated. Unauthenticated or uncorrelated callbacks are rejected and open no case.
5. A separate immutable `CONTRADICTORY_EVIDENCE` case is opened with `origin_state = FAILED`. Duplicate deliveries do not open further cases.
6. The transaction remains `FAILED` with an unchanged state version. Transition history is untouched.
7. Authorized human investigation follows. The case resolves only through two-person resolution, to an outcome that does not change transaction state, or by referral to a new linked case.

Expected: no direct or indirect FAILED-to-SETTLED transition, and no FAILED-to-RECONCILIATION_REQUIRED transition.

## Scenario F — Clock-skewed event

1. A client submits an event with `occurred_at` 20 minutes in the past.
2. Authentication, schema and tenant validation succeed.
3. Skew exceeds the 300-second tolerance.
4. The event is durably stored with `EXCLUDED_CLOCK_SKEW` and audited with its reason.
5. No velocity window is updated.
6. The decision is not a velocity-based `ALLOW` (outcome per SPEC OI-01).

Expected: client time cannot move events between windows, and skewed events are never silently accepted.

## Scenario G — Manual resolution of an ambiguous payment

1. TSQ budget is exhausted for a `RECONCILIATION_REQUIRED` transaction (`origin_state = PENDING_PROVIDER`).
2. Case is escalated. The transaction stays `RECONCILIATION_REQUIRED`.
3. A `RECONCILIATION_OPERATOR` proposes `RESOLVED_SETTLED` with authoritative evidence, reason and rationale.
4. A distinct `RECONCILIATION_APPROVER` approves.
5. The commit verifies the expected state version and applies T5.
6. Proposal, approval and resolution are separate audit events.

Expected: no single identity can change transaction state, and a version change between proposal and commit causes rejection.

## Scenario H — Incident reporting without an approved endpoint

1. An incident is detected.
2. `INCIDENT_REPORTER` authorizes submission. A signed, versioned export is generated, and report status is `PENDING_REPORT`.
3. The export is submitted manually.
4. The receiver issues a reference. `INCIDENT_REPORTER` records it as receiver evidence.
5. Report status becomes `REPORTED` with `report_evidence_ref`.

Expected: export or queueing alone never yields `REPORTED`.

# 7. INITIAL RISK SUMMARY

Requirement IDs refer to SPEC v1.0.2 Appendix A. Invariant numbers refer to SPEC §22.1.

| Threat | Severity | SPEC requirement IDs | Invariants |
|---|---|---|---|
| S-001 Forged provider callback | Critical | FPT-WH-01, FPT-C04, FPT-C07 | 3, 5 |
| S-002 Forged institutional identity | Critical | FPT-AZ-01, FPT-EV-01, FPT-C07 | 4 |
| S-003 Device identity spoofing/rotation | High | FPT-VE-01, FPT-PS-01, §9.4 | 8 |
| T-001 Redis velocity manipulation | High | FPT-VE-01, FPT-VE-02, FPT-C03 | 8 |
| T-002 Transaction-state inversion | Critical | FPT-C05, FPT-SM-01…07, FPT-RC-01 | 1, 2, 3, 7, 18, 19, 24 |
| T-003 Rule configuration tampering | High | FPT-PA-01, FPT-PA-02, FPT-AZ-02 | 14, 23 |
| T-004 Audit modification/chain fork | Critical | FPT-AU-01, FPT-C08, FPT-PA-02 | 16, 24 |
| T-005 Event timestamp manipulation | High | FPT-TS-01, FPT-TS-02 | 21, 22 |
| R-001 Decision repudiation | Medium | FPT-C08, FPT-DC-01, FPT-DC-03 | 12 |
| R-002 Provider callback repudiation | Medium | FPT-WH-01, FPT-SM-04 | 3 |
| R-003 False incident reporting status | High | FPT-IN-01, FPT-IN-02, FPT-IN-03 | 17 |
| I-001 MSISDN disclosure | High | FPT-C06, FPT-PS-01, FPT-OB-01 | 10 |
| I-002 Cross-tenant disclosure | Critical | FPT-AZ-01 | 4 |
| I-003 Ghana Card/SSNIT/TIN/account disclosure | High | FPT-C06, FPT-PS-01, FPT-OB-01 | 10 |
| I-004 Secret disclosure | Critical | FPT-C06, FPT-PS-01, FPT-DM-01 | 10 |
| D-001 Distributed swarm | High | FPT-VE-01, FPT-TS-01, FPT-PF-01 | 8, 21 |
| D-002 Redis exhaustion | High | FPT-VE-03 | 13 |
| D-003 TSQ exhaustion | High | FPT-RC-02, FPT-SM-07 | 7 |
| D-004 Detection dependency outage | Critical | FPT-C07, FPT-DC-02, FPT-VE-03 | 13 |
| E-001 Unauthorized manual reconciliation | Critical | FPT-RC-03, FPT-AZ-02, FPT-SM-06 | 1, 15, 19 |
| E-002 Policy administrator abuse | Critical | FPT-PA-01, FPT-PA-02, FPT-AZ-02 | 14, 23 |
| E-003 Worker identity abuse | High | FPT-RC-01, FPT-SM-06, FPT-AZ-01 | 4, 11, 20 |

# 8. RESIDUAL RISKS AND EXTERNAL DEPENDENCIES

The repository cannot independently control:
- Provider API availability and correctness.
- Provider TSQ semantics and response freshness.
- Provider webhook authentication contract.
- Institutional payment authorization implementation.
- Mobile network reliability.
- Device fingerprint quality.
- FICSOC endpoint, schema and acknowledgement availability.
- Institutional operational response.
- Institution-specific legal basis, retention and transfer assessments.
- Regulatory interpretation and formal compliance determinations.

These must be documented and validated for each institutional engagement.

# 9. SECURITY ACCEPTANCE

The system MUST NOT be accepted if:
- Any Critical threat has an unmitigated exploitable path.
- Provider authenticity is not verified according to the applicable provider contract.
- Cross-tenant isolation fails.
- Definitive FAILED can become SETTLED.
- Raw protected identifiers appear in prohibited locations.
- Redis failure produces implicit ALLOW.
- Audit history can be silently rewritten or forked without detection.
- Stale worker authority can commit.
- Two-person approval can be bypassed.
- A block is represented as enforced without institutional acknowledgement.
- A contradiction case or manual resolution changes the state of a `SETTLED`, `FAILED` or `REVERSED` transaction.
- Client-supplied time influences velocity window membership.
- An incident is represented as `REPORTED` without receiver evidence.

**END OF THREAT MODEL**
