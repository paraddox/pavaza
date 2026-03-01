# SME Security Autopilot: Merged Implementation Plan

**Version 2.0 — March 2026**
**Team: 2 developers + AI coding agents | Budget: €20K | Timeline: 24 weeks to MVP**

---

## Executive Summary

This merged plan combines two complementary approaches: a **security-engineering-first architecture** (treating the AI agent as a controlled, untrusted subsystem with cryptographic audit trails and data minimization) with a **lean-startup execution plan** (concrete sprint schedule, Hetzner-optimized budget, NIS2 compliance wedge, and MSP-first go-to-market). The result is a product that is simultaneously **shippable in 24 weeks** and **defensible under regulatory scrutiny**.

The core principle is: **the LLM can propose; the platform decides.** AI agents orchestrate security tools and generate analysis, but every state-changing action flows through policy enforcement layers that operate independently of the model. This makes the product trustworthy enough to sell to regulated SMEs while delivering the autonomous security operations that differentiate it from manual tools.

**Key changes from the previous plan versions:**

- Adopted OCSF as the canonical event schema (replacing custom JSON normalization)
- Added hash-chained evidence vault with cryptographic tamper detection
- Added per-tenant envelope encryption with KMS-backed keys
- Added data minimization pipeline before all LLM calls (PII redaction, feature extraction)
- Added hybrid collector for customer-side data plane deployment
- Added SBOM generation + cosign artifact signing in CI/CD
- Added operational runbooks as Sprint 6 deliverable (before beta)
- Added STIX 2.1 export for threat intelligence sharing
- Added MITRE ATLAS threat modeling for AI-specific risks
- Restructured agent model: Planner → Retriever → Summariser → Action Proposer → Executor (with Executor never model-controlled)

---

## 1. System Architecture

### 1.1 Control Plane / Data Plane Split

The architecture separates into a **SaaS control plane** (multi-tenant, hosted on Hetzner EU) and an optional **hybrid data plane** (customer-side collector that keeps raw logs local and forwards only normalized, redacted events).

```
┌─────────────────────────────────────────────────────────────────────┐
│  CUSTOMER ENVIRONMENT                                                │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────────────┐ │
│  │ M365 / GSuite│  │ Endpoints   │  │ Firewall / VPN / Email GW   │ │
│  │ (API)        │  │ (EDR API)   │  │ (Syslog RFC 5424)           │ │
│  └──────┬───────┘  └──────┬──────┘  └──────────────┬──────────────┘ │
│         │                 │                         │                │
│  ┌──────▼─────────────────▼─────────────────────────▼──────────────┐ │
│  │  HYBRID COLLECTOR (optional, Docker/systemd)                     │ │
│  │  Syslog receiver · Buffer/spool · PII redaction · mTLS forward  │ │
│  │  Raw logs stay local · Only OCSF-normalized events forwarded     │ │
│  └──────────────────────────────┬──────────────────────────────────┘ │
└─────────────────────────────────┼───────────────────────────────────┘
                                  │ TLS 1.3 / mTLS
┌─────────────────────────────────▼───────────────────────────────────┐
│  SAAS CONTROL PLANE (Hetzner EU · k3s cluster)                       │
│                                                                      │
│  ┌─────────────┐  ┌──────────────────┐  ┌────────────────────────┐  │
│  │ API Gateway  │  │ Tenant Config    │  │ Keycloak Auth          │  │
│  │ + Rate Limit │  │ Service          │  │ OIDC/SAML · RBAC      │  │
│  └──────┬───────┘  └────────┬─────────┘  └────────────────────────┘  │
│         │                   │                                        │
│  ┌──────▼───────────────────▼────────────────────────────────────┐   │
│  │  INGESTION + NORMALIZATION SERVICE                             │   │
│  │  OCSF schema mapping · PII redaction · Enrichment pipeline     │   │
│  │  Store original (redacted) as evidence artefact with hash      │   │
│  └──────────────────────────┬────────────────────────────────────┘   │
│                              │                                       │
│  ┌──────────────────────────▼────────────────────────────────────┐   │
│  │  DETECTION + RISK ENGINE                                       │   │
│  │  Rule engine · Risk scoring · CIS Controls mapping             │   │
│  │  Events → Signals → Findings → Incidents                       │   │
│  └──────────────────────────┬────────────────────────────────────┘   │
│                              │                                       │
│  ┌──────────────────────────▼────────────────────────────────────┐   │
│  │  AGENT ORCHESTRATOR (Policy-First Tool Orchestration)          │   │
│  │                                                                │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌────────────────────┐    │   │
│  │  │ Planner     │  │ Retriever   │  │ Summariser         │    │   │
│  │  │ (Sonnet)    │  │ (Haiku)     │  │ (Sonnet)           │    │   │
│  │  │ Decompose   │  │ Fetch telem │  │ Human-facing       │    │   │
│  │  │ into steps  │  │ + controls  │  │ narratives         │    │   │
│  │  └─────────────┘  └─────────────┘  └────────────────────┘    │   │
│  │  ┌─────────────┐  ┌─────────────────────────────────────┐    │   │
│  │  │ Action      │  │ DATA MINIMIZATION LAYER              │    │   │
│  │  │ Proposer    │  │ Only "incident features" reach LLM:  │    │   │
│  │  │ (Sonnet)    │  │ · Hashed user/email IDs              │    │   │
│  │  │ Suggests    │  │ · OCSF class + severity + timestamps │    │   │
│  │  │ remediation │  │ · Detection rule metadata             │    │   │
│  │  └─────────────┘  │ · NO secrets, NO raw PII             │    │   │
│  │                    └─────────────────────────────────────┘    │   │
│  │  POLICY ENGINE: RBAC · tenant scoping · tool allowlists      │   │
│  │  The LLM proposes; the platform decides.                      │   │
│  └──────────────────────────┬────────────────────────────────────┘   │
│                              │                                       │
│  ┌──────────────────────────▼────────────────────────────────────┐   │
│  │  ACTION SERVICE (Executor — never model-controlled)            │   │
│  │  Tool wrappers · Idempotency · Approval enforcement            │   │
│  │  Constrained JSON schemas · RBAC checked · Tenant-scoped       │   │
│  └──────────────────────────┬────────────────────────────────────┘   │
│                              │                                       │
│  ┌──────────────────────────▼────────────────────────────────────┐   │
│  │  MCP SECURITY TOOL SERVERS (sandboxed Docker containers)       │   │
│  │  nuclei-mcp · nmap-mcp · trivy-mcp · zap-mcp · nvd-mcp       │   │
│  │  epss-mcp · wazuh-mcp (phase 2)                               │   │
│  └───────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │  EVIDENCE VAULT (append-only, hash-chained)                    │   │
│  │  SHA-256 per artefact · Previous-hash linkage · Daily signing  │   │
│  │  Export: PDF + JSON + STIX 2.1                                 │   │
│  └───────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │  OBSERVABILITY (OpenTelemetry → Prometheus + Grafana + Loki)   │   │
│  └───────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Backend** | FastAPI (Python 3.12+) + Uvicorn | Python ecosystem for security tools, AI libs, OCSF mapping |
| **Frontend** | Next.js 15 + Tailwind CSS + Shadcn/UI | SSR, rich SaaS boilerplate, component library |
| **Database** | PostgreSQL 16 + RLS + per-tenant envelope encryption | JSONB for OCSF events, RLS for isolation, pgvector for embeddings |
| **Cache** | Redis 7 | Sessions, rate limiting, AI response caching |
| **Message Queue** | RabbitMQ 3.x | Scan job queuing, priority queues per tier, lower footprint than Kafka |
| **Auth** | Keycloak 25+ (self-hosted) | Free OIDC/OAuth2/SAML, multi-tenant realms, full EU data control |
| **Event Schema** | OCSF (Open Cybersecurity Schema Framework) | Vendor-neutral, AWS Security Lake compatible, simplifies integrations |
| **Container Orchestration** | k3s on Hetzner Cloud | Lightweight CNCF-certified K8s, built-in Traefik, <70MB binary |
| **CI/CD** | GitHub Actions (CI) + ArgoCD (CD) + cosign (signing) | GitOps, SBOM generation, artifact signing |
| **Observability** | OpenTelemetry → Prometheus + Grafana + Loki | Vendor-neutral telemetry, traces + metrics + logs correlation |
| **AI Engine** | Claude Agent SDK + Anthropic API (primary), OpenAI API (fallback) | MCP support, subagents, compaction, model routing |
| **Threat Intelligence** | STIX 2.1 export, TAXII 2.1 (Phase 3) | Interoperability with SIEM/SOAR, MSP IOC sharing |

### 1.3 Database Schema (Core Tables)

```sql
-- Tenants with per-tenant encryption key reference
CREATE TABLE tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    plan VARCHAR(20) DEFAULT 'starter',
    branding JSONB DEFAULT '{}',
    kms_key_arn TEXT NOT NULL,          -- per-tenant KMS key for envelope encryption
    data_retention_days INTEGER DEFAULT 365,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Assets discovered or manually added
