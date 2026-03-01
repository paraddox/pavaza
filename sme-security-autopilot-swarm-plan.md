# Plan: SME Security Autopilot MVP Swarm Execution

**Generated**: March 1, 2026
**Source**: [original-plan.md](/home/soso/pavaza/original-plan.md)

## Overview
This plan converts the 24-week implementation strategy in `original-plan.md` into dependency-aware, atomic tasks optimized for parallel multi-agent execution. It assumes a greenfield monorepo and preserves the original architecture constraints: policy-first agent execution, tenant isolation, cryptographic evidence integrity, and NIS2 compliance readiness.

## Assumptions
- No production code exists yet in this repository.
- Delivery target remains MVP in ~24 weeks with 2 developers plus coding agents.
- Infrastructure stays EU-hosted (Hetzner + k3s), with optional hybrid collector deployment at customer side.
- Security-critical actions remain deterministic and human-approval gated.

## Prerequisites
- Access: Hetzner Cloud account, domain/DNS, container registry, Microsoft 365 developer tenant.
- Credentials: Anthropic/OpenAI API keys, SMTP provider, Stripe test account, optional Vault/KMS.
- Toolchain: Docker, k3s, kubectl, Helm, GitHub Actions, Argo CD, PostgreSQL 16, Redis 7, RabbitMQ 3.x.
- Team standards: branching policy, codeowners, security review checklist, release checklist.

## Documentation Baseline (Context7, March 1, 2026)
- FastAPI lifespan/resource lifecycle patterns (`/fastapi/fastapi`)
- Next.js App Router Server Action security + origin controls (`/vercel/next.js`)
- Keycloak realm/client/service-account administration (`/keycloak/keycloak`)
- K3s etcd snapshot/restore operations (`/k3s-io/docs`)
- Argo CD sync waves + pre-sync hooks (`/argoproj/argo-cd`)
- OpenTelemetry Collector OTLP pipeline patterns (`/websites/opentelemetry_io`)
- Prometheus rule structure for recording/alerting (`/prometheus/docs`)
- Loki retention and per-tenant overrides (`/grafana/loki`)
- PostgreSQL 16 row-level security policy constraints (`/websites/postgresql_16`)
- Syft CycloneDX SBOM generation (`/anchore/syft`)
- Sigstore Cosign keyless CI signing/verification (`/sigstore/docs`)
- OCSF schema + extension structure (`/ocsf/ocsf-schema`)

## Dependency Graph

```text
T1 -> T5, T6a, T8, T9
T2 -> T6b, T7, T19
T3 -> T5, T8, T9, T13, T16, T17
T4 -> T13, T14, T19, T22a
T5 -> T11, T12, T14, T15, T18, T20a
T6a -> T6b, T21
T6b -> T21, T25
T7 -> T21, T25
T8 -> T10, T11, T13, T16, T17, T18, T19
T9 -> T16, T17, T24
T10 -> T11, T16, T18, T21
T11 -> T12, T13, T14, T15, T16, T19
T12 -> T20, T21
T13 -> T17, T21
T14 -> T15, T17, T20a, T21
T15 -> T20, T20a, T22
T16 -> T22a, T23, T24
T17 -> T21, T23, T24
T18 -> T24
T19 -> T21, T22a, T23
T20 -> T25
T20a -> T21, T22
T21 -> T22, T23
T22a -> T22
T22 -> T23, T25
T23 -> T25
T24 -> T25
```

## Tasks

