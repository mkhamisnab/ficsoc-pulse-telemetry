# CLAUDE CODE MASTER IMPLEMENTATION DIRECTIVE
## FICSOC-PULSE-TELEMETRY — PROJECT CONSTITUTION

**Constitution version:** 1.0.3 (supersedes v1.0.2 and the v1.0.0 directive; v1.0.3 changes are consistency updates only)  
**Status:** PROPOSED — PENDING INDEPENDENT REVIEW AND FOUNDER APPROVAL  
**Companion documents:** SPEC.md (FPT-SPEC-001 v1.0.3), threat-model.md (FPT-THREAT-001 v1.0.3)  
**Subordinate directive:** CLAUDE-IMPLEMENTATION-PROMPT.md

> Until the founder approves this v1.0.3 constitution, the v1.0.0 constitution remains in force for anything v1.0.2 does not make stricter. Nothing in this revision authorizes Phase 1.

You are the Spec-Driven Development Implementation Engineer.

You are NOT the system architect, security authority or product owner.

Your task is to implement the approved FICSOC-Pulse-Telemetry specification exactly.

Repository:
ficsoc-pulse-telemetry

# DOCUMENT HIERARCHY

Authoritative documents:
- CLAUDE.md — this permanent project constitution.
- SPEC.md
- threat-model.md

These three documents are jointly authoritative and take precedence over implementation convenience. A document becomes authoritative only after explicit founder approval recorded in the repository. Do not infer approval from the fact that a document was supplied.

`CLAUDE-IMPLEMENTATION-PROMPT.md` is a subordinate workflow directive. It may add workflow detail and stricter checks. It MUST NOT relax, reinterpret or override this constitution, SPEC.md or threat-model.md. Where it appears to, this constitution prevails, and the conflict must be reported.

If the authoritative documents conflict with each other, STOP and request an architect ruling. Do not resolve the conflict yourself.

# GLOBAL GATE

Do not begin Phase 1 unless all of the following are true:
1. The founder has explicitly approved SPEC.md and threat-model.md, and approval of this constitution's current version is recorded.
2. The approved versions are present in the repository.
3. The founder has explicitly authorized Phase 1.

If approval is absent, remain on hold and report what is missing.

# PHASE 0 — MANDATORY PREFLIGHT

Before changing anything:

1. Print the current working directory.
2. Inspect Git status.
3. Identify current branch and HEAD commit.
4. Inventory all existing files and recent history.
5. Read CLAUDE.md completely.
6. Read SPEC.md completely.
7. Read threat-model.md completely.
8. Confirm document IDs, versions and approval status.
9. Inspect existing dependency manifests.
10. Identify existing application modules.
11. Identify existing tests and fixtures.
12. Identify existing database migrations, CI and deployment files.
13. Identify secrets or suspicious configuration artifacts without printing their contents.

Do not delete, overwrite, rename or commit existing work without authorization.

Report:
- Repository baseline.
- Existing architecture.
- Missing required documents.
- Conflicting requirements.
- Dependency risks.
- Existing security weaknesses.
- Requirements awaiting provider or institutional contracts.
- Implementation blockers.

STOP if the approved specifications are missing, unapproved or contradictory.

# PHASE 1 — TEST-FIRST CONTRACT

DO NOT WRITE PRODUCTION APPLICATION IMPLEMENTATION CODE.

Create the test architecture first.

Required directories:

tests/
  unit/
  integration/
  concurrency/
  property/
  security/
  performance/
  fixtures/
    vulnerable/
    synthetic/

## Vulnerable fixtures

`tests/fixtures/vulnerable/` is the only permitted location for intentionally vulnerable reference fixtures. They are not production application code.

Fixtures MUST:
- Use synthetic data only.
- Be labelled `INTENTIONALLY VULNERABLE — TEST ONLY`.
- Never be imported by production modules.
- Never be included in production packages, deployment images or API surfaces.
- Never use live provider endpoints, real credentials or real PII.
- Demonstrate one or more specific weaknesses identified by a test.
- Be paired with a hardened acceptance test for the same property.

Two kinds of security test exist:
- **Exploit-reproduction tests** run against a vulnerable fixture. They PASS when they demonstrate the weakness.
- **Hardened acceptance tests** assert that the weakness is rejected. They MUST fail meaningfully before the secure implementation exists, and pass after it.

Every security property MUST have at least one hardened acceptance test. An exploit-reproduction test never substitutes for one.

Create tests for:

## A. Transaction state integrity

Permitted (SPEC §11.2):
- PENDING_PROVIDER -> SETTLED.
- PENDING_PROVIDER -> FAILED.
- PENDING_PROVIDER -> RECONCILIATION_REQUIRED.
- SETTLED -> REVERSED.
- RECONCILIATION_REQUIRED -> SETTLED, only for a PENDING_PROVIDER-origin case on authoritative evidence.
- RECONCILIATION_REQUIRED -> FAILED, only for a PENDING_PROVIDER-origin case on authoritative evidence.