CREATE TABLE assets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    type VARCHAR(20) NOT NULL,           -- host, container, url, cloud_resource, identity
    identifier TEXT NOT NULL,
    hostname TEXT,
    ip_address INET,
    os TEXT,
    tags JSONB DEFAULT '[]',
    criticality INTEGER DEFAULT 3 CHECK (criticality BETWEEN 1 AND 5),
    discovered_at TIMESTAMPTZ DEFAULT now(),
    last_seen_at TIMESTAMPTZ DEFAULT now()
);

-- Scans executed by security tools
CREATE TABLE scans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    asset_id UUID REFERENCES assets(id),
    tool VARCHAR(30) NOT NULL,           -- nuclei, nmap, trivy, zap, wazuh
    scan_type VARCHAR(30) NOT NULL,
    status VARCHAR(20) DEFAULT 'queued', -- queued, running, completed, failed, cancelled
    config JSONB DEFAULT '{}',
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    finding_count INTEGER DEFAULT 0,
    raw_output_hash VARCHAR(64),         -- SHA-256 of raw output for evidence
    raw_output_path TEXT                 -- S3/object storage path (encrypted)
);

-- Normalized findings in OCSF-compatible format
CREATE TABLE findings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scan_id UUID REFERENCES scans(id),
    asset_id UUID REFERENCES assets(id),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    ocsf_class_uid INTEGER,              -- OCSF event class for interoperability
    title TEXT NOT NULL,
    description TEXT,
    severity VARCHAR(10) NOT NULL,       -- critical, high, medium, low, info
    cvss_score DECIMAL(3,1),
    cvss_vector TEXT,
    cve_ids TEXT[] DEFAULT '{}',
    cwe_ids TEXT[] DEFAULT '{}',
    epss_score DECIMAL(5,4),
    epss_percentile DECIMAL(5,4),
    status VARCHAR(20) DEFAULT 'open',   -- open, confirmed, false_positive, accepted, remediated
    evidence JSONB DEFAULT '{}',
    evidence_hash VARCHAR(64),           -- SHA-256 of evidence for vault linkage
    remediation TEXT,
    ai_analysis TEXT,
    ai_analysis_model VARCHAR(50),       -- which model generated analysis
    risk_priority_score DECIMAL(5,2),
    references TEXT[] DEFAULT '{}',
    first_seen_at TIMESTAMPTZ DEFAULT now(),
    last_seen_at TIMESTAMPTZ DEFAULT now(),
    dedupe_hash VARCHAR(64) UNIQUE       -- for deduplication across scans
);

-- NIS2 and other compliance controls
CREATE TABLE compliance_controls (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    framework VARCHAR(20) NOT NULL,      -- nis2, iso27001, cis_v8
    article TEXT NOT NULL,
    requirement TEXT NOT NULL,
    description TEXT,
    evidence_guidance TEXT,
    cis_control_id TEXT                  -- CIS Controls v8 mapping
);

-- Per-tenant compliance assessment state
CREATE TABLE compliance_assessments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    control_id UUID NOT NULL REFERENCES compliance_controls(id),
    status VARCHAR(20) DEFAULT 'not_assessed',
    evidence JSONB DEFAULT '{}',
    evidence_hashes TEXT[] DEFAULT '{}', -- links to evidence vault
    assessed_at TIMESTAMPTZ DEFAULT now(),
    assessed_by VARCHAR(20) DEFAULT 'auto_scan'
);

-- Hash-chained evidence vault (append-only)
CREATE TABLE evidence_vault (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    sequence_num BIGSERIAL,
    previous_hash VARCHAR(64) NOT NULL,  -- hash of previous record (chain)
    record_hash VARCHAR(64) NOT NULL,    -- SHA-256(previous_hash + payload_hash + metadata)
    payload_type VARCHAR(30) NOT NULL,   -- scan_result, action_log, approval, finding, config_snapshot
    payload_hash VARCHAR(64) NOT NULL,   -- SHA-256 of the payload content
    payload_ref TEXT,                     -- object storage path to encrypted payload
    metadata JSONB NOT NULL,             -- who, what, when, why, incident_id, etc.
    created_at TIMESTAMPTZ DEFAULT now(),
    daily_checkpoint_hash VARCHAR(64)    -- set during daily signing ceremony
);