### T1: Initialize Monorepo and Engineering Guardrails
- **depends_on**: []
- **location**: `apps/api`, `apps/web`, `services/*`, `infra/*`, `docs/*`, `.github/*`
- **description**: Create the baseline monorepo structure, language/runtime toolchains, lint/test conventions, CODEOWNERS, commit hooks, and shared config to allow safe multi-agent parallel execution.
- **validation**: Fresh clone setup succeeds; `make test` and `make lint` run against stub services; branch protections and CODEOWNERS enforced.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T2: Provision Core Platform Infrastructure (Hetzner + k3s)
- **depends_on**: []
- **location**: `infra/terraform`, `infra/k8s/bootstrap`, `infra/k8s/networking`
- **description**: Provision VPC, cluster nodes, storage, ingress, cert-manager, secrets bootstrap, and backup jobs aligned to k3s HA + etcd snapshot guidance.
- **validation**: k3s cluster health green; ingress + TLS functional; scheduled etcd snapshots tested with restore drill; backup/restore drill defined for Postgres, RabbitMQ, Redis, and evidence object storage.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T3: Define Tenant/Auth Domain Model and Access Contracts
- **depends_on**: []
- **location**: `docs/architecture`, `apps/api/src/auth`, `apps/api/src/tenancy`
- **description**: Freeze tenant boundaries, RBAC matrix, Keycloak realm/client model, token claims contract, and per-request tenant context propagation.
- **validation**: Auth design doc signed off; integration tests show token->tenant->role mapping works for all actor types.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T4: Establish Security Control Baseline and Threat Model
- **depends_on**: []
- **location**: `docs/security`, `docs/compliance`, `docs/threat-model`
- **description**: Author security invariants, prompt-injection defense requirements, MITRE ATLAS threat model, incident severity matrix, and mandatory approval gates.
- **validation**: Security checklist published; architecture review confirms all state-changing paths have deterministic enforcement points.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T5: Implement Data Layer (PostgreSQL 16 + RLS + Envelope Encryption)
- **depends_on**: [T1, T3]
- **location**: `apps/api/src/db`, `apps/api/migrations`, `apps/api/src/crypto`
- **description**: Implement schema/migrations from plan (`tenants`, `assets`, `scans`, `findings`, `evidence_vault`, `action_approvals`, etc.), enforce RLS policies, and wire DEK wrapping/unwrapping via Vault/KMS abstraction.
- **validation**: Migration pipeline passes; tenant-isolation tests block cross-tenant reads/writes; encryption/decryption integration tests pass; KMS outage and DEK rotation/rewrap failure scenarios are covered by negative tests.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T6a: Implement CI Quality and Supply-Chain Gates
- **depends_on**: [T1]
- **location**: `.github/workflows`, `scripts/release`, `scripts/security`
- **description**: Add CI checks (lint/test/SAST), SBOM generation (Syft), image signing/verification (Cosign), dependency/license policy checks, and build attestation artifacts.
- **validation**: CI produces SBOM + attestations for every build; failing policy gates block merges; signature verification is mandatory in CI.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T6b: Implement GitOps CD and Controlled Promotion
- **depends_on**: [T2, T6a]
- **location**: `infra/argocd`, `infra/k8s/apps`, `.github/workflows/deploy*`
- **description**: Configure Argo CD apps/projects, environment promotion rules, sync wave ordering, rollback hooks, and drift detection.
- **validation**: Git commit -> staged deploy path works; sync/health checks gate prod promotion; rollback succeeds in rehearsal.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T7: Deploy Observability Foundation (OTel, Prometheus, Grafana, Loki)
- **depends_on**: [T2]
- **location**: `infra/observability`, `apps/api/src/observability`, `apps/web/src/telemetry`
- **description**: Instrument traces/metrics/logs, deploy collector + storage, define dashboard and alert rule packs, and configure retention with tenant-aware boundaries.
- **validation**: End-to-end trace from API request to queue worker visible; SLO alerts trigger in test scenarios; log retention policies enforced.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T8: Implement API Platform Skeleton (FastAPI Services + Contracts)
- **depends_on**: [T1, T3]
- **location**: `apps/api/src`, `apps/api/tests/contract`, `docs/api`
- **description**: Build service boundaries, request validation, dependency wiring, lifespan startup logic, shared error model, idempotency middleware, and versioned API contracts.
- **validation**: OpenAPI contract generated; contract tests pass; startup/shutdown lifecycle hooks verified.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T9: Build Frontend Foundation (Next.js 15 + Design System)
- **depends_on**: [T1, T3]
- **location**: `apps/web/src/app`, `apps/web/src/components`, `apps/web/src/lib/auth`
- **description**: Create application shell, secure session flow, role-aware navigation, baseline UI kit, and accessibility + responsive patterns for operator workflows.
- **validation**: Authenticated/unauthenticated route guards work; Lighthouse and accessibility baselines meet target thresholds.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T10: Implement Scanner/MCP Integration Foundation
- **depends_on**: [T8]
- **location**: `services/mcp-gateway`, `services/scanner-workers`, `docs/integrations`
- **description**: Stand up deterministic wrappers around scanning tools (Nuclei/Nmap/Trivy/etc.), define tool schemas, sandboxing, retries, and signed raw-output artifact capture.
- **validation**: Tool wrappers pass contract tests; malformed tool outputs are rejected; timeout/resource-limit handling is validated; sandbox-escape negative tests fail closed; baseline scans execute with reproducible results.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T11: Build Ingestion and OCSF Normalization Pipeline
- **depends_on**: [T5, T8, T10]
- **location**: `services/ingestion`, `services/normalizer`, `schemas/ocsf`
- **description**: Implement event ingestion, parser adapters, PII redaction, OCSF mapping, deduplication keys, and durable queue-based processing.
- **validation**: Golden fixtures map scanner outputs to valid OCSF events; PII redaction test suite blocks sensitive fields before downstream use; DLQ and poison-message handling tests pass.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T12: Implement Detection and Risk Scoring Engine
- **depends_on**: [T11, T5]
- **location**: `services/detection`, `services/risk`, `apps/api/src/findings`
- **description**: Convert normalized events into findings/incidents with severity, CVE enrichment, EPSS integration, and risk priority scoring.
- **validation**: Deterministic scoring tests pass; regression suite confirms stable ranking across fixture sets; enrichment timeout/backoff behavior is validated for external feed outages.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T13: Implement Policy-First Agent Orchestrator
- **depends_on**: [T8, T11, T3, T4]
- **location**: `services/agent-orchestrator`, `services/policy-engine`, `services/action-proposer`
- **description**: Implement planner/retriever/summarizer/action-proposer pipeline with strict schema validation, allowlists, RBAC checks, data-minimization enforcement before every LLM call, and model routing with budget controls.
- **validation**: Policy tests prove disallowed tool/action requests are blocked; model routing tests enforce cost tiers and fallback behavior; blocking tests confirm no raw/PII payload reaches model adapters.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T14: Implement Hash-Chained Evidence Vault
- **depends_on**: [T5, T11, T4]
- **location**: `services/evidence-vault`, `apps/api/src/evidence`, `docs/evidence`
- **description**: Build append-only hash-chain ledger, encrypted payload storage linkage, daily checkpoint signing workflow, and tamper-verification endpoints.
- **validation**: Chain verification detects mutation/reordering; signed checkpoint verification passes; restore/rebuild procedure documented; concurrent write ordering and canonical-hash tests pass.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T15: Implement NIS2 Compliance Engine and Control Mapping
- **depends_on**: [T11, T14, T5]
- **location**: `services/compliance`, `apps/api/src/compliance`, `apps/web/src/app/compliance`
- **description**: Encode control library, mapping logic (NIS2/CIS), assessment status model, evidence linkage, and report generation with audit metadata.
- **validation**: Control mapping tests pass on reference datasets; generated report includes verifiable evidence hashes and timestamps.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T16: Build Customer Onboarding and Identity Connector Framework
- **depends_on**: [T8, T9, T3, T10, T11]
- **location**: `apps/web/src/app/onboarding`, `apps/api/src/connectors`, `services/connectors/m365`
- **description**: Implement signup/onboarding wizard, connector consent flow, least-privilege checks, and first-scan bootstrap automation.
- **validation**: End-to-end onboarding test reaches first successful scan; connector failure states provide actionable remediation messages; token expiry, revoked consent, and permission-scope drift are detected and handled.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T17: Implement Approval-Based Remediation Workflow
- **depends_on**: [T8, T9, T13, T14, T3]
- **location**: `apps/api/src/approvals`, `services/executor`, `apps/web/src/app/approvals`
- **description**: Build propose->approve/reject->execute flow for high-risk actions, including immutable proposal/result hashes, expiry handling, and full audit trail.
- **validation**: Unauthorized executions blocked; all action transitions recorded in evidence vault; idempotency tests pass for repeated requests; stale-approval and race-condition tests pass.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T18: Implement Scheduling and Notification Services
- **depends_on**: [T8, T5, T10]
- **location**: `services/scheduler`, `services/notifier`, `apps/api/src/notifications`
- **description**: Add recurring scan schedules, queue prioritization by plan tier, alert delivery templates, and escalation routing.
- **validation**: Cron/schedule tests pass; critical finding notifications deliver within target SLA in staging.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T19: Build Hybrid Collector (Customer-Side Data Plane)
- **depends_on**: [T2, T8, T11, T4]
- **location**: `collector/agent`, `collector/install`, `collector/tests`, `docs/collector`
- **description**: Implement deployable collector (Docker/systemd) with local buffering, syslog receiver, PII redaction, mTLS forwarding, and safe upgrade/rollback path.
- **validation**: Offline buffer replay test passes; mTLS cert rotation tested; only redacted/normalized payloads leave customer boundary; disk-full and network-partition recovery tests pass.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T20: Implement STIX 2.1 Export and TI Interop
- **depends_on**: [T12, T15]
- **location**: `services/ti-export`, `apps/api/src/exports`, `schemas/stix`
- **description**: Add STIX 2.1 export for findings/indicators with mapping validation and versioned export contracts; design TAXII integration seam for later phase.
- **validation**: STIX bundle validation passes on fixture outputs; export endpoint is deterministic and backward-compatible.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T20a: Implement Retention, Deletion, and Deletion Attestations
- **depends_on**: [T5, T14, T15]
- **location**: `services/retention`, `apps/api/src/retention`, `docs/compliance/retention`
- **description**: Implement tenant-configurable retention enforcement jobs, deletion workflows, legal-hold exceptions, and cryptographic deletion attestations linked to evidence records.
- **validation**: Retention expiry jobs execute per-tenant policy; deletion attestations are verifiable and immutable; policy tests cover legal hold and exception handling.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T21: Build Integrated QA, Security, and Red-Team Harness
- **depends_on**: [T6a, T6b, T7, T10, T12, T13, T14, T15, T17, T19, T20a]
- **location**: `tests/integration`, `tests/e2e`, `tests/security`, `tests/redteam`
- **description**: Create full-path validation suites (scan->finding->compliance->approval->evidence), prompt-injection adversarial tests (MITRE ATLAS), load/perf baselines, and disaster recovery checks.
- **validation**: CI executes integration + security suites; blocker issues are triaged with severity gates; restore/PITR drills validated for Postgres/RabbitMQ/Redis/object storage; PII-leak tests for model calls are mandatory blockers; retention/deletion legal-hold and attestation checks are included in end-to-end gates.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T22a: Draft Operational Runbooks
- **depends_on**: [T4, T16, T19]
- **location**: `docs/runbooks`
- **description**: Produce first-pass runbooks for onboarding, connector troubleshooting, retention/deletion, collector operations, and internal incident response before integrated QA completion.
- **validation**: Draft runbooks exist for all required domains; each runbook includes owner, trigger criteria, and escalation contacts.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T22: Validate Operational Runbooks and Tabletop Procedures
- **depends_on**: [T15, T20a, T21, T22a]
- **location**: `docs/runbooks`
- **description**: Finalize and validate runbooks for onboarding, connector troubleshooting, retention/deletion, collector operations, and internal incident response aligned to NIST SP 800-61r3.
- **validation**: Tabletop exercises executed; every runbook has owner, trigger criteria, and tested rollback/recovery steps; post-tabletop improvements are captured and approved.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T23: Execute Closed Beta Program and Feedback Loop
- **depends_on**: [T16, T17, T19, T21, T22]
- **location**: `docs/beta`, `apps/web/src/app/feedback`, `apps/api/src/telemetry/product`
- **description**: Onboard design partners, collect structured product/security feedback, prioritize fixes, and harden workflows based on real tenant behavior.
- **validation**: Beta KPI dashboard tracks activation, time-to-first-finding, time-to-approved-action, and defect burn-down targets.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T24: Implement Billing, Metering, and MSP Operating Mode
- **depends_on**: [T9, T16, T17, T18]
- **location**: `apps/api/src/billing`, `apps/web/src/app/billing`, `apps/web/src/app/msp`
- **description**: Integrate subscription billing/tax, usage metering, MSP tenant hierarchy, and co-managed workflow controls.
- **validation**: Metered usage reconciles with billing ledger in tests; webhook idempotency and reconciliation jobs pass; failed-payment grace/downgrade and out-of-order webhook events are handled; MSP isolation/permissions validated across parent/child tenants.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T25: Launch Readiness, SLO Gate, and Production Go-Live
- **depends_on**: [T6b, T7, T20, T22, T23, T24]
- **location**: `docs/launch`, `infra/k8s/production`, `.github/workflows/release`
- **description**: Finalize release criteria, rollback playbooks, incident staffing/on-call, launch monitoring, and public rollout checklist.
- **validation**: Go-live rehearsal passes with rollback drill; SLO burn alerts and on-call escalation verified in production-like environment.
- **status**: Not Completed
- **log**:
- **files edited/created**:

## Parallel Execution Groups

| Wave | Tasks | Can Start When |
|------|-------|----------------|
| 1 | T1, T2, T3, T4 | Immediately |
| 2 | T5, T6a, T7, T8, T9 | Wave 1 dependencies complete |
| 3 | T6b, T10 | Wave 2 dependencies complete |
| 4 | T11, T18 | Scanner + core data/API dependencies complete |
| 5 | T12, T13, T14, T16, T19 | Ingestion + policy foundations complete |
| 6 | T15, T17, T22a | Compliance/evidence and draft-runbook prerequisites complete |
| 7 | T20, T20a, T24 | Detection/compliance and workflow prerequisites complete |
| 8 | T21 | Security/QA prerequisites including retention implementation complete |
| 9 | T22 | QA + runbook draft prerequisites complete |
| 10 | T23 | Operational readiness complete |
| 11 | T25 | Beta, runbooks, billing, STIX, and observability gates complete |

## Testing Strategy
- Contract tests first: API schemas, tool wrapper schemas, OCSF/STIX schema validation.
- Isolation tests: mandatory tenant-crossing denial checks at DB, API, queue, and collector boundaries.
- Security tests: prompt-injection suite, action-policy bypass attempts, signature/attestation verification.
- End-to-end flow tests: ingest -> normalize -> detect -> propose -> approve -> execute -> evidence chain.
- Failure-mode tests: DLQ/poison events, enrichment outage backoff, race conditions, webhook replay/idempotency.
- Reliability tests: queue backpressure, collector offline replay, and restore/PITR drills for stateful components.
- Launch gating: SLO thresholds must hold under synthetic load before promotion.

## Risks and Mitigations
- Risk: Security-critical workflow shipped before policy hardening.
- Mitigation: T4 and T13/T17 are hard gates before beta (no bypass path).

- Risk: Cross-tenant leakage via missing context propagation.
- Mitigation: T3 + T5 + dedicated tenant-isolation regression suite in T21.

- Risk: AI cost/performance drift.
- Mitigation: Enforce model routing and per-tenant budgets in T13; monitor via T7.

- Risk: Supply-chain compromise.
- Mitigation: SBOM + cosign attestations mandatory in T6a; release blocked on verification in T6b.

- Risk: Retention/deletion non-compliance.
- Mitigation: Enforce T20a with cryptographic deletion attestations and runbook validation in T22.

- Risk: Operational unreadiness during incidents.
- Mitigation: T22 tabletop drills and T25 go-live rehearsal with rollback validation.
