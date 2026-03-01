# Plan: SME Security Autopilot MVP Swarm Execution (Third Pass)

**Generated**: March 1, 2026
**Source**: [original-plan.md](/home/soso/pavaza/original-plan.md)

## Overview
This third pass reorganizes implementation into strict execution lanes: platform bootstrap, security invariants, schema and isolation foundations, ingestion/detection core, governed actioning, compliance evidence, and launch operations. It is optimized for parallel agents while keeping high-risk controls on the critical path. Infrastructure bootstrap is standardized on `vitobotta/hetzner-k3s`, with an explicit minimum development cluster deployed first before scaling to larger environment profiles.

## Assumptions
- Repository remains greenfield for implementation code.
- MVP target remains 24 weeks with two engineers plus coding agents.
- EU hosting and data-control requirements remain mandatory.
- Approval-gated remediation and policy-first execution are hard constraints.

## Prerequisites
- Hetzner Cloud account and DNS domain control.
- Pinned `hetzner-k3s` CLI release available in CI and operator machines.
- Container registry and GitHub Actions permissions.
- Anthropic/OpenAI API keys, Stripe test account, SMTP provider.
- Access to Keycloak and Vault deployment credentials.
- Test Microsoft 365 tenant for connector validation.

## Documentation Baseline (Context7, March 1, 2026)
- FastAPI lifespan patterns (`/fastapi/fastapi`)
- Next.js Server Actions security and allowed origins (`/vercel/next.js`)
- PostgreSQL 16 row-level security (`/websites/postgresql_16`)
- Keycloak OIDC/service-account admin token flow (`/keycloak/keycloak`)
- K3s backup and restore workflow (`/k3s-io/docs`)
- Argo CD sync waves and prune policy (`/argoproj/argo-cd`)
- GitHub Actions artifact attestations and verification (`/websites/github_en_actions`)
- Kubernetes NetworkPolicy default-deny ingress/egress semantics (`/websites/kubernetes_io`)
- Vault transit key rotation for envelope encryption (`/websites/developer_hashicorp_vault`)
- RabbitMQ delivery-limit and dead-letter policies (`/websites/rabbitmq`)
- Sigstore cosign keyless signing (`/sigstore/docs`)
- Syft CycloneDX SBOM output (`/anchore/syft`)
- OpenTelemetry collector and OTLP exporter patterns (`/websites/opentelemetry_io`)
- Stripe webhook signature verification (`/stripe/stripe-node`)
- OCSF extension and event mapping structure (`/ocsf/ocsf-schema`)
- `vitobotta/hetzner-k3s` quick start and cluster configuration reference (`vitobotta/hetzner-k3s`)

## Dependency Graph

```text
T1 -> T7, T9, T10
T2 -> T2b, T4b, T6, T8, T11, T12, T21, T25, T25a
T2b -> T2a
T2a -> T8, T16, T16b, T18, T21, T30a, T31
T3 -> T2a, T5, T5a, T6, T11, T15, T16, T16a, T21, T28a
T4 -> T4a, T5, T5a, T9, T10, T16, T17, T18
T4a -> T4b, T9, T10, T28a
T4b -> T17, T18, T25a
T5 -> T11, T13, T22a
T5a -> T13, T14, T15, T17, T18, T20, T22a, T24, T26
T6 -> T4b, T15, T16, T18, T20, T20a, T21, T24, T25a, T26
T7 -> T8, T16b, T27
T8 -> T11, T25a, T27, T31
T9 -> T11, T12, T13, T16, T17, T18, T20, T20a, T21, T25
T10 -> T17, T19, T25, T26
T11 -> T11a, T12, T13, T19
T12 -> T11a, T13, T20, T24, T25a, T25b
T13 -> T11a, T14, T15, T16, T16a, T19, T21, T25b
T11a -> T27, T30b
T14 -> T19, T20, T22a, T23a, T25b, T27
T15 -> T17, T22a, T24, T25a, T27
T16 -> T16a, T16b, T17, T20a, T27
T16a -> T16b, T17, T25b, T27, T30a, T31
T16b -> T27, T30a, T31
T17 -> T20, T25b, T26, T27, T30a
T18 -> T19
T19 -> T26, T27, T30a
T20 -> T24, T25b, T26, T27, T30a, T31
T20a -> T30a, T31
T21 -> T25b, T27, T28, T30a
T22a -> T22b, T23a, T24
T22b -> T23b, T25b, T25c, T27, T28, T31
T23a -> T23b, T30a
T23b -> T25b, T25c, T27, T30b, T31
T24 -> T22b, T23b, T25c, T27, T28
T25 -> T25b, T27, T30a, T31
T25a -> T24, T25c, T27, T31
T25b -> T27, T31
T26 -> T25b, T25c, T27, T31
T25c -> T27, T28, T31
T28a -> T28, T30a
T27 -> T29, T30b, T30c, T31
T28 -> T29
T29 -> T30b, T31
T30a -> T30b
T30b -> T30c, T30d, T31
T30c -> T31
T30d -> T31
```