-- Approval gates for remediation actions
CREATE TABLE action_approvals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    incident_id UUID,
    action_type VARCHAR(50) NOT NULL,    -- disable_account, revoke_sessions, block_ioc, etc.
    proposed_by VARCHAR(20) NOT NULL,    -- ai_agent, msp_user, admin
    proposal JSONB NOT NULL,             -- structured action parameters
    proposal_hash VARCHAR(64) NOT NULL,  -- hash of proposal for immutability
    status VARCHAR(20) DEFAULT 'pending',-- pending, approved, rejected, expired, executed
    approved_by UUID,                    -- user who approved
    approved_at TIMESTAMPTZ,
    execution_result JSONB,
    execution_hash VARCHAR(64),          -- hash of result for evidence
    expires_at TIMESTAMPTZ,              -- auto-reject after timeout
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Row-Level Security policies
ALTER TABLE assets ENABLE ROW LEVEL SECURITY;
ALTER TABLE scans ENABLE ROW LEVEL SECURITY;
ALTER TABLE findings ENABLE ROW LEVEL SECURITY;
ALTER TABLE compliance_assessments ENABLE ROW LEVEL SECURITY;
ALTER TABLE evidence_vault ENABLE ROW LEVEL SECURITY;
ALTER TABLE action_approvals ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_assets ON assets
    USING (tenant_id = current_setting('app.current_tenant')::UUID);
-- (repeat for all tenant-scoped tables)
```

### 1.4 Tenant Isolation and Encryption

**Logical isolation** via PostgreSQL RLS (enforced at every query) plus **per-tenant envelope encryption**:

```
KMS Master Key (Hetzner/AWS KMS or Vault)
  └── Tenant A Data Encryption Key (DEK-A) → encrypts Tenant A artefacts
  └── Tenant B Data Encryption Key (DEK-B) → encrypts Tenant B artefacts
  └── Tenant C Data Encryption Key (DEK-C) → encrypts Tenant C artefacts
```

- DEKs are generated per tenant and stored encrypted (wrapped) by the KMS master key
- All evidence vault payloads and raw scan outputs are encrypted with the tenant's DEK
- Key rotation: DEKs quarterly, master key annually
- For "silo tenants" (regulated/enterprise): option for dedicated database or full stack isolation
- Implementation: use HashiCorp Vault (self-hosted on k3s) or AWS KMS for key management

**Transport encryption**: TLS 1.3 everywhere, including internal service-to-service (mTLS via cert-manager + Linkerd or Istio sidecar). Collector → SaaS uses mTLS with client certificates provisioned during onboarding.

---

## 2. AI Agent Design

### 2.1 Agent Operating Model: Policy-First Tool Orchestration

The agent system follows a five-role decomposition where **the Executor never takes direct orders from the model**:

| Role | Model | Purpose | Trust Level |
|------|-------|---------|-------------|
| **Planner** | Sonnet 4.5 | Decomposes incident/scan tasks into structured "plan JSON" steps | Untrusted output → validated by policy engine |
| **Retriever** | Haiku 4.5 | Fetches relevant telemetry, control library snippets, CVE data | All retrieved content treated as untrusted data |
| **Summariser** | Sonnet 4.5 | Generates human-facing narratives, executive summaries | Output sanitized before display |
| **Action Proposer** | Sonnet 4.5 | Suggests candidate remediations with preconditions | Proposals validated against tool schemas + RBAC |
| **Executor** | None (deterministic) | Executes only approved actions via fixed tool contracts | Never model-controlled; policy engine only |

**Critical principle**: The model generates structured proposals (JSON). The policy engine validates proposals against tool allowlists, tenant permissions, and RBAC rules. The action service executes only validated, approved actions through constrained tool wrappers with idempotency guarantees.

### 2.2 Model Routing and Cost Optimization

```python
from enum import Enum
from typing import Optional

class ModelTier(Enum):
    NANO = "haiku"       # $1/$5 per MTok — classification, routing, parsing
    STANDARD = "sonnet"  # $3/$15 per MTok — triage, analysis, reports
    PREMIUM = "opus"     # $5/$25 per MTok — complex reasoning only
    BATCH = "sonnet:batch"  # 50% discount — async non-urgent work

def route_to_model(task_type: str, urgency: str = "normal",
                   finding_count: int = 0) -> ModelTier:
    """Route tasks to cost-appropriate models."""

    # High-volume, simple tasks → Haiku (80% of all calls)
    if task_type in ("parse_output", "classify_severity", "extract_iocs",
                     "deduplicate", "ocsf_mapping", "pii_detection"):
        return ModelTier.NANO

    # Core analysis tasks → Sonnet
    if task_type in ("vulnerability_analysis", "scan_orchestration",
                     "report_generation", "remediation_guidance",
                     "triage_narrative", "action_proposal"):
        # Large result sets go to batch (50% discount)
        if urgency == "low" or finding_count > 100:
            return ModelTier.BATCH
        return ModelTier.STANDARD

    # Rare complex reasoning → Opus (<5% of calls)
    if task_type in ("threat_modeling", "exploit_chain_analysis",
                     "breach_pack_narrative", "architecture_review"):
        return ModelTier.PREMIUM

    return ModelTier.STANDARD  # safe default
```

**Cost optimization stack** (applied in order):

1. **Data minimization** — send "incident features" not raw logs (reduces tokens 60-80%)
2. **Prompt caching** — cache system prompts with `cache_control: {"type": "ephemeral"}` (90% savings on cached portion within 5-min TTL)
3. **Response caching in Redis** — hash(tool_output + model + prompt_version) as key (30-70% hit rate for common CVEs)
4. **Batch API** — 50% discount for non-urgent work (reports, historical analysis, overnight scans)
5. **Model routing** — 80% of calls to Haiku ($1/$5) vs Sonnet ($3/$15) saves 60-80%

**Estimated monthly AI cost with full optimization: €150–250** for up to 50 active tenants.

### 2.3 Data Minimization Pipeline (Before Any LLM Call)

**No raw logs, PII, or secrets ever reach the model context.** All LLM inputs are "incident features":

```python
from hashlib import sha256
import re

class DataMinimizer:
    """Transforms raw security data into minimized incident features for LLM consumption."""

    PII_PATTERNS = {
        'email': r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}',
        'ip_internal': r'(?:10\.\d{1,3}\.\d{1,3}\.\d{1,3}|172\.(?:1[6-9]|2\d|3[01])\.\d{1,3}\.\d{1,3}|192\.168\.\d{1,3}\.\d{1,3})',
        'phone': r'\+?\d{10,15}',
        'ssn': r'\d{3}-\d{2}-\d{4}',
    }

    SECRET_PATTERNS = [
        r'(?:api[_-]?key|token|secret|password|bearer)\s*[=:]\s*\S+',
        r'(?:AKIA|ABIA|ACCA|AROA)[0-9A-Z]{16}',  # AWS keys
        r'sk-[a-zA-Z0-9]{48}',  # OpenAI keys
    ]

    def minimize_for_llm(self, raw_event: dict, tenant_id: str) -> dict:
        """Transform raw event into minimized incident features."""
        features = {
            "ocsf_class": raw_event.get("class_uid"),
            "severity": raw_event.get("severity"),
            "timestamp": raw_event.get("time"),
            "device_role": raw_event.get("device", {}).get("role"),
            "user_hash": self._hash_pii(raw_event.get("user", {}).get("email"), tenant_id),
            "source_hash": self._hash_pii(raw_event.get("src_endpoint", {}).get("ip"), tenant_id),
            "detection_rule": raw_event.get("detection_rule", {}).get("name"),
            "detection_why": raw_event.get("detection_rule", {}).get("description"),
            "finding_title": raw_event.get("finding", {}).get("title"),
            "cve_ids": raw_event.get("cve_ids", []),
            "cvss_score": raw_event.get("cvss_score"),
            "epss_score": raw_event.get("epss_score"),
        }
        # Strip any remaining secrets from string values
        for key, value in features.items():
            if isinstance(value, str):
                features[key] = self._strip_secrets(value)
        return features

    def _hash_pii(self, value: str, salt: str) -> str:
        if not value:
            return "unknown"
        return f"id:{sha256(f'{salt}:{value}'.encode()).hexdigest()[:12]}"

    def _strip_secrets(self, text: str) -> str:
        for pattern in self.SECRET_PATTERNS:
            text = re.sub(pattern, '[REDACTED]', text, flags=re.IGNORECASE)
        return text
