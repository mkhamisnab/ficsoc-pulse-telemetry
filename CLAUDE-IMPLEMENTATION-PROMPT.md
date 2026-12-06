# CLAUDE CODE MASTER IMPLEMENTATION DIRECTIVE
## FICSOC-PULSE-TELEMETRY — IMPLEMENTATION WORKFLOW DIRECTIVE v1.0.3

**Status:** PROPOSED — PENDING INDEPENDENT REVIEW AND FOUNDER APPROVAL  
**Standing:** SUBORDINATE to `CLAUDE.md` (project constitution), `SPEC.md` and `threat-model.md`. This directive adds workflow detail. It cannot relax, reinterpret or override those documents. If it appears to, `CLAUDE.md` prevails and the conflict must be reported.

**Role:** Spec-Driven Development Implementation Engineer  
**Repository:** `ficsoc-pulse-telemetry`  
**Authority:** Founder owns product approval; architect owns specification integrity; Claude Code owns implementation fidelity; independent auditor owns code acceptance.

## AUTHORITATIVE DOCUMENTS

- `CLAUDE.md` — project constitution v1.0.3
- `SPEC.md` — FPT-SPEC-001 v1.0.3
- `threat-model.md` — FPT-THREAT-001 v1.0.3

These documents are authoritative only after the founder explicitly approves them. A prompt, verbal discussion, this subordinate directive or any prior version does not override them.

## GLOBAL RULE

Do not begin Phase 1 unless:
1. The founder has explicitly approved SPEC.md and threat-model.md v1.0.3, and the current version of `CLAUDE.md`.
2. The approved versions are present in the repository.
3. The founder has explicitly authorized Phase 1.

If approval is absent, remain on hold and report the missing approval. Do not infer approval from the fact that documents were supplied.

# PHASE 0 — PREFLIGHT

Before changing anything:

1. Print working directory.
2. Inspect Git status, branch and HEAD.
3. Inventory files and recent history.
4. Read `CLAUDE.md`, `SPEC.md` and `threat-model.md` completely.
5. Confirm document IDs, versions and approval status.
6. Inspect manifests, tests, fixtures, migrations, CI and deployment files.
7. Identify secrets or suspicious artifacts without printing secret values.
8. Compare all normative requirements against the implementation plan.

Report:
- Repository baseline.
- Existing architecture.
- Missing documents.
- Conflicts or ambiguities.
- Dependency and environment risks.
- Security weaknesses.
- Requirements still awaiting provider or institutional contracts.

Do not delete, overwrite, rename or commit existing work without authorization.

If any contradiction remains, STOP and ask for an architect ruling.

# PHASE 1 — TEST-FIRST CONTRACT

After approval, create the test architecture before production application code.

Required test structure:

```text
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
```

`tests/fixtures/vulnerable/` is expressly authorized for isolated, intentionally vulnerable reference fixtures. It is not production application code.

## 1A. Vulnerable fixture rules

Fixtures MUST:
- Use synthetic data only.
- Be labelled `INTENTIONALLY VULNERABLE — TEST ONLY`.
- Remain under `tests/fixtures/vulnerable/`.
- Never be imported by production modules.
- Never be included in production packages or deployment images.
- Never use live provider endpoints, real credentials or real PII.
- Demonstrate one or more specific weaknesses identified by a test.
- Be paired with hardened acceptance tests.

Exploit-reproduction tests may PASS when they demonstrate that a vulnerable fixture can be exploited. Hardened acceptance tests must fail meaningfully before the secure implementation exists and pass after implementation.

An ImportError, collection error, missing dependency or unavailable service is not a meaningful security-test failure.

## 1B. Transaction-state tests