## Tasks

### T1: Initialize Monorepo and Engineering Baseline
- **depends_on**: []
- **location**: `apps/*`, `services/*`, `infra/*`, `docs/*`, `.github/*`
- **description**: Create monorepo structure, shared build tooling, lint/test conventions, branch rules, CODEOWNERS, and agent-safe contribution guardrails.
- **validation**: Fresh clone bootstrap succeeds; baseline lint/test targets pass; branch protections and ownership rules are active.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T2: Provision Hetzner + k3s Control Plane
- **depends_on**: []
- **location**: `infra/hetzner-k3s`, `infra/k8s/bootstrap`, `docs/infra/hetzner-k3s`
- **description**: Use `vitobotta/hetzner-k3s` as the provisioning path, with versioned cluster config profiles for dev-minimum and promoted environments; deploy the minimum development footprint first, then promote to larger profiles as later gates complete.
- **validation**: `hetzner-k3s create` succeeds for dev-minimum profile (1 master, 2 workers, single EU location), kubeconfig generation and node readiness checks pass, ingress TLS works, internal service-to-service mTLS (TLS 1.3) is enforced with certificate issuance/rotation tests passing, and promotion profiles for staging/production are versioned and review-approved.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T2a: Implement EU Data Residency and Egress Controls
- **depends_on**: [T2b, T3]
- **location**: `infra/networking`, `infra/policies`, `docs/compliance/residency`
- **description**: Enforce EU-only data residency and egress controls (network policies, region-constrained services/storage, and provider egress restrictions) with auditable evidence.
- **validation**: Residency and egress policy tests pass in staging; audit artifacts prove EU data-path enforcement for all in-scope services.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T2b: Provision Staging Cluster Profile (hetzner-k3s)
- **depends_on**: [T2]
- **location**: `infra/hetzner-k3s`, `docs/infra/hetzner-k3s`
- **description**: Provision and validate the staging cluster profile with `vitobotta/hetzner-k3s` to establish the first promoted environment after dev-minimum.
- **validation**: `hetzner-k3s create` succeeds for staging profile, kubeconfig and node readiness checks pass, baseline addons and firewall/network settings are applied, and provisioning evidence is archived for promotion auditing.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T3: Define Security Invariants and Threat Model
- **depends_on**: []
- **location**: `docs/security`, `docs/threat-model`
- **description**: Define non-bypassable controls for tenant isolation, tool execution, approval gates, prompt-injection defenses, and incident classes.
- **validation**: Security invariants checklist approved; every state-changing flow maps to a deterministic guard.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T4: Define Tenancy and IAM Contracts
- **depends_on**: []
- **location**: `docs/architecture`, `apps/api/src/auth`, `apps/api/src/tenancy`
- **description**: Freeze tenant context propagation, role matrix, Keycloak realm/client conventions, and token claims contract.
- **validation**: Role/tenant matrix tested with representative user/service tokens.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T4a: Implement IAM Contract and Dev Stub Flows
- **depends_on**: [T4]
- **location**: `infra/iam/keycloak`, `apps/api/src/auth`, `apps/web/src/lib/auth`
- **description**: Implement IAM integration contracts and developer/staging stub flows so API/web layers can proceed with authn/authz integration before production IAM provisioning is complete.
- **validation**: Contract-level token/claims flows pass in stub mode; API/web auth integration tests run in CI without production IAM bootstrap.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T4b: Implement IAM Runtime Provisioning and Access Flows
- **depends_on**: [T2, T4a, T6]
- **location**: `infra/iam/keycloak`, `apps/api/src/auth`, `apps/web/src/lib/auth`
- **description**: Implement production Keycloak provisioning (realms, clients, roles, service accounts), auth bootstrap, and operational IAM integration for security-critical runtime flows.
- **validation**: End-to-end login/token issuance and service-account flows pass in runtime environment; role/permission enforcement is validated for user and service identities.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T5: Define Canonical Security Data Contracts (OCSF + Export Semantics)
- **depends_on**: [T3, T4]
- **location**: `schemas/ocsf`, `schemas/internal`, `docs/data-contracts`
- **description**: Establish canonical event/finding contracts, OCSF mapping policy, and export field contracts used by downstream compliance and TI features.
- **validation**: Contract test fixtures approved for scanner outputs, findings, and export payloads.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T5a: Implement Database Schema, Migrations, and RLS Isolation
- **depends_on**: [T3, T4]
- **location**: `apps/api/migrations`, `apps/api/src/db`, `apps/api/tests/tenancy`
- **description**: Implement PostgreSQL schema from the roadmap, enable tenant-scoped RLS policies, and add isolation regression tests.
- **validation**: Migration pipeline passes from empty DB; cross-tenant access tests fail closed for read/write paths.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T6: Implement Secrets and Key Management Foundation
- **depends_on**: [T2, T3]
- **location**: `infra/security/vault`, `apps/api/src/crypto`
- **description**: Deploy and integrate Vault/KMS abstraction for envelope encryption, key wrapping, and rotation controls.
- **validation**: Key generation/wrap/unwrap flows pass; transit key rotation test succeeds without data loss; quarterly per-tenant DEK rotation and annual master-key rotation jobs are automated, tested in staging, and auditable.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T7: Implement CI Quality and Supply-Chain Gates
- **depends_on**: [T1]
- **location**: `.github/workflows`, `scripts/ci`, `scripts/security`
- **description**: Add mandatory lint/test/security gates, SBOM generation, image signing, signature verification, and merge blocking policy.
- **validation**: Every build emits SBOM, signed image artifacts, and CI provenance attestations targeting SLSA L2; blocking SAST, SCA/dependency, and secrets-scanning policies enforce merge denial on violations.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T8: Implement GitOps CD and Deployment Policy
- **depends_on**: [T2, T2a, T7]
- **location**: `infra/argocd`, `infra/k8s/apps`
- **description**: Configure Argo CD apps/projects, sync-wave ordering, prune strategy, rollback hooks, and promotion constraints.
- **validation**: Staged deployment and rollback drill pass with sync-wave ordering respected; admission policy enforcement for signed/attested images is validated at deploy time.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T9: Build API Platform Skeleton
- **depends_on**: [T1, T4, T4a]
- **location**: `apps/api/src`, `apps/api/tests/contract`
- **description**: Build core FastAPI service shell with lifecycle management, request validation, error contracts, and idempotency middleware.
- **validation**: OpenAPI contracts generated and contract tests pass.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T10: Build Web Platform Skeleton
- **depends_on**: [T1, T4, T4a]
- **location**: `apps/web/src`
- **description**: Build authenticated app shell, role-aware routing, and secure server-action baseline with explicit authorization checks.
- **validation**: AuthN/AuthZ gate tests pass for protected routes and server actions.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T11: Implement Scanner and MCP Adapter Layer
- **depends_on**: [T2, T3, T5, T8, T9]
- **location**: `services/mcp-gateway`, `services/scanner-workers`
- **description**: Implement deterministic wrappers for scanners and MCP tool contracts with strict schema validation and hardened sandbox runtime profiles.
- **validation**: Adapter contract tests pass for Nuclei, Nmap, and Trivy with OCSF-normalized output; malformed tool outputs fail closed; scanner pods enforce read-only filesystem, dropped Linux capabilities, no privilege escalation, and NetworkPolicy egress deny to internal cluster ranges and `169.254.169.254` except explicitly authorized targets.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T11a: Add OWASP ZAP MCP Integration
- **depends_on**: [T11, T12, T13]
- **location**: `services/mcp-gateway`, `services/scanner-workers`, `schemas/ocsf`
- **description**: Add OWASP ZAP DAST MCP adapter with the same policy/sandbox contracts and OCSF normalization.
- **validation**: ZAP scan outputs normalize to OCSF; policy-engine and approval gates apply identically to other scanners.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T12: Implement Queue and Worker Orchestration
- **depends_on**: [T2, T9, T11]
- **location**: `services/queue`, `services/workers`, `infra/k8s/queues`
- **description**: Add RabbitMQ-backed job orchestration with retries, dead-letter routing, and workload partitioning.
- **validation**: Retry/DLQ behavior works under fault injection; no silent job drops.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T13: Build Ingestion, Normalization, and Data Minimization Pipeline
- **depends_on**: [T9, T11, T12, T5, T5a]
- **location**: `services/ingestion`, `services/normalizer`
- **description**: Build ingestion flow with normalization to canonical schema, PII minimization/redaction, and dedupe logic before model exposure.
- **validation**: Golden fixtures map correctly; PII leak tests fail builds if minimization is bypassed.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T14: Implement Detection, Enrichment, and Risk Prioritization
- **depends_on**: [T13, T5a]
- **location**: `services/detection`, `services/risk`
- **description**: Convert normalized events into findings/incidents with scoring, enrichment, and severity/risk ranking.
- **validation**: Risk score regression suite stable across fixture sets and enrichment outages; NVD mirror sync freshness <= 24h and EPSS enrichment coverage >= 95% in staging; scoring contract preserves CVSS/EPSS/asset-criticality/exploitability weighting.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T15: Implement Evidence Vault and Hash Chain
- **depends_on**: [T6, T13, T3, T5a]
- **location**: `services/evidence-vault`, `apps/api/src/evidence`
- **description**: Build append-only evidence chain with encrypted payload references, checkpoint signing, and tamper verification.
- **validation**: Tamper/reorder detection tests pass; daily Merkle-root checkpoints are signed with a separate offline-capable key and stored in WORM/Object-Lock storage; chain checkpoints verify successfully; concurrent-writer, sequence-locking, and chain-fork prevention tests pass.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T16: Implement Policy-First Agent Orchestrator
- **depends_on**: [T9, T13, T3, T4, T6, T2a]
- **location**: `services/agent-orchestrator`, `services/policy-engine`
- **description**: Implement planner/retriever/summarizer/action-proposer pipeline with strict policy validation and model routing budgets.
- **validation**: Unauthorized tool/action proposals are rejected; model budget guardrails enforced; service startup fails closed when required model/provider secrets are missing or invalid; provider-region pinning and egress-deny controls are validated.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T16a: Implement Runtime Prompt-Injection and Output Guardrails
- **depends_on**: [T16, T13, T3]
- **location**: `services/policy-engine`, `services/agent-orchestrator`, `tests/security`
- **description**: Implement runtime defenses for prompt injection (input sanitization, tool-call policy checks, context isolation, response guardrails, and deny-by-default tool execution behavior).
- **validation**: Six-layer prompt-injection defense suite passes with 0 critical bypasses; independent output-monitor classification blocks injection/exfil patterns (including URL-based exfiltration and instruction-following from untrusted data); blocked actions are auditable with reason codes.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T16b: Implement Model Pinning, Evaluation, and Rollback Gates
- **depends_on**: [T7, T16, T16a, T2a]
- **location**: `services/agent-orchestrator`, `tests/evals`, `.github/workflows`
- **description**: Add pinned model/version policy, scenario-based evaluation harness, quality regression thresholds, and rollback criteria for model/provider changes.
- **validation**: Evaluation suite passes release threshold on pinned models; adversarial scenarios are explicitly mapped to MITRE ATLAS techniques with coverage reporting; prompt-injection/policy-bypass scenarios with reason-code assertions are included; rollback path is tested and documented; model upgrades are blocked on regression failure.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T17: Implement Approval-Gated Executor Workflow
- **depends_on**: [T9, T10, T15, T16, T16a, T4, T4b, T5a]
- **location**: `services/executor`, `apps/api/src/approvals`, `apps/web/src/app/approvals`
- **description**: Implement propose/approve/reject/execute workflow with immutable action logs and idempotent execution contracts.
- **validation**: Unauthorized execution attempts fail; replay/race conditions do not duplicate actions; guardrail-blocked proposals never reach executable state; execution is blocked if approval state, policy snapshot/hash, or evidence-chain verification is unavailable, stale, or unverifiable at execute-time (propose-only mode under dependency outage); partial-execution compensation and side-effect reconciliation tests pass.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T18: Implement Identity Connector Framework (M365 First)
- **depends_on**: [T9, T4, T4b, T6, T5a, T2a]
- **location**: `services/connectors/m365`, `apps/api/src/connectors`
- **description**: Implement connector framework with token lifecycle management, permission scope checks, and connector health states.
- **validation**: Consent and scope validation tests pass; revoked credentials degrade safely; connector tokens are encrypted at rest; provider-region pinning and egress-deny controls are validated; refresh-token rotation race, API quota exhaustion, incremental-sync cursor corruption, and mid-run consent revocation rollback tests pass.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T19: Build Customer Onboarding to First Scan
- **depends_on**: [T10, T18, T13, T11, T14]
- **location**: `apps/web/src/app/onboarding`, `apps/api/src/onboarding`
- **description**: Build end-to-end onboarding wizard from tenant setup to first successful scan and first finding visibility.
- **validation**: In staging test tenants, at least 90% complete onboarding to first finding in 30 minutes or less; all failures return categorized remediation guidance.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T20: Implement Scheduling and Notification Services
- **depends_on**: [T9, T12, T14, T17, T6, T5a]
- **location**: `services/scheduler`, `services/notifier`
- **description**: Add recurring scans, queue prioritization, and alerting workflows for findings and approvals.
- **validation**: Schedule reliability and alert latency meet target SLAs in staging; approval-notification contracts pass end-to-end tests; DST/time-zone rollover, clock-skew, missed-run catch-up, duplicate-trigger suppression, and provider 429/backoff tests pass; service startup fails closed if notification/provider secrets are missing or invalid.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T20a: Implement Tenant Rate Limiting, Abuse Prevention, and Spend Guardrails
- **depends_on**: [T9, T16, T6]
- **location**: `apps/api/src/rate-limit`, `services/policy-engine`, `services/agent-orchestrator`
- **description**: Implement tenant-scoped rate limiting, abuse throttling/blocking, and hard spend guardrails across API, tool execution, and model-provider calls.
- **validation**: Per-tenant burst/sustained limits are enforced under load; abuse signatures trigger deterministic throttling or blocking; spend caps prevent overrun with auditable deny events and alerting.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T21: Build Hybrid Collector (Customer-Side Data Plane)
- **depends_on**: [T2, T2a, T9, T13, T3, T6]
- **location**: `collector/agent`, `collector/install`
- **description**: Build collector with local buffering, mTLS forwarding, redaction controls, and safe upgrade path.
- **validation**: Offline replay, network partition, and disk pressure tests pass without data leakage; certificate rotation and secure credential handling are validated; signed auto-update verification and upgrade rollback tests pass for collector releases.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T22a: Implement NIS2 Compliance Engine (Core)
- **depends_on**: [T14, T15, T5, T5a]
- **location**: `services/compliance`, `apps/api/src/compliance`, `apps/web/src/app/compliance`
- **description**: Implement core control mappings, assessment states, and evidence-linked compliance reporting.
- **validation**: Control mapping and evidence-link integrity tests pass for all 10 NIS2 Article 21(2)(a-j) requirements and CIS Controls v8 IG1 safeguards; compliance outputs include traffic-light status, detailed PDF/JSON reports, and DNSC-ready 24h/72h/1mo incident notification templates.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T23a: Implement Core Threat Intelligence and Breach Pack Exports
- **depends_on**: [T14, T22a]
- **location**: `services/exports`, `apps/api/src/exports`, `schemas/stix`
- **description**: Implement core STIX 2.1 exports and incident breach-pack generation for downstream sharing and audits.
- **validation**: Core STIX/breach-pack exports validate against target schemas and preserve evidence linkage; breach packs include timeline, affected systems, data-category classification, action audit trail, GDPR Article 33 awareness-time field, and NIS2 notification deadline fields.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T24: Implement Retention, Deletion, and Attestation Engine
- **depends_on**: [T6, T12, T15, T20, T22a, T25a, T5a]
- **location**: `services/retention`, `apps/api/src/retention`
- **description**: Implement tenant-specific retention policy enforcement, legal holds, deletion jobs, and deletion attestations.
- **validation**: Retention and legal-hold edge cases pass; deletion jobs are retry-safe and idempotent; backup-tombstone/crypto-erasure restore tests pass; deletion attestations remain verifiable and chain-consistent.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T22b: Integrate Deletion Attestations into Compliance Outputs
- **depends_on**: [T22a, T24]
- **location**: `services/compliance`, `apps/api/src/compliance`, `apps/web/src/app/compliance`
- **description**: Extend compliance assessments and reporting to include deletion-attestation evidence and legal-hold traceability.
- **validation**: Compliance reports fail validation when required deletion attestations are missing or invalid; evidence chain remains verifiable across deletion/legal-hold transitions.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T23b: Integrate Deletion/Legal-Hold Evidence into Exports
- **depends_on**: [T23a, T24, T22b]
- **location**: `services/exports`, `apps/api/src/exports`, `schemas/stix`
- **description**: Extend core exports with deletion-attestation and legal-hold evidence binding required for compliance-grade audit exchange.
- **validation**: Exports fail validation when required deletion/legal-hold evidence references are missing; attested export bundles are reproducible and auditable.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T25: Build Observability and SLO Dashboards
- **depends_on**: [T2, T9, T10]
- **location**: `infra/observability`, `apps/api/src/telemetry`, `apps/web/src/telemetry`
- **description**: Implement traces/metrics/logs dashboards, alert rules, and service-level objective measurement.
- **validation**: SLO dashboards reflect synthetic load tests; alert routing verified.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T25a: Implement Backup/Restore Program and RPO/RTO Gates
- **depends_on**: [T2, T4b, T6, T8, T12, T15]
- **location**: `infra/backup`, `docs/recovery`, `scripts/recovery`
- **description**: Implement core backup scheduling and restore automation for k3s state, Postgres, queues, cache, evidence storage, Keycloak realms/clients, Vault policy/transit state strategy, and Argo CD state reconciliation with documented RPO/RTO targets.
- **validation**: Core restore drill succeeds in staging for platform/data foundations; RPO <= 15 minutes and RTO <= 60 minutes for core services; evidence hash-chain verification and queue replay idempotency checks pass; Keycloak realm/client/service-account integrity is verified post-restore.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T25b: Implement Full-Service Instrumentation and SLO Coverage
- **depends_on**: [T25, T12, T13, T14, T16a, T17, T20, T21, T22b, T23b, T26]
- **location**: `apps/api/src/telemetry`, `services/*/telemetry`, `infra/observability`
- **description**: Extend observability from baseline dashboards to full-service instrumentation coverage for queue, ingestion, detection, orchestrator hardening, approvals, scheduler/notifications, collector, compliance integration, attested exports, and billing paths.
- **validation**: 100% of launch-critical services expose agreed RED/USE metrics and traces; SLO alerts are verified for each critical service path including compliance/attested-export/billing and orchestrator guardrail paths.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T25c: Implement Extended Recovery Qualification for Launch-Critical Domains
- **depends_on**: [T25a, T24, T22b, T23b, T26]
- **location**: `infra/backup`, `tests/recovery`, `docs/recovery`
- **description**: Execute extended recovery qualification for compliance-attestation, billing/metering, and cross-service consistency before launch.
- **validation**: Full launch-scope recovery drill succeeds; post-restore legal-hold/deletion-attestation state is re-validated before tenant re-access; post-restore attested-export evidence-link integrity is verified; reconciliation artifacts are archived for audit.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T26: Implement Billing, Metering, and MSP Mode
- **depends_on**: [T10, T19, T17, T20, T6, T5a]
- **location**: `apps/api/src/billing`, `apps/web/src/app/billing`, `apps/web/src/app/msp`
- **description**: Add Stripe billing integration, usage metering, and MSP tenant hierarchy with co-managed workflows.
- **validation**: Webhook signature verification and idempotency tests pass; billing reconciliation matches usage ledger; billing service fails closed when required secrets are missing or invalid.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T27: Build Integrated QA, Red-Team, and Recovery Harness
- **depends_on**: [T7, T8, T11a, T14, T15, T16, T16a, T16b, T17, T19, T20, T21, T22b, T23b, T24, T25, T25a, T25b, T25c, T26]
- **location**: `tests/integration`, `tests/security`, `tests/redteam`, `tests/recovery`
- **description**: Build integrated verification for core flows, adversarial prompt testing, restore drills, launch-critical exports/compliance/billing checks, and policy bypass attempts.
- **validation**: Release-candidate run must pass 100% of non-flaky critical-path tests and >=95% of non-critical suites, with a frozen flake allowlist, 0 open critical-severity security findings, 100% restore drill success for declared recovery scope, onboarding-to-first-finding is included as a critical-path test, validation confirms deleted data is not resurrected after restore, sustained load/soak tests meet SLO error-budget and queue-backlog bounds, and emergency external credential-rotation drill passes with verified fail-closed behavior.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T28a: Complete and Review Required Pre-Beta Runbooks
- **depends_on**: [T3, T4a]
- **location**: `docs/runbooks`
- **description**: Complete and review pre-beta operational runbooks for onboarding, collector operations, data retention/deletion, incident response, connector troubleshooting, and platform-compromise security incidents.
- **validation**: Runbooks are written and reviewer-approved for onboarding, collector operations, data retention/deletion, incident response (NIST SP 800-61r3), connector troubleshooting, and security incident response for platform compromise (escalation matrix, communication templates, evidence preservation) before any beta tenant admission.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T28: Finalize Operational Runbooks
- **depends_on**: [T28a, T21, T22b, T24, T25c]
- **location**: `docs/runbooks`
- **description**: Finalize onboarding, connector, retention/deletion, collector, and internal incident-response runbooks using validated compliance/recovery behavior.
- **validation**: Final runbooks include tested recovery/compliance procedures with owners, triggers, and escalation paths.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T29: Validate Runbooks with Tabletop Exercises
- **depends_on**: [T27, T28]
- **location**: `docs/runbooks`, `docs/exercises`
- **description**: Execute tabletop exercises, capture issues, and finalize operational procedures.
- **validation**: All P0/P1 tabletop findings are closed before exit; lower-severity findings may remain only with approved owners and due dates; validated runbooks approved.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T30a: Execute Product Beta and Feedback Hardening Loop
- **depends_on**: [T19, T17, T21, T2a, T16a, T16b, T23a, T28a, T20, T25, T20a]
- **location**: `docs/beta`, `apps/api/src/telemetry/product`, `apps/web/src/app/feedback`
- **description**: Run early closed product beta operations, measure activation/remediation outcomes, and harden workflows based on real usage before full release-candidate gating.
- **validation**: Activation rate >= 60% within 7 days, median time-to-approved-action <= 36h, and top beta issues are triaged with owners and due dates; pre-beta platform self-audit using Nuclei/Nmap/Trivy has 0 open Critical/High findings; beta tenant admission is blocked unless T28a review approvals are present; until T25c is complete, an automated tenant-admission policy enforces synthetic/anonymized-only data for T30a.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T30b: Execute Release-Candidate Beta Validation
- **depends_on**: [T30a, T11a, T27, T29, T23b]
- **location**: `docs/beta`, `apps/api/src/telemetry/product`, `apps/web/src/app/feedback`
- **description**: Run release-candidate beta validation after full QA/runbook gates to confirm production readiness under real tenant behavior.
- **validation**: Activation rate >= 70% within 7 days, median time-to-approved-action <= 24h, and no unresolved P1 defects older than 7 days during RC beta window.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T30c: Execute Independent External Pentest and Close Findings
- **depends_on**: [T27, T30b]
- **location**: `docs/security/pentest`, `docs/launch/security-signoff`
- **description**: Run an external independent pentest on the release-candidate environment, triage findings, and close issues before launch (only non-High residual risk may be formally accepted).
- **validation**: Independent pentest report is delivered for the exact release-candidate SHA/image digests; all Critical/High findings are remediated and retested, or blocked from launch until closed; post-pentest code/config drift requires re-test or scoped differential retest with security sign-off.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T30d: Complete Legal/Contractual Launch Package and E&O Insurance
- **depends_on**: [T30b]
- **location**: `docs/legal`, `docs/launch/legal-signoff`
- **description**: Finalize launch legal package (ToS, DPA, Privacy Policy, Security Addendum) and bind required E&O/cyber insurance coverage.
- **validation**: Legal artifacts are versioned, approved, and linked to launch scope; required insurance policy is active with coverage terms recorded before go-live.
- **status**: Not Completed
- **log**:
- **files edited/created**:

### T31: Launch Readiness and Production Go-Live
- **depends_on**: [T8, T2a, T16a, T16b, T20, T20a, T22b, T23b, T25, T25a, T25b, T25c, T26, T27, T29, T30b, T30c, T30d]
- **location**: `docs/launch`, `infra/k8s/production`, `.github/workflows/release`
- **description**: Finalize launch checklist, go-live gates, rollback path, on-call readiness, and production release execution.
- **validation**: Go-live rehearsal achieves 100% rollback success, P1 MTTR runbook drill <= 60 minutes, launch-gate QA artifacts are tied to the exact release-candidate SHA/tag, runtime admission policy verifies signed/attested images, post-restore legal-hold/deletion-attestation checks pass before tenant re-access, sustained peak-load/soak tests pass with queue backlog and provider rate-limit behavior within SLO error-budget thresholds, emergency external credential-rotation drill is successful, primary/secondary on-call rotation is staffed for the first 30 days, paging drill succeeds across all escalation paths, incident-communications dry-run completes with approved templates, release workflow hard-fails if any required gate artifact is missing/stale/unreachable, break-glass override requires dual approval with immutable audit trail and short TTL and is explicitly prohibited for security/compliance/recovery gates or while any P0/P1 defect or High+ security/compliance finding is open, mandatory post-incident review is recorded for any break-glass use, and sign-off occurs with zero open P0/P1 defects and zero open High+ security/compliance findings.
- **status**: Not Completed
- **log**:
- **files edited/created**:

## Parallel Execution Groups

| Wave | Tasks | Can Start When |
|------|-------|----------------|
| 1 | T1, T2, T3, T4 | Immediately (including dev-minimum hetzner-k3s cluster deployment) |
| 2 | T2b, T5, T5a, T6, T7 | After T1, T2, T3, T4 |
| 3 | T2a, T4a | After T2b, T3, T4 |
| 4 | T8, T4b, T9, T10, T28a | After T2a, T4a, T6, T7 |
| 5 | T11, T18, T25 | Scanner, connector, and baseline observability prerequisites complete |
| 6 | T12 | Queue-orchestration prerequisites complete |
| 7 | T13 | Ingestion prerequisites complete |
| 8 | T11a, T14, T15, T16, T21 | Scanner expansion, detection/evidence/agent, and collector prerequisites complete |
| 9 | T16a, T19, T20a, T22a | Prompt hardening, onboarding, guardrails, and core compliance prerequisites complete |
| 10 | T16b, T17, T23a, T25a | Model eval/rollback, governed executor, core exports, and core recovery prerequisites complete |
| 11 | T20 | Scheduling-notifications prerequisites complete |
| 12 | T24, T26, T30a | Deletion-attestation, billing, and early beta prerequisites complete |
| 13 | T22b | Compliance-link integration prerequisites complete |
| 14 | T23b | Attested export prerequisites complete |
| 15 | T25c | Extended recovery prerequisites complete |
| 16 | T25b, T28 | Full-service observability and final runbook prerequisites complete |
| 17 | T27 | Full launch-critical test harness prerequisites complete |
| 18 | T29 | QA + final runbook prerequisites complete |
| 19 | T30b | Release-candidate beta prerequisites complete |
| 20 | T30c, T30d | External pentest and legal launch package prerequisites complete |
| 21 | T31 | Launch gate prerequisites complete |

