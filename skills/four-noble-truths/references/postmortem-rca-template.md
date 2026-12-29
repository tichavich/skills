# Incident Post-mortem & Root Cause Analysis Template (The Four Noble Truths)

**Blameless Post-mortem Principle:** Focus on systems, code, architecture, data, and processes rather than blaming individuals. The goal is to learn and eliminate systemic causes so the failure cannot recur.

**Missing information:** Bracketed text is a placeholder or example, never a value to keep. Write "Unknown" with who or what could answer it, or "N/A" when a field does not apply.

## Incident Metadata

| Field | Details |
| :--- | :--- |
| Incident ID | [e.g., INC-2026-001] |
| Incident Title | [Short title describing the main symptom] |
| Severity | [SEV-1 Critical / SEV-2 High / SEV-3 Medium / SEV-4 Low] |
| Start - End Time | [DD/MM/YYYY HH:MM - HH:MM (Timezone)] |
| Total Duration | [e.g., 45 mins (TTD: Xm / TTM: Ym / TTR: Zm)] |
| Affected Systems / Services | [e.g., Checkout API, Payment Service, Primary DB] |
| Incident Commander | [Name / Role] |
| Author | [Name] |
| Reviewers | [Names / Teams] |
| Status | [Draft / In Review / Approved] |

---

## 1. Dukkha (ทุกข์) - Parinna: Define the Problem & Scope

*Focus strictly on observable facts and measurable impact. Do not guess causes or propose fixes here.*

### 1.1 Problem Statement

- **What happened:** [Concise factual description of the symptom]
- **How it was detected:** [Monitoring alert / Customer report / Internal discovery]

### 1.2 Scope & Impact

| Impact Dimension | Details | Measured Metrics |
| :--- | :--- | :--- |
| User Impact | [Affected user segment, platform, or region] | [Affected user count or %] |
| System & Performance Impact | [Error rate, latency, downtime, queue backlog] | [e.g., 504 rate 18%, P95 > 30s] |
| Business & Data Impact | [Lost transactions, SLA breach, data integrity status] | [Estimated impact or "Zero data loss"] |

### 1.3 Evidence & Reproduction

- **Dashboards / Logs / Traces:** [Links to APM, Grafana, Kibana, Sentry]
- **Key Error Messages / Stack Traces:**

```text
[Paste primary error message or stack trace]
```

- **Steps to Reproduce:**

1. [Step 1]
2. [Step 2]
3. [Observed result vs. expected result]

### 1.4 Incident Timeline

| Time | Event | Actor / System | Evidence / Link |
| :--- | :--- | :--- | :--- |
| [HH:MM] | [First anomaly or alert fired] | [Monitoring] | [Alert link] |
| [HH:MM] | [On-call acknowledged and began triage] | [Engineer] | [Incident channel] |
| [HH:MM] | [Immediate mitigation applied] | [Engineer] | [PR / Command] |
| [HH:MM] | [Service recovered and verified] | [Incident Commander] | [Metrics graph] |

---

## 2. Samudaya (สมุทัย) - Pahana: Root Cause Analysis

*Separate the Trigger from the Root Cause. Support every claim with evidence or mark unverified items as Hypothesis.*

### 2.1 Trigger vs. Root Cause

- **Trigger:** [Immediate event that sparked the incident, e.g., deployment v2.4.0 or traffic spike]
- **Root Cause:** [Underlying defect that, once eliminated, prevents recurrence even under the same trigger]
- **Verification Status:** [Verified / Hypothesis + diagnostic steps required]

### 2.2 Causal Chain (5 Whys)

*Use as many steps as the evidence supports. Stop, and mark the next step Hypothesis, where the evidence ends.*

1. **Why 1:** [Why did the symptom in Section 1 occur?]
2. **Why 2:** [Why did #1 occur?]
3. **Why 3:** [Why did #2 occur?]
4. **Why 4:** [Why did #3 occur?]
5. **Why 5:** [What structural, architectural, or process gap allowed this?]

### 2.3 Contributing Factors (3 Dimensions)

| Dimension | Factor Identified | Supporting Evidence |
| :--- | :--- | :--- |
| Technical / Code | [e.g., N+1 query, race condition, memory leak, bad config] | [File / Commit / Profiler] |
| Architecture / Design | [e.g., Missing circuit breaker, single point of failure, tight coupling] | [Architecture diagram / Spec] |
| Process / Tooling | [e.g., Missing load test, slow alert threshold, review gap] | [CI/CD log / Runbook] |

---

## 3. Nirodha (นิโรธ) - Sacchikiriya: Target State & Success Criteria

*Define concrete, testable conditions that prove the problem is genuinely resolved.*

### 3.1 Measurable Acceptance Criteria

| Metric / Criterion | Value During Incident | Target State (Nirodha) | Verification Method |
| :--- | :--- | :--- | :--- |
| [e.g., Error Rate] | [18%] | [< 0.1%] | [24h post-deploy monitoring] |
| [e.g., P95 Latency] | [30,000 ms] | [< 400 ms] | [Staging load test] |
| [e.g., Data Integrity] | [X inconsistent records] | [100% reconciled] | [Data reconciliation script] |

### 3.2 Constraints & Non-regression

- **Non-regression Requirements:** [e.g., Zero-downtime migration, API backward compatibility]
- **Operational Constraints:** [Timeframe, resource limits, or maintenance windows]

---

## 4. Magga (มรรค) - Bhavana: Action Plan & Prevention

*Separate short-term containment from permanent fixes and preventative guardrails.*

### 4.1 Immediate Mitigation (Already Applied)

- [Actions taken to stop user impact immediately, e.g., rollback, feature flag off, scale-out]

### 4.2 Permanent Remediation & Guardrails (Action Items)

| Category | Action Item | Links to Samudaya / Guardrail | Priority | Owner | Due Date / Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Permanent Fix | [e.g., Replace N+1 query and add composite index] | [Eliminates root cause] | P0 | [@owner] | [DD/MM/YYYY - In Progress] |
| Testing | [e.g., Add regression test and CI load benchmark] | [Prevents recurrence] | P1 | [@owner] | [DD/MM/YYYY - Open] |
| Observability | [e.g., Alert when DB connection pool > 70%] | [Faster detection] | P1 | [@owner] | [DD/MM/YYYY - Open] |
| Process / Runbook | [e.g., Update runbook and DB migration review checklist] | [Strengthens team practice] | P2 | [@owner] | [DD/MM/YYYY - Open] |

### 4.3 Deployment & Rollback Plan

- **Rollout Strategy:** [e.g., Canary 10% -> 50% -> 100% or Blue-Green deployment]
- **Rollback Trigger & Steps:** [Exact metrics that trigger rollback and step-by-step rollback procedure]

---

## 5. Lessons Learned & Sign-off

- **What Went Well:** [Practices, alerts, or collaboration that worked effectively]
- **What Could Be Improved:** [Gaps in tooling, documentation, or triage speed]
- **Where We Got Lucky:** [Favorable circumstances that should not be relied on next time]

### Review & Sign-off

| Role | Name | Review Date | Notes |
| :--- | :--- | :--- | :--- |
| Incident Commander | [Name] | [DD/MM/YYYY] | [Approved / Comments] |
| Tech Lead / Engineering Manager | [Name] | [DD/MM/YYYY] | [Approved / Comments] |
| QA / SRE Representative | [Name] | [DD/MM/YYYY] | [Approved / Comments] |