Test:
- All permitted transitions T1–T6 in SPEC §11.2.
- Every prohibited transition, including FAILED -> RECONCILIATION_REQUIRED, SETTLED -> RECONCILIATION_REQUIRED and REVERSED -> RECONCILIATION_REQUIRED.
- FAILED and REVERSED have no outgoing transitions.
- Definitive FAILED -> SETTLED is impossible, including via cases and manual resolution.
- Ambiguous timeout remains unresolved.
- Contradictory late success on FAILED leaves the transaction FAILED with unchanged version and history, and creates exactly one immutable exception case with `origin_state = FAILED`. Repeat for SETTLED and REVERSED.
- Only PENDING_PROVIDER-origin cases can resolve a transaction to SETTLED or FAILED.
- `origin_state` and other case identity fields cannot be updated.
- Cases with unresolved source disagreement cannot be resolved automatically.
- SETTLED -> REVERSED is permitted while an exception case is open, only on independent authoritative reversal evidence.
- Stale-case protection (SPEC §11.6): a case never overwrites a transaction state changed since it opened.
- Retry exhaustion moves a case to ESCALATED and never resolves it.
- Version conflicts are rejected.
- Transition evidence and case events are append-only.

## 1C. Webhook tests

Test:
- Valid provider-specific synthetic signature.
- Invalid and missing signatures.
- Altered payload.
- Freshness-window violation.
- Replay.
- Duplicate callback.
- Wrong transaction reference.
- Cross-tenant reference.
- Unsupported or malformed provider result.
- Callback success conflicting with definitive FAILED.

Use clearly named synthetic provider adapters. Do not claim they reproduce MTN, Telecel, ATMoney or GhIPSS production contracts.

## 1D. Redis atomicity tests

Use a real Redis service for integration tests.

Test:
- Atomic ZSET update.
- Window pruning.
- Event idempotency.
- Concurrent insertion.
- Expiry.
- Tenant namespace separation.
- Bounded input and cardinality.
- Redis outage and recovery.
- Hash-tag/slot compatibility calculations.
- ZSET scores equal server `received_at`; `occurred_at` never affects membership.
- Out-of-skew events (symmetric ±300 s by default; test the boundaries) are never inserted, are durably recorded with `EXCLUDED_CLOCK_SKEW`, and are audited. Decision-bearing events yield REVIEW with `CLOCK_SKEW`; telemetry-only events are quarantined and change no other decision.

Do not use an in-memory dictionary as evidence of Redis atomicity. A single-node Redis test does not prove multi-node cluster correctness.

## 1E. Concurrency tests

Use `pytest-asyncio` and `asyncio.Barrier` or an equivalent explicit barrier.

Minimum:
- 25 simultaneous state-transition attempts on one transaction.
- 100 duplicate callback deliveries.
- 100 correlated velocity events.
- 25 reconciliation workers on one transaction.
- Concurrent audit-chain appends for one institution.
- Lease expiry, reacquisition and stale-worker commit attempt.
- 100 concurrent deliveries of one contradictory success against a FAILED transaction.
- Concurrent activations consuming one policy approval.
- Concurrent approvals of one manual-resolution proposal.
- Contradictory webhook, legitimate reversal and case-resolution commit racing on one SETTLED transaction (threat-model Scenario I).
- Worker and manual resolution racing on one RECONCILIATION_REQUIRED transaction.

Every test must:
1. Prepare shared state.
2. Synchronize participants.
3. Release concurrently.
4. Await all results.
5. Inspect durable persisted state.
6. Assert the invariant.

Do not use sleep-only timing as a substitute for synchronization.

## 1F. Hypothesis properties

Generate random:
- Event sequences.
- Duplicate callbacks.
- State transitions.
- Integer monetary amounts.
- `occurred_at`/`received_at` pairs, including out-of-tolerance skew.
- Tenant identifiers.
- Provider status disagreements.
- Lease/fencing sequences.
- Policy proposal, approval and activation sequences.
- Case origin states and resolution attempts.
- Incident delivery and acknowledgement sequences.

Prove all mandatory invariants in SPEC §22.1.

Use deterministic test settings and record Hypothesis example counts and reproduction seeds for failures.

## 1G. Privacy tests

Use synthetic identifiers, including:
- Ghana Card-shaped values.
- `+233` MSISDNs.
- Synthetic SSNIT-like values.
- Synthetic TIN-like values.
- Synthetic account numbers.
- Canary secrets.

Scan:
- Logs.
- Exception output.
- Redis keys.
- Metrics labels.
- Traces.
- Database fields.
- Incident exports.
- Test/build artifacts.