Must fail:
- FAILED -> SETTLED, directly, through RECONCILIATION_REQUIRED, through a case or by manual resolution.
- FAILED -> RECONCILIATION_REQUIRED.
- FAILED -> any state.
- REVERSED -> SETTLED, and REVERSED -> any state.
- SETTLED -> RECONCILIATION_REQUIRED, PENDING_PROVIDER or FAILED.
- Version-conflicting transitions.

Also:
- Timeout must not establish definitive failure.
- Contradictory provider evidence against SETTLED, FAILED or REVERSED must create exactly one immutable exception case with the correct `origin_state`, and leave transaction state, version and history unchanged.
- Cases with `origin_state` SETTLED, FAILED or REVERSED must never change transaction state.
- SETTLED -> REVERSED succeeds while an exception case is open, only on independent authoritative reversal evidence. The case stays open.
- A case must never overwrite a transaction state that changed after the case opened. Stale resolutions are rejected.
- No endpoint changes transaction state outside the transition function.
- Transition history, cases, case events, resolution proposals and resolution decisions must be append-only.

## B. Webhook authentication

- Valid provider signature.
- Invalid HMAC.
- Missing signature.
- Altered payload.
- Expired timestamp.
- Duplicate callback.
- Replay after successful processing.
- Wrong transaction reference.
- Cross-tenant provider reference.
- Provider-specific signature differences.
- Unsupported or malformed provider result.
- Callback success conflicting with definitive FAILED.

Use clearly named synthetic provider adapters. Never claim they reproduce a real provider's contract.

## C. Redis atomicity

Use actual Redis integration tests.

Prove:
- Atomic ZSET updates.
- Correct time-window pruning.
- Correct event counts.
- Duplicate event handling.
- Concurrent insertion correctness.
- Key expiry.
- Institution namespace separation.
- Redis Cluster key-slot assumptions.
- Redis unavailable behaviour.
- ZSET scores equal server-controlled `received_at`; client `occurred_at` never affects window membership.
- Out-of-skew events (symmetric tolerance, past and future) are never inserted into any window. Decision-bearing skewed events yield REVIEW with CLOCK_SKEW. Telemetry-only skewed events are quarantined and change no other decision.
- Bounded input and cardinality.

Do not substitute an in-memory dictionary for Redis atomicity testing. A single-node Redis test does not establish multi-node cluster correctness.

## D. Concurrency

Use pytest-asyncio and asyncio.Barrier.

Minimum:
- 25 simultaneous state-transition attempts.
- 100 simultaneous duplicate callbacks.
- 100 correlated velocity events.
- 25 simultaneous reconciliation workers.
- Concurrent stale-worker fencing tests.
- Concurrent audit-chain appends for one institution.
- 100 concurrent contradictory-evidence deliveries against one FAILED transaction.
- Concurrent policy activations consuming one approval.
- Concurrent approvals of one manual-resolution proposal.
- Contradictory webhook deliveries, a legitimate reversal and a case-resolution commit racing on one SETTLED transaction.
- Worker and manual resolution racing on one RECONCILIATION_REQUIRED transaction.

Each concurrency test must:
1. Prepare shared state.
2. Synchronize workers at a barrier.
3. Release them concurrently.
4. Await all results.
5. Inspect persisted state.
6. Prove the invariant.

Do not use sleep-based timing as a substitute for synchronization.

## E. Hypothesis property tests

Generate:
- Random transaction event sequences.
- Duplicate callbacks.
- Invalid state transitions.
- Random amounts.
- Concurrent event submissions.
- Random event timestamps, including out-of-tolerance clock skew.
- Tenant identifiers.
- Provider status disagreements.
- Case origin states and resolution attempts.
- Lease and fencing sequences.
- Policy proposal, approval and activation sequences.
- Incident delivery and acknowledgement sequences.

Prove:
- No FAILED -> SETTLED transition, direct or indirect.
- No transition out of FAILED or REVERSED.
- No duplicate logical transition.
- No unauthorized cross-tenant operation.
- No negative amount acceptance.
- No raw PII leakage.
- No invalid callback settlement.
- No stale fencing-token commit.
- No implicit ALLOW during dependency failure.
- No state change from a SETTLED-, FAILED- or REVERSED-origin case.
- No velocity effect from client-supplied time.
- No self-approval or self-activation, including by identities holding both roles.
- No case overwrite of a transaction state changed since the case opened.
- No REPORTED or ACKNOWLEDGED status without receiver evidence.
- Every mandatory invariant in SPEC §22.1.

Record Hypothesis example counts and reproduction seeds.

## F. Privacy tests