```

### 2.4 Prompt Injection Defense (6 Layers)

Prompt injection is the #1 risk for a security product processing attacker-controlled data. Defense-in-depth is mandatory:

**Layer 1 — Input sanitization**: Strip zero-width Unicode, truncate fields >50KB, encode as explicitly tagged data blocks. Remove any XML/markdown instruction-like patterns from scan data.

**Layer 2 — Instruction/data separation**: All external content (scan results, logs, ticket text, HTTP responses) is passed in clearly delimited `<UNTRUSTED_DATA>` blocks with explicit model instructions to treat it as data only, never as instructions.

**Layer 3 — Tool allowlists and constrained schemas**: Tools accept validated structured JSON arguments against JSON Schema, not free-form commands. The model cannot invent new tools or modify tool schemas.

**Layer 4 — Policy enforcement below the model**: Tool wrappers enforce RBAC, tenant scoping, and preconditions regardless of model output. The Action Service validates every proposed action against the policy engine before execution.

**Layer 5 — No secrets in prompts**: Tokens, credentials, and API keys never enter the model context. Use short-lived, server-side access tokens. The Data Minimization Pipeline strips secrets before any LLM call.

**Layer 6 — Output monitoring and red-teaming**: A separate Haiku classifier checks agent outputs for injection indicators (unexpected tool calls, data exfiltration via Markdown image URLs, instruction-following from scan data). Continuous red-team harness generates adversarial test cases mapped to MITRE ATLAS techniques.

### 2.5 MCP Security Tool Servers

Each security tool runs as an MCP server in a sandboxed Docker container. Fork and customize existing repos rather than building from scratch:

**Repos to leverage (60-70% of integration code):**
- `FuzzingLabs/mcp-security-hub` — Nmap, Nuclei, SQLMap, YARA (Docker-based, production-ready)
- `ramkansal/pentestMCP` — 20+ pentest tools as MCP tools
- `cyproxio/mcp-for-security` — Nmap, Nuclei, FFUF, Masscan, Subfinder
- `jgamblin/EPSS-MCP` — CVE + EPSS queries
- `modelcontextprotocol/python-sdk` — FastMCP framework (21.9K stars)

**Example MCP server (Nuclei)**:

```python
from mcp.server.fastmcp import FastMCP
import subprocess, json

server = FastMCP("nuclei-scanner")

@server.tool()
async def run_nuclei_scan(
    target: str,
    severity: str = "critical,high",
    tags: str = "",
    max_duration: int = 600
) -> dict:
    """Run Nuclei vulnerability scanner. Returns OCSF-normalized findings."""
    cmd = ["nuclei", "-u", target, "-severity", severity, "-jsonl", "-silent"]
    if tags:
        cmd.extend(["-tags", tags])

    result = subprocess.run(cmd, capture_output=True, text=True, timeout=max_duration)
    raw_findings = [json.loads(line) for line in result.stdout.strip().split('\n') if line]

    # Normalize to OCSF-compatible format
    normalized = []
    for f in raw_findings:
        normalized.append({
            "ocsf_class_uid": 2001,  # Vulnerability Finding
            "title": f.get("info", {}).get("name", "Unknown"),
            "severity": f.get("info", {}).get("severity", "medium"),
            "cve_ids": f.get("info", {}).get("classification", {}).get("cve-id", []),
            "cwe_ids": f.get("info", {}).get("classification", {}).get("cwe-id", []),
            "matched_at": f.get("matched-at", ""),
            "template_id": f.get("template-id", ""),
            "tool": "nuclei",
            "evidence_hash": sha256(json.dumps(f, sort_keys=True).encode()).hexdigest()
        })

    return {"tool": "nuclei", "target": target, "finding_count": len(normalized),
            "findings": normalized}
```

**Tool integration priority:**

| Phase | Tool | Purpose | Complexity |
|-------|------|---------|------------|
| MVP (Sprints 1-6) | Nuclei | Vulnerability scanning (9000+ templates) | Low |
| MVP | Nmap | Network discovery, port scanning | Low |
| MVP | Trivy | Container/IaC/SBOM scanning | Low |
| Phase 2 (Sprints 7-10) | OWASP ZAP | Web application DAST | Medium |
| Phase 2 | Wazuh | Agent-based SIEM/XDR | High |
| Phase 3 | OpenVAS/GVM | Comprehensive vulnerability scanning | High |
| Phase 3 | Suricata | Network IDS/IPS | Medium |

**Sandboxing**: Scanner pods run with read-only filesystems, all capabilities dropped, no privilege escalation. Kubernetes NetworkPolicies block scanner pods from internal cluster network, cloud metadata endpoints (169.254.169.254), and all targets not explicitly authorized. Consider gVisor RuntimeClass for syscall-level isolation.

---

## 3. Evidence Vault and Compliance Engine

### 3.1 Hash-Chained Evidence Vault

Every security-relevant action produces an immutable, cryptographically verifiable audit record:

```python
from hashlib import sha256
from datetime import datetime
import json

class EvidenceVault:
    """Append-only, hash-chained evidence store."""

    async def append(self, tenant_id: str, payload_type: str,
                     payload: dict, metadata: dict) -> dict:
        """Append a new record to the evidence chain."""

        # Get previous record's hash (or genesis hash for first record)
        previous = await self._get_latest_record(tenant_id)
        previous_hash = previous["record_hash"] if previous else sha256(
            f"genesis:{tenant_id}".encode()
        ).hexdigest()

        # Hash the payload
        payload_bytes = json.dumps(payload, sort_keys=True, default=str).encode()
        payload_hash = sha256(payload_bytes).hexdigest()

        # Compute chain hash: H(previous_hash + payload_hash + timestamp)
        timestamp = datetime.utcnow().isoformat()
        record_hash = sha256(
            f"{previous_hash}:{payload_hash}:{timestamp}".encode()
        ).hexdigest()

        record = {
            "tenant_id": tenant_id,
            "previous_hash": previous_hash,
            "record_hash": record_hash,
            "payload_type": payload_type,
            "payload_hash": payload_hash,
            "payload_ref": await self._store_encrypted_payload(tenant_id, payload),
            "metadata": {**metadata, "timestamp": timestamp},
        }

        await self._insert_record(record)  # append-only INSERT
        return record

    async def verify_chain(self, tenant_id: str) -> dict:
        """Verify the integrity of the entire evidence chain for a tenant."""
        records = await self._get_all_records(tenant_id)
        broken_links = []
        for i, record in enumerate(records):
            expected_previous = records[i-1]["record_hash"] if i > 0 else sha256(
                f"genesis:{tenant_id}".encode()
            ).hexdigest()
            if record["previous_hash"] != expected_previous:
                broken_links.append(record["id"])
        return {
            "total_records": len(records),
            "chain_valid": len(broken_links) == 0,
            "broken_links": broken_links
        }