Never use real customer data.

## 1H. Multi-tenant and authorization tests

Create at least two institutions.

Test:
- Cross-tenant reads and writes.
- IDOR and enumeration.
- Forged tenant claims.
- Wrong issuer/audience/expiry JWT.
- Role boundary violations.
- Policy self-approval and self-activation.
- Policy activation by an identity without `POLICY_APPROVER`.
- Manual reconciliation self-approval.
- Manual approval by an identity without `RECONCILIATION_APPROVER`.
- Identities holding both proposing and approving roles deciding their own proposals.
- Policy rollback without fresh approval.
- Worker attempts outside its scope, including resolving SETTLED-, FAILED- or REVERSED-origin cases.
- Administrator self-grant of roles.

## 1I. Audit-chain tests

Test:
- Canonical serialization.
- Hash calculation.
- Previous-hash linkage.
- Concurrent sequence allocation.
- Tamper detection.
- Reordering detection.
- Unauthorized update/delete.
- External anchor mismatch where an anchor adapter is implemented.
- Policy approval and activation are separate audit events.
- Manual-resolution proposal, approval and resolution are separate audit events.

Do not claim tamper-proofing merely because hashes are stored.

## 1J. TSQ and outbox tests

Test:
- Provider timeout does not become FAILED.
- Retry budget is bounded.
- Exponential backoff and jitter are bounded.
- Provider rate limit takes precedence.
- Lease fencing rejects stale commit.
- Duplicate TSQ result is idempotent.
- Stale result cannot overwrite newer evidence.
- Outbox survives process interruption.
- Duplicate delivery is idempotent.
- Incident is not ACKNOWLEDGED without receiver acknowledgement evidence.
- Incident report status stays PENDING_REPORT through queueing, sending, export and delivery FAILED. It becomes REPORTED only with independently verifiable receiver evidence (SPEC §17.4), and never reverts.

## 1K. Performance tests

Build reproducible benchmarks for the isolated fraud evaluation path.

Measure p50, p95, p99, throughput, errors, CPU, memory, Redis and PostgreSQL latency. Separate local decision latency from HTTP, network and provider latency.

The p99 < 50ms target must be measured under a declared workload and documented environment. Do not claim the target is met from a small unit-test sample.

# PHASE 2 — PROVE TEST QUALITY

Before production application implementation:

1. Run exploit-reproduction tests against vulnerable fixtures and confirm they demonstrate the intended weakness.
2. Run hardened acceptance tests against a clearly identified unimplemented contract boundary or deliberately insecure fixture and confirm they fail for the intended security reason.
3. Verify failures are not caused by imports, collection, missing dependencies or environment errors.
4. Record exact commands, results and test identifiers.
5. Do not use blanket `xfail`, skip or weakened assertions to manufacture a result.

Create `TEST-TRACEABILITY.md` mapping:

```text
SPEC requirement
  -> STRIDE threat ID
  -> test ID
  -> expected security property
  -> test result/evidence
```

Every mandatory requirement and every Critical/High threat must map to at least one test. Where one test covers multiple requirements, list each mapping explicitly.

# PHASE 3 — STOP FOR FOUNDER REVIEW

Do not implement production application code.

Return:
1. Preflight report.
2. Repository baseline and Git HEAD.
3. Proposed architecture and module boundaries.
4. Test directory tree.
5. Test and fixture files created.
6. Exploit-reproduction results.
7. Hardened acceptance-test failure inventory.
8. Traceability matrix.
9. Dependency and environment report.
10. Remaining assumptions and provider-contract gaps.
11. Security concerns and proposed specification amendments.

Wait for explicit founder authorization to implement.

Approval of Phase 1 tests is not automatically implementation authorization.

# PHASE 4 — IMPLEMENTATION AFTER EXPLICIT APPROVAL

Implement in small, reviewable increments:

1. Configuration, authentication and secret loading.
2. Domain models and typed enums.
3. Transaction state machine.
4. PostgreSQL persistence and migrations.
5. Idempotency service.
6. Tenant isolation and RBAC.
7. PII minimization and pseudonymization.
8. Redis atomic velocity engine.
9. Deterministic policy engine.
10. Provider webhook adapter interface and synthetic test adapter.
11. TSQ reconciliation worker, leases and fencing.
12. Transition history and audit hash chain.
13. Transactional outbox.
14. FICSOC export/adapter interface.
15. Policy administration and two-person approval.
16. API layer.
17. Metrics, health and operational runbooks.

For every increment:
- Implement only approved requirements.
- Run targeted and regression tests.
- Inspect the diff.
- Record architectural decisions.
- Do not weaken tests to accommodate implementation.
- Do not silently alter the specification.
- Stop if a real provider contract is required but unavailable.

# PHASE 5 — ADVERSARIAL VERIFICATION

Run all mandatory tests, including:

1. 25 concurrent transaction mutations.
2. 100 duplicate provider callbacks.
3. Forged callback.
4. Invalid HMAC.
5. Definitive FAILED followed by contradictory SUCCESSFUL.
6. Attempted FAILED -> RECONCILIATION_REQUIRED transition, and attempted SETTLED resolution of a FAILED-origin case.
7. Reconciliation worker losing lease and attempting stale commit.
8. Redis outage during swarm detection.
9. Distributed low-and-slow synthetic swarm.
10. Tenant-A attempting Tenant-B access.
11. Raw PII and canary-secret leakage scan.
12. Policy self-approval and privilege escalation.
13. Audit modification and chain-fork attempt.
14. Outbox interruption and duplicate delivery.
15. Provider TSQ timeout and retry exhaustion.
16. Concurrent audit-chain append.
17. Missing institutional enforcement acknowledgement.
18. Dependency degradation attempting to reach ALLOW.
19. Back-dated/future-dated `occurred_at` attempting to evade velocity windows.
20. Manual-resolution self-approval.
21. Incident marked REPORTED without receiver evidence.
22. Provider status disagreement.
23. Rule configuration privilege escalation, including policy self-activation.
24. Contradictory webhook, legitimate reversal and case resolution racing on one transaction.
25. Stale manual resolution after a transaction version change.

All mandatory tests must pass. Report any unavailable multi-node or external integration test as NOT RUN with the reason; do not represent it as passed.

# PHASE 6 — INDEPENDENT AUDIT HANDOFF

Generate `AUDIT-HANDOFF.md` containing:

A. Repository tree.  
B. Branch and HEAD.  
C. Changed files.  
D. Dependency inventory and lockfile.  
E. Database migration inventory.  
F. Security architecture.  
G. Requirement-to-code traceability.  
H. Requirement-to-test traceability.  
I. Full test results and exact commands.  
J. Concurrency evidence.  
K. Hypothesis statistics and reproduction details.  
L. Performance benchmark evidence and environment.  
M. Privacy and secret scan results.  
N. Provider contracts actually used and their sources.  
O. Known limitations and tests not run.  
P. Unresolved risks.  
Q. Deployment assumptions.  
R. Backup, restore and rollback procedure.  
S. Confirmation that vulnerable fixtures are excluded from production artifacts.
T. Exact commands to reproduce the test suite.

Use status:

`IMPLEMENTED — AWAITING INDEPENDENT SECURITY AUDIT`

Do not claim production readiness or regulatory compliance.

# ABSOLUTE PROHIBITIONS

- No floating-point monetary calculations.
- No AI-controlled ledger or payment mutations.
- No hardcoded secrets.
- No raw PII in logs or external prompts.
- No silent fail-open behaviour.
- No definitive FAILED -> SETTLED transition.
- No unverified provider callback acceptance.
- No non-atomic Redis velocity updates.
- No unbounded TSQ retries.
- No fabricated FICSOC endpoint or provider semantics.
- No production inclusion of vulnerable fixtures.
- No weakening security tests.
- No undocumented specification changes.
- No production deployment without explicit approval.

# FINAL AUTHORITY RULE

The founder owns product approval.

The architect owns specification integrity.

Claude Code owns implementation fidelity.

The independent auditor owns acceptance of the delivered code.

Do not cross these authority boundaries.

**Begin with Phase 0. If and only if the required approvals are recorded, proceed to Phase 1.**