## Environment Promotion Milestones
- Dev-minimum environment live: `T2`.
- Staging profile provisioned and validated: `T2b`.
- Staging security/compliance baseline enforced before broader staging use: `T2a + T7`.
- Production profile promotion eligible only after integrated launch-quality gates: `T27 + T30b + T31`.

## Testing Strategy
- Contract tests for APIs, tool schemas, and canonical data models first.
- Isolation tests for tenant boundaries across DB, API, queue, and collector paths.
- Security tests for policy bypass, prompt injection, unauthorized execution, and replay attacks.
- Reliability tests for retries, DLQ handling, restore drills, and degraded external dependency behavior.
- Compliance tests for evidence linkage, deletion attestations, and export validity.
- Release tests for launch checklist, rollback rehearsal, and SLO gate conformance.

## Risks & Mitigations
- Risk: Fast feature progress bypasses non-bypassable security controls.
- Mitigation: T3, T15, T16, and T17 are hard gates before beta execution.

- Risk: Queue/worker instability causes silent scan loss.
- Mitigation: T12 fault-injection tests plus T27 mandatory recovery suite.

- Risk: Compliance claims drift from verifiable evidence.
- Mitigation: T22a + T22b tie controls directly to T15 chain hashes and T24 deletion attestations.

- Risk: Billing errors or webhook spoofing at launch.
- Mitigation: T26 requires signature verification, idempotency, and ledger reconciliation checks.

- Risk: Operational unpreparedness during incidents.
- Mitigation: T28a completion/review gates plus T28 finalization and T29 tabletop validation before public launch.