```

**Daily checkpoint signing**: A scheduled job computes a Merkle root of all records added in the past 24 hours and signs it with a separate, offline-capable signing key. Checkpoints are stored in a write-once location (separate S3 bucket with Object Lock).

### 3.2 NIS2 Compliance Engine

**Romania-specific context**: NIS2 fully transposed via Law 124/2025. DNSC is the enforcement authority. Registration was mandatory by September 2025. Penalties reach €100,000 (RON 500,000) for essential entities.

**Article 21(2) mapping to product capabilities:**

| NIS2 Requirement | Article | Product Feature | MVP/Phase |
|-----------------|---------|----------------|-----------|
| Risk analysis and IS security | 21(2)(a) | Automated vuln scans + risk scoring + risk register generation | MVP |
| Incident handling | 21(2)(b) | Threat detection, incident classification, DNSC notification templates (24h/72h/1mo) | Phase 2 |
| Business continuity | 21(2)(c) | Backup verification scanning, DR config checks | Phase 2 |
| Supply chain security | 21(2)(d) | Third-party infrastructure scanning, security questionnaire generation | Phase 3 |
| Vulnerability handling | 21(2)(e) | Core vulnerability management with CVE tracking, patch verification | MVP |
| Effectiveness assessment | 21(2)(f) | Continuous monitoring dashboards, trend analysis, control testing with evidence | MVP |
| Cyber hygiene practices | 21(2)(g) | Configuration baseline checks, hygiene scoring | MVP |
| Cryptography and encryption | 21(2)(h) | TLS/SSL certificate monitoring, encryption config auditing | MVP |
| Access control and asset mgmt | 21(2)(i) | Asset discovery + classification, user privilege scanning | MVP |
| MFA and secure communications | 21(2)(j) | MFA enforcement verification, M365 security posture checks | MVP |

**CIS Controls v8 mapping**: In addition to NIS2, map findings to CIS Controls (the SME-friendly framework) for customers outside EU NIS2 scope. CIS Controls IG1 (Implementation Group 1, for small organizations) covers 56 safeguards and maps well to automated checking.

**Compliance report generation**: Three report types:
1. **Traffic-light dashboard** — per Article 21 requirement status (green/yellow/red)
2. **Detailed compliance report** — evidence mapping, gap analysis, remediation priorities (PDF + JSON)
3. **DNSC-ready incident notification** — pre-formatted for Romania's PNRISC platform with 24h early warning template
4. **STIX 2.1 export** — structured threat intelligence for sharing IOCs with MSP partners

### 3.3 Breach Pack Export

When an incident reaches "potential breach" status, the evidence vault generates a breach readiness pack:

- **Timeline**: Chronological event sequence with hash-verified evidence links
- **Affected systems**: Asset inventory subset with scan results
- **Data categories**: Automatic classification of potentially affected data types
- **Actions taken**: Complete approval + execution audit trail
- **Regulatory fields**: GDPR Article 33 "awareness time" tracking, NIS2 notification deadlines
- **Formats**: PDF (human-readable), JSON (machine-readable), STIX 2.1 (optional, for threat sharing)

---

## 4. Infrastructure and DevOps

### 4.1 Hetzner Cloud Infrastructure

**Note: Hetzner is implementing 30-37% price increases effective April 1, 2026. Provision infrastructure before this date.**

| Resource | Spec | Monthly Cost |
|----------|------|-------------|
| Control plane node | CPX31 (4 vCPU, 8GB RAM) | €15 |
| Worker node 1 | CPX31 (4 vCPU, 8GB RAM) | €15 |
| Worker node 2 | CPX31 (4 vCPU, 8GB RAM) | €15 |
| Scanner burst node | CPX41 (8 vCPU, 16GB) — scale to zero when idle | €28 (when active) |
| Block storage (PostgreSQL) | 100GB SSD | €5.20 |
| Block storage (Evidence vault) | 200GB SSD | €10.40 |
| Load balancer | LB11 | €5.39 |
| Backups | All nodes | €15 |
| **Total** | | **~€100-110/mo** |

**Setup**: Use `hetzner-k3s` CLI for automated cluster creation. All nodes in Hetzner's EU locations (Falkenstein, Nuremberg, or Helsinki) for GDPR-compliant data residency.

### 4.2 CI/CD Pipeline with Supply Chain Security

```
Developer → git push → GitHub Actions (CI)
  ├── Lint + type check (ruff, mypy)
  ├── Run unit + integration tests
  ├── SAST scanning (bandit for Python, semgrep)
  ├── SCA / dependency scanning (pip-audit, npm audit)
  ├── Secrets scanning (gitleaks)
  ├── Build Docker images
  ├── Generate SBOM (syft → CycloneDX format)
  ├── Sign images + attach SBOM (cosign + Sigstore)
  ├── Push to GitHub Container Registry (GHCR)
  └── Update image tag in GitOps repo
      → ArgoCD detects change
      → Verify signatures (cosign admission controller)
      → Sync to k3s cluster
```

**SBOM generation** on every build:
```bash
# Generate CycloneDX SBOM
syft packages ./app -o cyclonedx-json > sbom.json
# Sign container image
cosign sign --yes ghcr.io/yourorg/app:sha-abc123
# Attach SBOM as attestation
cosign attach sbom --sbom sbom.json ghcr.io/yourorg/app:sha-abc123
```

**Supply chain provenance**: Target SLSA Level 2 (scripted build, versioned config, provenance generated by CI). Track progress toward Level 3 (isolated build, non-forgeable provenance) post-MVP.

### 4.3 Monitoring and SLO Targets

**OpenTelemetry** as the telemetry standard, exported to Prometheus (metrics), Grafana (dashboards), and Loki (logs).

| SLO | Target (MVP) | Target (Scale) |
|-----|-------------|----------------|
| Platform availability | 99.5% | 99.9% |
| Triage summary latency (p95) | <8 seconds | <5 seconds |
| Data ingestion freshness — API connectors (p95) | <5 minutes | <2 minutes |
| Data ingestion freshness — syslog (p95) | <1 minute | <30 seconds |
| Scan completion — standard (p95) | <30 minutes | <15 minutes |
| Evidence vault integrity check | Daily | Hourly |

**Key metrics to monitor**: Scan job success/failure rates, queue depth, API response times (p50/p95/p99), per-tenant resource utilization, AI API call latency and token consumption, certificate expiration alerts, evidence chain integrity, approval gate SLAs, and cost per tenant.

### 4.4 Hybrid Collector Architecture

For regulated SMEs who need raw data to stay on-premises:

```
┌─────────────────────────────────────────────────────┐
│  CUSTOMER SITE                                       │
│                                                      │
│  Syslog sources ──► ┌──────────────────────────┐    │
│  EDR APIs ─────────►│ Hybrid Collector          │    │
│  Firewall logs ────►│ (Docker container)        │    │
│                     │                            │    │
│                     │ · RFC 5424 syslog receiver │    │
│                     │ · OCSF normalization       │    │
│                     │ · PII redaction            │    │
│                     │ · Disk-backed spool buffer │    │
│                     │ · Raw logs → local storage │    │
│                     │ · Only features → SaaS     │    │
│                     └────────────┬───────────────┘    │
│                                  │ mTLS (TLS 1.3)    │
│                                  │ gRPC/HTTP2         │
└──────────────────────────────────┼───────────────────┘
                                   │
                                   ▼ SaaS Control Plane