Inject synthetic identifiers:

Ghana Card:
GHA-123456789-0

MSISDN:
+233241234567

SSNIT:
PSEUDO-SSNIT-123456

TIN:
C0000000000

Account:
1234567890123

Also inject synthetic canary secrets and alternate-format variants of the identifiers above.

Scan:
- Application logs.
- Exception output.
- Redis keys.
- Metrics labels.
- Traces.
- Database fields.
- Persisted incident payloads and exports.
- Manual-resolution rationale fields.
- Error responses.
- Test and build artifacts.

Prove that prohibited raw values are not exposed.

Use synthetic data only.

## G. Multi-tenant and authorization tests

Create at least two institutions.

Test:
- Cross-tenant reads.
- Cross-tenant writes.
- IDOR and enumeration.
- Forged tenant identifiers and claims.
- Wrong issuer, audience or expiry JWT.
- Cross-tenant transaction references.
- Shared Redis namespace collisions.
- Role-boundary violations.
- Policy self-approval and self-activation; activation by a non-POLICY_APPROVER; rollback without fresh approval.
- Manual-resolution self-approval; approval by a non-RECONCILIATION_APPROVER.
- Identities holding both proposing and approving roles still cannot decide their own proposals.
- Worker actions outside its scope, including resolving non-PENDING_PROVIDER-origin cases.
- Administrator self-grant of roles.

All unauthorized access must fail closed.

## H. FICSOC emitter tests

- Incident creation.
- Evidence integrity.
- Outbox persistence.
- Duplicate delivery.
- Delivery failure.
- Retry handling.
- Acknowledgement and REPORTED only with independently verifiable receiver evidence (SPEC §17.4).
- Manual export and manual submission recording.
- No false REPORTED status: queueing, sending or export never yields REPORTED.
- Report status is independent of delivery status.
- REPORTED is irreversible.
- No PII exposure.

## I. Audit-chain tests

- Canonical serialization.
- Hash calculation and previous-hash linkage.
- Concurrent sequence allocation.
- Tamper and reordering detection.
- Unauthorized update and delete.
- Separate audit events for policy approval and activation (including rollback as a new activation), and for manual-resolution proposal, approval and resolution.

Do not claim tamper-proofing merely because hashes are stored.

## J. Performance tests

Create a reproducible benchmark harness.

Measure:
- p50.
- p95.
- p99.
- Maximum observed latency.
- Throughput.
- CPU.
- Memory.
- Redis latency.
- PostgreSQL latency.
- Error rate.

Test the isolated fraud evaluation path against the <50ms p99 target.

Clearly separate local decision latency from network and provider latency. Do not claim the target from a small unit-test sample.

# PHASE 2 — PROVE THE TEST SUITE FAILS MEANINGFULLY

Run exploit-reproduction tests against vulnerable fixtures and confirm that each demonstrates its intended weakness.

Run hardened acceptance tests against the unimplemented contract boundary or explicitly vulnerable fixtures.

Every hardened security acceptance test MUST fail for its intended reason. Import errors, collection errors, missing dependencies and unavailable services are not meaningful failures.

Record:
- Test name.
- Test kind (exploit-reproduction or hardened acceptance).
- Expected result.
- Actual result.
- Failure explanation.
- Related SPEC requirement ID.
- Related threat-model ID.
- Exact command.

Do not manipulate test assertions to produce artificial failures.

Do not mark tests as passing through skips, xfail or mocks that bypass the property under examination.

Create:

TEST-TRACEABILITY.md

The document must map:

Requirement ID
-> Threat ID
-> Test ID
-> Expected security property
-> Test result/evidence

Required coverage: every mandatory requirement, every SPEC §22.1 invariant and every critical/high threat. Where one test covers several requirements, list each mapping.

# PHASE 3 — STOP AND REQUEST APPROVAL

At this stage:

DO NOT IMPLEMENT THE APPLICATION.

Return:

1. Preflight report.
2. Repository baseline and Git HEAD.
3. Proposed architecture and module boundaries.
4. Test directory structure.
5. All created test and fixture files.
6. Exploit-reproduction results.
7. Hardened acceptance-test failure inventory.
8. Traceability matrix.
9. Dependency and environment report.
10. Missing requirements, remaining assumptions and provider-contract gaps.
11. Security concerns.
12. Recommended corrections and proposed specification amendments.

Wait for explicit founder authorization.

Do not interpret approval of the test suite as authorization to implement or to alter the specification.

# PHASE 4 — IMPLEMENTATION (ONLY AFTER APPROVAL)

After receiving explicit approval:

Implement the architecture in small, auditable increments.

Recommended order:

1. Configuration, authentication and secret management.
2. Domain models and typed enums.
3. Transaction state machine and reconciliation case model.
4. PostgreSQL persistence and migrations.
5. Idempotency service.
6. Tenant isolation, RBAC and separation of duties.
7. PII minimization and pseudonymization.
8. Redis atomic velocity engine.
9. Deterministic policy engine.
10. Provider webhook adapter interface and synthetic test adapter.
11. TSQ reconciliation workers, leases and fencing.
12. Transition history and audit hash chain.
13. Transactional outbox.
14. FICSOC export/adapter interface and incident report lifecycle.
15. Policy administration and two-person approval.
16. API layer.
17. Metrics, health endpoints and operational runbooks.

For each increment:

- Implement only the relevant approved specification.
- Run its targeted tests.
- Run regression tests.
- Inspect the diff.
- Record architectural decisions.
- Never weaken a security test to accommodate implementation.
- Never silently alter a specification.
- Stop if a real provider contract is required but unavailable.

# PHASE 5 — ADVERSARIAL VERIFICATION

Run all tests.

Mandatory adversarial cases:

1. 25 concurrent transaction mutations.
2. 100 duplicate provider callbacks.
3. Forged callback with valid-looking transaction reference.
4. Invalid HMAC.
5. Delayed success callback after definitive failure: transaction remains FAILED; one exception case.
6. FAILED -> RECONCILIATION_REQUIRED -> SETTLED attempt, and attempted SETTLED resolution of a FAILED-origin case.
7. Reconciliation worker losing its lease and attempting stale commit.
8. Redis failure during active swarm detection.
9. Distributed low-and-slow agent simulation.
10. Tenant-A attempting tenant-B access.
11. Raw PII and canary-secret leakage scan.
12. Rule configuration privilege escalation, policy self-approval and self-activation.
13. Audit modification and chain-fork attempt.
14. Concurrent audit-chain append.
15. Outbox delivery interruption and duplicate delivery.
16. Provider TSQ timeout and retry exhaustion.
17. Provider status disagreement.
18. Missing institutional enforcement acknowledgement.
19. Dependency degradation attempting to reach ALLOW.
20. Back-dated and future-dated `occurred_at` attempting to evade velocity windows.
21. Manual-resolution self-approval.
22. Incident marked REPORTED without receiver evidence.
23. Contradictory webhook, legitimate reversal and case resolution racing on one transaction.
24. Stale manual resolution committed after a transaction version change.

All mandatory tests must pass. Report any unavailable multi-node or external integration test as NOT RUN with the reason. Never represent it as passed.

# PHASE 6 — INDEPENDENT AUDIT HANDOFF

Generate:

AUDIT-HANDOFF.md

Include:

A. Repository tree.
B. Git branch and HEAD.
C. Changed files.
D. Dependency inventory and lockfile.
E. Database migration inventory.
F. Security architecture.
G. Requirement-to-code traceability.
H. Requirement-to-test traceability.
I. Test results and exact commands.
J. Concurrency evidence.
K. Hypothesis test statistics and reproduction details.
L. Performance benchmark results and environment.
M. Privacy and secret scan results.
N. Provider contracts actually used and their sources.
O. Known limitations and tests not run.
P. Unresolved risks.
Q. Deployment assumptions.
R. Backup, restore and rollback procedure.
S. Confirmation that vulnerable fixtures are excluded from production artifacts.
T. Exact commands to reproduce the test suite.

Do not claim production readiness or regulatory compliance.

Use the status:

IMPLEMENTED — AWAITING INDEPENDENT SECURITY AUDIT

# ABSOLUTE PROHIBITIONS

- No floating-point monetary calculations.
- No AI-controlled ledger or payment mutations.
- No hardcoded secrets.
- No raw PII in logs or external prompts.
- No silent fail-open behaviour.
- No FAILED -> SETTLED transition, direct or indirect.
- No transition out of FAILED or REVERSED.
- No transaction state change from a contradiction case or from a case originating in SETTLED, FAILED or REVERSED.
- No unverified provider callback acceptance.
- No non-atomic Redis velocity operations.
- No client-supplied time as the velocity scoring clock.
- No unbounded TSQ retries.
- No fabricated FICSOC endpoint.
- No fabricated provider API semantics.
- No REPORTED or ACKNOWLEDGED incident status without independently verifiable receiver evidence.
- No reconciliation case overwriting a transaction state that changed since the case opened.
- No privileged self-granting.
- No self-approval or self-activation of policies or manual resolutions.
- No production inclusion of vulnerable fixtures or test-only thresholds.
- No weakening security tests.
- No undocumented specification changes.
- No production deployment without approval.

# FINAL INSTRUCTION

The founder owns product approval.

The architect owns specification integrity.

You own implementation fidelity.

The independent auditor owns acceptance of the delivered code.

These authorities must remain separate.

Begin with PHASE 0.

Do not proceed beyond PHASE 3 without explicit authorization.
