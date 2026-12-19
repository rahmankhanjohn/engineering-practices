# Engineering Practices Handbook

**Personal engineering handbook for Rahman Khan — building sovereign cloud infrastructure at Pico Public Cloud.**

This handbook codifies the practices, principles, and standards I use daily. It's a living document — updated as I learn.

---

## Table of Contents

1. [Core Principles](#core-principles)
2. [RFC Process](#rfc-process)
3. [Incident Response](#incident-response)
4. [Release Train](#release-train)
5. [Security Review](#security-review)
6. [PQC Readiness](#pqc-readiness)
7. [Observability Standards](#observability-standards)
7. [Code Review Standards](#code-review-standards)
8. [Documentation Standards](#documentation-standards)
9. [Tooling Standards](#tooling-standards)
10. [Decision Log](#decision-log)

---

## Core Principles

### 1. Boring Technology, Exciting Outcomes
Choose proven, boring technology. Let the outcomes be exciting. Novelty is a cost, not a feature.

### 2. Explicit Over Implicit
Configuration over convention. Explicit dependencies. No magic. If you can't explain it in a diagram, you don't understand it.

### 3. Operability First
Every system must answer: How do I know it's healthy? How do I debug it at 3 AM? How do I roll back?

### 4. Security by Default
Security is not a feature. It's the baseline. PQC readiness, SLSA, cosign, least privilege — these are defaults.

### 5. Data-Driven Decisions
Instrument everything. Measure before you optimize. No "I think" — only "the data shows."

### 6. Blameless Culture
Incidents are system failures, not human failures. Postmortems are for learning, not blame.

### 7. Personal Brand = Professional Leverage
Everything I write, build, and share compounds. Public by default. Private by exception.

---

## RFC Process

### When to Write an RFC
- New service or major component
- Significant architecture change
- New dependency (especially external services)
- Security-relevant changes
- Cross-team impact

### RFC Template
```markdown
# RFC: [Title]

## Context
Why are we doing this? What problem does it solve?

## Proposal
What exactly are we building/changing?

## Alternatives Considered
- Option A: [pros/cons]
- Option B: [pros/cons]

## Impact
- Security: [impact]
- Performance: [impact]
- Operations: [impact]
- Cost: [impact]
- Timeline: [estimate]

## Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|

## Rollback Plan
How do we revert if this goes wrong?

## Success Metrics
How do we know this worked?

## Decision
[ ] Approved | [ ] Rejected | [ ] Deferred
Decision by: [Name] | Date: [Date]
```

### Process
1. **Draft** → Create RFC in `docs/rfc/NNN-title.md`
2. **Review** → 5 business days for comments
3. **Iterate** → Address feedback, update RFC
4. **Decide** → Approver makes final call
5. **Implement** → Reference RFC in PRs
6. **Retire** → Mark RFC as implemented/superseded

---

## Incident Response

### Severity Levels
| Level | Definition | Response Time | Escalation |
|-------|------------|---------------|------------|
| SEV-1 | Customer-facing outage, data loss, security breach | Immediate | Page on-call + management |
| SEV-2 | Degraded performance, partial outage | 15 min | Page on-call |
| SEV-3 | Minor issue, workaround exists | 1 hour | Assign to team |
| SEV-4 | Low priority, cosmetic | Next sprint | Track in backlog |

### Incident Flow
1. **Detect** → Alert fires / customer reports
2. **Acknowledge** → On-call acknowledges within SLA
3. **Triage** → Determine severity, impact, scope
4. **Mitigate** → Apply workaround, stop bleeding
4. **Resolve** → Fix root cause, verify recovery
5. **Postmortem** → Within 5 business days

### Postmortem Template
```markdown
# Postmortem: [Incident ID]

## Summary
What happened, in 2-3 sentences.

## Timeline
- HH:MM: Alert fired
- HH:MM: Acknowledged
- HH:MM: Root cause identified
- HH:MM: Mitigation applied
- HH:MM: Resolved

## Root Cause
What actually failed, and why.

## Impact
- Users affected: [number]
- Duration: [time]
- Revenue impact: [if applicable]

## What Went Well
- Detection worked
- Runbook was accurate
- Team communicated well

## What Didn't Go Well
- Alert was noisy
- Runbook outdated
- Communication fragmented

## Action Items
| Action | Owner | Due Date | Status |
|--------|-------|----------|--------|

## Blameless Statement
This incident was caused by [systemic issue], not [person]. We are fixing the system.
```

---

## Release Train

### Cadence
- **Main branch**: Continuous deployment (every merge)
- **Release tags**: Weekly (every Monday)
- **Major versions**: Quarterly (semantic versioning)

### Release Checklist
```markdown
# Release vX.Y.Z Checklist

## Pre-Release
- [ ] All CI passing
- [ ] Security scan clean
- [ ] Dependency scan clean
- [ ] CHANGELOG updated
- [ ] Release notes drafted

## Release
- [ ] Tag created: vX.Y.Z
- [ ] GitHub Release published
- [ ] Artifacts signed (cosign)
- [ ] SBOM generated (SPDX)
- [ ] Container images pushed

## Post-Release
- [ ] Deploy to staging
- [ ] Smoke tests pass
- [ ] Deploy to production
- [ ] Health checks pass
- [ ] Monitoring verified
- [ ] Stakeholders notified

## Rollback Plan
- [ ] Previous version tagged
- [ ] Rollback procedure tested
- [ ] Rollback decision criteria defined
```

### Branching Strategy
- `main` → Production (protected, CI required)
- `feature/*` → Feature branches (short-lived)
- `hotfix/*` → Emergency fixes (fast-track)
- `release/vX.Y` → Release preparation (rare)

---

## Security Review

### Every PR Must Pass
- [ ] Dependency scan (GitHub Dependabot / Trivy)
- [ ] SAST scan (CodeQL / Semgrep)
- [ ] Secret scan (GitLeaks / TruffleHog)
- [ ] License compliance (FOSSA / ClearlyDefined)
- [ ] SBOM generated (Syft → SPDX)

### Security Review Required For
- New external dependencies
- Authentication/authorization changes
- Crypto implementation changes
- Data handling changes
- Network boundary changes
- PQC-related changes

### Threat Modeling
For new services, complete:
1. **Data Flow Diagram** → Where does data flow?
2. **Trust Boundaries** → Where are trust boundaries crossed?
3. **Threats** → STRIDE analysis
4. **Mitigations** → Controls for each threat
5. **Residual Risk** → Accepted risks documented

---

## PQC Readiness

### Standards (Non-Negotiable)
| Component | Standard | Status |
|-----------|----------|--------|
| TLS | X25519MLKEM768 hybrid | ✅ Required |
| Key Exchange | ML-KEM-768 | ✅ Required |
| Signatures | ML-DSA-65 | ✅ Required |
| Hash-based | SLH-DSA | 🟡 When standardized |
| TLS Version | TLS 1.3 only | ✅ Required |
| Go Version | 1.22+ | ✅ Required |

### Implementation Checklist
- [ ] Cloudflare PQC-hybrid enabled on all zones
- [ ] Go 1.22+ on all services
- [ ] Cloud provider PQC-hybrid TLS enabled (AWS, GCP, Azure, Cloudflare)
- [ ] HSM vendor roadmap confirmed
- [ ] cosign keyless + PQC cert chain
- [ ] SLSA Level 2 builders
- [ ] DNSSEC PQC lab testing started
- [ ] Monitoring dashboards for PQC metrics

---

## Observability Standards

### Four Golden Signals (Required)
| Signal | Metric | Alert Threshold |
|--------|--------|-----------------|
| Latency | p50, p95, p99 | p99 > SLO |
| Traffic | RPS, QPS | > 2x baseline |
| Errors | 5xx rate, error rate | > 1% |
| Saturation | CPU, memory, disk, network | > 80% |

### Required Dashboards
- [ ] Service Overview (4 golden signals)
- [ ] Dependency Health (upstream/downstream)
- [ ] Business Metrics (domain-specific)
- [ ] PQC Metrics (negotiation rate, fallback rate)
- [ ] Cost per Request (FinOps)

### Logging Standards
- **Structured JSON** only
- **Fields**: timestamp, level, service, trace_id, span_id, message, context
- **No PII** in logs
- **Sampling**: 100% errors, 10% info, 1% debug

### Tracing
- **OpenTelemetry** native
- **Trace context** propagated everywhere
- **Sampling**: 100% errors, 10% success, 100% PQC negotiations

---

## Code Review Standards

### Reviewer Checklist
- [ ] **Correctness**: Does it solve the problem?
- [ ] **Security**: No vulnerabilities introduced?
- [ ] **Observability**: Logs, metrics, traces added?
- [ ] **Tests**: Unit + integration coverage?
- [ ] **Documentation**: README, comments, CHANGELOG updated?
- [ ] **Security**: Dependencies scanned, secrets scanned?
- [ ] **Performance**: No regressions?
- [ ] **Rollback**: Can this be reverted safely?

### Author Responsibilities
- Small PRs (< 400 lines ideal)
- Self-review before requesting review
- Clear description: what, why, how
- Link to RFC/issue
- Test plan included

### SLA
- **First review**: 4 business hours
- **Approval**: 1 business day
- **Merge**: Within 1 hour of approval

---

## Documentation Standards

### Required for Every Repo
- `README.md` → What, why, how to run, how to test
- `ARCHITECTURE.md` → System diagram, data flow, decisions
- `CONTRIBUTING.md` → How to contribute, PR process, standards
- `SECURITY.md` → Vulnerability disclosure, supported versions
- `CHANGELOG.md` → Keep a changelog (keepachangelog.com)
- `SECURITY.md` → Vulnerability reporting, supported versions

### Documentation Principles
- **Diagrams as code** (Mermaid in Markdown)
- **Living documents** → Updated with code
- **Decision records** → ADRs in `docs/adr/`
- **Runbooks** → For every operational procedure

---

## Tooling Standards

### Languages
| Domain | Language | Version |
|--------|----------|---------|
| Backend services | Go | 1.22+ |
| CLI tools | Python 3.11+ / Go | Latest |
| Infrastructure | Terraform + Go | Latest |
| Scripts | Python 3.11+ | Latest |

### CI/CD (GitHub Actions)
```yaml
# Required for all repos
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.22' }
      - run: go test ./... -race -coverprofile=coverage.out
      - uses: actions/upload-artifact@v4
        with: { name: coverage, path: coverage.out }
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aquasecurity/trivy-action@master
      - uses: github/codeql-action/init@v3
      - uses: github/codeql-action/analyze@v3
      - uses: trufflesecurity/trufflehog@main
  build:
    needs: [test, security]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: sigstore/cosign-installer@v3
      - run: goreleaser release --clean
      - run: cosign sign --yes ghcr.io/org/repo:${{ github.sha }}
```

### Supply Chain (SLSA Level 2)
- [ ] Provenance generation (SLSA v1.0)
- [ ] cosign keyless signing
- [ ] SBOM (SPDX) on every release
- [ ] Reproducible builds
- [ ] Pin all dependencies (Go modules, Python requirements)

---

## Decision Log

| Date | Decision | Context | Alternatives | Outcome |
|------|----------|---------|--------------|---------|
| 2026-12 | Personal repos only (no picopublic org) | Simplify ownership, personal brand | picopublic org | Personal repos only |
| 2026-12 | Article 39 = PQC Deadline | Urgent, topical | Article 40 epoch | PQC at 39 |
| 2026-12 | 16 public repos standard | Quality baseline | Ad-hoc | Week 1 sprint |
| 2026-12 | PQC at Article 39 | Urgent, NSA deadline | Article 43 | PQC at 39 |

---

## Quick Reference

### Daily Checklist
- [ ] Check overnight alerts
- [ ] Review PRs (author + reviewer)
- [ ] Check CI/CD health
- [ ] Update decision log if needed
- [ ] Write/ship content

### Weekly Checklist
- [ ] Review incident postmortems
- [ ] Update decision log
- [ ] Review dependencies (Dependabot)
- [ ] Write/publish article
- [ ] Update decision log
- [ ] Review repo health (16 repos)

### Monthly Checklist
- [ ] Review incident trends
- [ ] Update decision log
- [ ] PQC readiness check
- [ ] Review speaking CFPs
- [ ] Immigration counsel sync

---

*Last Updated: December 19, 2026*  
*Owner: Rahman Khan | Products and Solutions at Pico Public Cloud*  
*Repo: `github.com/rahmankhanjohn/engineering-practices`*