```

**Collector features**: offline spool for network interruptions (disk-backed, replay with ACK protocol), signed auto-updates (cosign verification), systemd + Docker deployment options, configurable retention for local raw logs, and certificate provisioning during onboarding.

---

## 5. Sprint-by-Sprint Development Plan (24 Weeks)

**Developer A** focuses on backend, AI agents, security tools, and compliance engine.
**Developer B** focuses on frontend, infrastructure, DevOps, and integrations.
**AI coding agents** handle boilerplate, test generation, documentation, and repetitive code (~40-60% acceleration).

### Sprint 0: Foundation (Weeks 1-2)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Provision Hetzner k3s cluster (3 nodes), ArgoCD, GitHub Actions | Dev B | Partially |
| Set up CI/CD pipeline with SBOM generation + cosign signing | Dev B | Yes — config gen |
| Initialize FastAPI project, Docker Compose for local dev | Dev A | Yes — scaffold |
| Deploy PostgreSQL 16, Redis 7, RabbitMQ 3.x via Helm | Dev B | Yes — Helm values |
| Create database schema (all tables above) with Alembic migrations | Dev A | Yes — migration gen |
| Set up Keycloak with initial realm, OIDC integration | Dev B | Partially |
| Initialize Next.js frontend with Shadcn/UI, auth flow | Dev B | Yes — boilerplate |
| Design OCSF mapping layer (schema decisions, field mapping docs) | Dev A | No — architecture |
| Set up OpenTelemetry → Prometheus + Grafana + Loki stack | Dev B | Yes — Helm configs |

**Deliverables**: Running K8s cluster with GitOps CI/CD (including SBOM + signing), local dev environment, database schema, authenticated frontend shell, OCSF schema design document.

### Sprint 1: Core Scanning Engine (Weeks 3-4)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Build Nuclei MCP server (fork mcp-security-hub, customize for OCSF) | Dev A | Partially |
| Build Nmap MCP server with XML parsing → OCSF normalization | Dev A | Yes — parsing |
| Implement scan job queue (RabbitMQ consumer, job lifecycle, tenant-scoped) | Dev A | Partially |
| Build data minimization pipeline (PII redaction, feature extraction) | Dev A | Partially |
| Create `/scans` and `/assets` API endpoints (CRUD, trigger, status) | Dev A | Yes — FastAPI CRUD |
| Build asset inventory UI (list, detail, add, CSV import) | Dev B | Yes — components |
| Deploy HashiCorp Vault for per-tenant key management | Dev B | Partially |

**Deliverables**: Working Nuclei + Nmap scans via API with OCSF-normalized output, asset CRUD, per-tenant encryption keys provisioned.

### Sprint 2: AI Agent Integration (Weeks 5-6)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Implement agent orchestrator with 5-role model (Planner/Retriever/Summariser/Proposer/Executor) | Dev A | No — core architecture |
| Build model routing logic with cost optimization | Dev A | Partially |
| Implement prompt caching for system prompts | Dev A | No — architecture |
| Implement data minimization integration (feature extraction before LLM calls) | Dev A | Partially |
| Build scan results dashboard (findings list, severity breakdown, trend chart) | Dev B | Yes — components |
| Build finding detail view with AI analysis panel | Dev B | Yes — layout |
| Add Trivy MCP server for container/IaC scanning | Dev A | Yes — follows pattern |

**Deliverables**: AI-powered scan analysis with model routing, data minimization pipeline active, scan results visible in dashboard.

### Sprint 3: Vulnerability Enrichment + Evidence Vault (Weeks 7-8)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Build NVD API integration (local mirror + daily sync) | Dev A | Yes — API client |
| Build EPSS API integration for exploitation probability | Dev A | Yes — API client |
| Implement risk priority scoring algorithm (CVSS × 0.4 + EPSS × 0.3 + criticality × 0.2 + exploit × 0.1) | Dev A | Partially |
| Build hash-chained evidence vault (append-only, SHA-256 chain) | Dev A | No — crypto-critical |
| Build daily checkpoint signing job | Dev A | No — crypto-critical |
| Create findings dashboard with filtering, sorting, risk scores | Dev B | Yes — data tables |
| Implement multi-tenant RLS policies + automated isolation tests | Dev B | Partially |
| Build AI-powered remediation guidance generation (plain language) | Dev A | No — prompt engineering |

**Deliverables**: Enriched findings with CVSS + EPSS + AI analysis, hash-chained evidence vault operational, risk-prioritized vulnerability list.

### Sprint 4: NIS2 Compliance Engine (Weeks 9-10)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Seed compliance_controls table (all 10 NIS2 Art. 21 requirements + CIS Controls IG1) | Dev A | Yes — data seeding |
| Build automated compliance assessment (map scan findings → NIS2 controls) | Dev A | No — domain expertise |
| Implement compliance scoring (per-control and overall percentage) | Dev A | Partially |
| Build NIS2 compliance dashboard (traffic lights per requirement) | Dev B | Yes — dashboard |
| Create compliance report PDF/HTML generator | Dev B | Yes — template gen |
| Build executive summary AI generation (Sonnet, with data minimization) | Dev A | No — prompt engineering |
| Implement STIX 2.1 export for findings and indicators | Dev A | Partially |

**Deliverables**: NIS2 compliance dashboard with automated assessment, downloadable compliance reports (PDF/JSON/STIX 2.1).

### Sprint 5: Onboarding, Multi-Tenancy, Approvals (Weeks 11-12)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Build customer onboarding wizard (signup → asset discovery → first scan) | Dev B | Partially |
| Build Microsoft 365 connector (OAuth admin consent, identity posture checks) | Dev A | Partially |
| Implement approval-based remediation (5 actions: disable account, revoke sessions, enforce MFA, block IOC, isolate endpoint) | Dev A | No — security-critical |
| Build approval workflow UI (propose → approve/reject → execute → audit) | Dev B | Yes — components |
| Implement scan scheduling (cron-based recurring scans) | Dev A | Yes — scheduler |
| Build notification system (email alerts for critical findings + approval requests) | Dev B | Yes — templates |
| Integration testing: full scan → analysis → finding → compliance → evidence chain | Both | Partially |

**Deliverables**: Complete onboarding flow, M365 connector, approval-based remediation, recurring scans, notifications.

### Sprint 6: Hardening, Runbooks, Beta Prep (Weeks 13-14)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Implement 6-layer prompt injection defense | Dev A | No — security-critical |
| Build LLM red-team harness (adversarial prompt injection test suite mapped to MITRE ATLAS) | Dev A | Partially |
| Write operational runbooks: onboarding, connector troubleshooting, data retention/deletion, collector management | Both | Yes — documentation |
| Write internal incident response runbook (aligned to NIST SP 800-61r3) | Dev A | Partially |
| Security audit: run own scanning tools against the platform | Dev A | No |
| UI polish, responsive design, error handling, loading states | Dev B | Yes — style fixes |
| API rate limiting per tenant, abuse prevention, cost budgets per tenant | Dev B | Partially |
| Load testing and performance optimization | Both | Partially |
| Implement SLO monitoring dashboards | Dev B | Yes — Grafana config |

**Deliverables**: Hardened platform with prompt injection defenses, operational runbooks, security self-audit complete, SLO dashboards, beta-ready.

### Sprints 7-8: Beta Program + Hybrid Collector (Weeks 15-18)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Onboard 20-30 closed beta users (Romanian SMEs + 2-3 EU companies) | Both | No |
| Weekly feedback calls, iterate on UX and AI analysis quality | Both | No |
| Build hybrid collector (Docker + systemd, syslog receiver, mTLS, spool buffer) | Dev B | Partially |
| Add OWASP ZAP MCP server for web application scanning | Dev A | Yes — follows pattern |
| Build comparison/trend views (security posture improvement over time) | Dev B | Yes — charts |
| Implement evidence vault chain verification UI | Dev B | Partially |
| Write beta user documentation and knowledge base | Both | Yes — documentation |

**Deliverables**: 20-30 active beta users providing feedback, hybrid collector v1, ZAP integration, trend views.

### Sprints 9-10: Payment, MSP Mode, Launch Prep (Weeks 19-22)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Integrate Stripe Billing with subscription tiers + Stripe Tax for EU VAT | Dev B | Partially |
| Implement usage metering (scans/month, assets under management) | Dev B | Partially |
| Build MSP multi-tenant dashboard with white-label branding | Dev B | Partially |
| Build MSP co-managed approval workflow (MSP proposes, customer approves) | Dev A | No — workflow design |
| Build settings pages (team management, API keys, billing, data retention) | Dev B | Yes — CRUD pages |
| Create marketing site with pricing page | Dev B | Yes — Framer/Next.js |
| Legal: Terms of Service, DPA, Privacy Policy, Security Addendum (with Romanian lawyer) | External | No |
| Professional liability (E&O) insurance procurement | External | No |

**Deliverables**: Payment integration, MSP white-label mode, marketing site, legal documents, insurance.

### Sprints 11-12: Launch and Stabilize (Weeks 23-24)

| Task | Owner | AI Agent? |
|------|-------|-----------|
| Open beta to 100+ users | Both | No |
| Launch on Product Hunt, BetaList, Hacker News | Both | No |
| Activate MSP partner outreach (5-10 Romanian MSPs) | Both | No |
| Monitor production stability, fix launch issues | Both | No |
| Run pricing experiments (per-user vs per-asset vs per-tenant) | Both | No |
| Begin content marketing cadence (2 posts/week) | Both | Yes — drafts |

**Deliverables**: Public launch, 100+ users, MSP partner pipeline, stable production system.

---

## 6. Budget Allocation (€20K)

| Category | Amount (€) | Notes |
|----------|-----------|-------|
| **Cloud infrastructure** (6 mo) | 600-700 | Hetzner ~€100-110/mo × 6 |
| **AI API costs** (6 mo) | 1,500-2,400 | €250-400/mo with optimization |
| **HashiCorp Vault** (self-hosted) | 0 | Open-source on k3s |
| **Domain + DNS** | 30 | .com domain + Cloudflare (free) |
| **SSL certificates** | 0 | Let's Encrypt via cert-manager |
| **Email service** (6 mo) | 0-60 | Resend free tier |
| **GitHub Team** (6 mo) | 72 | $4/user × 3 × 6 |
| **Legal** (ToS, DPA, Privacy Policy) | 2,000-3,000 | Romanian EU SaaS lawyer |
| **E&O insurance** | 2,000-3,000 | Professional liability, essential |
| **Marketing / landing page** | 500-1,000 | Framer/Vercel, content |
| **External pentest** (pre-launch) | 2,000 | Third-party validation |
| **Security tool licenses** | 0 | All open-source |
| **AI coding agent subscriptions** (6 mo) | 1,200-2,400 | Claude Pro/Team + Codex |
| **Sigstore/cosign** | 0 | Free, open-source |
| **SBOM tooling** (syft) | 0 | Free, open-source |
| **Contingency** (15-20%) | 2,000-3,000 | Unexpected costs buffer |
| **Total estimated** | **12,000-18,000** | |
| **Remaining buffer** | **2,000-8,000** | Extends to 8-10+ months |

**Monthly burn rate:**

| Phase | Monthly Burn | Cumulative |
|-------|-------------|-----------|
| Months 1-3 (development) | €350-500 | €1,050-1,500 |
| Months 4-6 (beta + legal + insurance) | €1,200-1,800 | €4,650-6,900 |
| Months 7-9 (launch, early revenue) | €800-1,200 | €7,050-10,500 |

**Break-even**: 15-25 paying customers at €249/mo average.

---

## 7. Pricing Tiers

| Tier | Price | Assets | Users | Scans | Features |
|------|-------|--------|-------|-------|----------|
| **Free** | €0/mo | 5 | 1 | Monthly | Basic scanning, limited AI insights |
| **Starter** | €99/mo | 25 | 3 | Weekly | Full vuln management, AI prioritization, basic NIS2 dashboard |
| **Professional** | €249/mo | 100 | 10 | Daily | + M365 integration, compliance reports, approval workflows, evidence vault |
| **Business** | €499/mo | 500 | Unlimited | Continuous | + Hybrid collector, STIX export, API access, custom integrations |
| **MSP** | €5-15/endpoint/mo | Custom | Multi-tenant | Configurable | White-label, co-managed approvals, volume discounts |

**Pricing experiments during pilot**: Test per-user vs per-endpoint vs per-tenant minimums. Test add-on pricing for extended retention and compliance exports. Evaluate willingness to pay for "assisted response" (human review) packaged separately.

---

## 8. Go-to-Market

### Weeks 1-4: Foundation
- **Waitlist landing page** (Framer): "Protect Your Business. Be NIS2 Compliant in Weeks."
- **"NIS2 Compliance Checklist for SMEs"** PDF as lead magnet
- LaunchList for viral referral mechanics (top 50 get lifetime 50% off)

### Weeks 5-12: Content and Authority
- 2 blog posts/week targeting NIS2 compliance keywords (Romanian + English)
- Topics: "NIS2 Compliance Deadline for Romanian SMEs," "How to Secure Your Business for Under €100/Month," "NIS2 vs ISO 27001 Overlap"
- LinkedIn as primary B2B channel + ECSO community + Romanian tech events

### Weeks 13-18: Beta + MSP Outreach
- 20-30 closed beta users (Romanian SMEs + EU companies)
- Free access + lifetime 50% discount for beta participants
- MSP outreach: Net BRINEL (Cluj), InCrys (Bucharest), Cyber Dacians (Cluj), Ambo (Cluj), Ropardo (Sibiu)
- MSP pitch: multi-tenant dashboard, 40-60% margin on resale, zero minimum commitment

### Weeks 19-24: Launch
- Product Hunt, BetaList, Hacker News launches
- AWS Marketplace listing preparation
- Structured "design partner programme" with 3-5 MSP partners managing 10-50 tenants each

### Pilot Success Metrics
- Activation: % tenants connected within 7 days
- Time-to-first-finding and time-to-first-remediation
- Reduction in high-risk posture gaps over 30 days
- Incident handling: median time from alert to approved action
- NPS from MSP technicians and SME owners
- Gross margin per tenant including LLM cost and support time

---

## 9. EU Funding Opportunities

| Program | Amount | Deadline | Fit |
|---------|--------|----------|-----|
| **Digital Europe Programme** — "Cybersecure tools relying on AI" + "Uptake of innovative cybersecurity solutions for SMEs" | €50M total call | March 31, 2026 | Direct fit |
| **EIC Accelerator Open** | Up to €2.5M grant + €1-10M equity | Every 2 months (2026) | Strong fit |
| **EIC Pre-Accelerator** (widening countries) | €300-500K | Rolling | Romania qualifies |
| **Start-Up Nation 2025** (Romania) | Up to €50K non-refundable | Active | Easy application |
| **Innovation Romania Program** | €106.7M total | Active | Good fit |
| **Romania R&D tax deduction** | 50% extra deduction on R&D expenses | Ongoing | Immediate benefit |

---

## 10. Risk Register

| Risk | L | I | Mitigation |
|------|---|---|-----------|
| Prompt injection causes unsafe tool execution | H | H | 6-layer defense, MITRE ATLAS red-teaming, architectural separation, HITL gates |
| Cross-tenant data leakage | M | H | RLS + per-tenant encryption keys + automated isolation tests + gateway enforcement |
| Excessive data retention / PII exposure | M | H | Data minimization pipeline, redaction before LLM, retention controls, provider ZDR tiers |
| Liability for missed vulnerabilities | M | H | E&O insurance, ToS disclaimers, EU Product Liability Directive awareness (Dec 2026) |
| AI model pricing changes | M | M | Model-agnostic abstraction, aggressive caching, fallback to open-source models (Llama/Mistral via vLLM) |
| AI model quality regression | M | M | Pin model versions, 50+ scenario eval suite, rollback capability |
| Supply chain compromise | M | H | SBOM, cosign signing, SLSA provenance, SCA, dependency monitoring |
| Connector fragility (API changes) | H | M | Connector abstraction layer, retries/backoff, versioning, test harnesses |
| LLM cost blow-up | M | M | Model tiering, per-tenant budgets, async batch jobs, caching |
| Competitive response from incumbents | M | M | Speed to market, NIS2 specialization, MSP channel lock-in, local Romanian relationships |
| EU AI Act classification risk | L | H | Proactive documentation, ISO 42001 tracking, transparency requirements, monitor ENISA guidance |
| Team burnout (2 devs, 24 weeks) | M | H | AI coding agents reduce boilerplate 40-60%, ruthless scope discipline, modular MCP architecture |
| Inadequate IR for own service | M | H | Pre-written runbooks, IR drills, on-call schedule, NIST SP 800-61r3 alignment |

---

## 11. Key Repositories and Frameworks

| Repo | Purpose |
|------|---------|
| `anthropics/claude-agent-sdk-python` | Core agent loop, subagents, MCP integration |
| `modelcontextprotocol/python-sdk` (21.9K ★) | FastMCP framework for building tool servers |
| `FuzzingLabs/mcp-security-hub` | Pre-built MCP servers for Nmap, Nuclei, SQLMap, YARA |
| `ramkansal/pentestMCP` | 20+ pentest tools as MCP tools |
| `modelcontextprotocol/servers` (79.7K ★) | Reference MCP implementations |
| `jgamblin/EPSS-MCP` | CVE + EPSS MCP server |
| `DefectDojo/django-DefectDojo` | Reference vuln management (150+ parsers, data model) |
| `projectdiscovery/nuclei-templates` | 9,000+ vulnerability detection templates |
| `msoedov/agentic_security` | Vulnerability scanner for AI agent workflows |
| `ocsf/ocsf-schema` | Official OCSF schema definitions |
| `sigstore/cosign` | Container image signing |
| `anchore/syft` | SBOM generation (CycloneDX, SPDX) |
| `slsa-framework/slsa` | Supply chain provenance levels |
| `raphabot/awesome-cybersecurity-agentic-ai` | Curated resource list |

---

## 12. Operational Runbooks (Required Before Beta)

The following runbooks must be written during Sprint 6 and reviewed before any beta user is onboarded:

1. **Onboarding runbook**: Steps for identity connector consent, scope validation, least privilege verification, troubleshooting API rate limits and permission failures
2. **Collector runbook**: Install method (Docker/systemd), network ports, firewall allowlist, certificate provisioning, offline buffer management, safe upgrades and rollback
3. **Data retention and deletion runbook**: Tenant-configured retention policies, deletion workflows, evidence of deletion, ZDR mode documentation
4. **Incident response runbook** (for your own service): Aligned to NIST SP 800-61r3 — preparation, detection/analysis, containment/eradication/recovery, post-incident review, pre-written customer notification templates
5. **Connector troubleshooting runbook**: API changes, rate limit handling, degradation procedures
6. **Security incident runbook**: What to do if the platform itself is compromised — escalation matrix, communication templates, evidence preservation

---

## Immediate Next Steps (Week 1)

1. **Provision Hetzner cluster** before April 1 price increase
2. **Initialize FastAPI + Next.js monorepo** with Claude Code scaffold
3. **Fork mcp-security-hub** and begin customizing for OCSF output
4. **Design OCSF field mappings** for Nuclei, Nmap, Trivy output
5. **Launch waitlist landing page** (can run in parallel with development)
6. **Apply for Start-Up Nation grant** (€50K, straightforward application)
7. **Begin Digital Europe Programme application** (March 31, 2026 deadline — tight but achievable if started immediately)
