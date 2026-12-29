---
name: four-noble-truths
description: Analyze incidents and recurring team or process problems with The Four Noble Truths (อริยสัจ 4), covering impact, root cause, recovery criteria, and prevention. Use when a production incident or outage is happening or has just happened, when writing a blameless post-mortem or incident RCA, when a workflow problem keeps recurring, or when the user asks for อริยสัจ 4 or The Four Noble Truths. When installed, prefer causal-bug-analysis for tracing a defect in code and yoniso-problem-solving for performance tuning or technology choices.
---

# Four Noble Truths

A structured problem-solving and root-cause analysis framework based on The Four Noble Truths (อริยสัจ 4) and their four operational duties (กิจในอริยสัจ 4). It prevents premature solutioning by separating observable symptoms, verified root causes, measurable success criteria, and durable preventative actions.

## When to Use

- Responding to or investigating production incidents and outages
- Conducting incident Root Cause Analysis (RCA) or writing a Blameless Post-mortem
- Diagnosing team, process, or workflow problems that keep recurring
- Any request to analyze a problem and propose actionable solutions using อริยสัจ 4 or The Four Noble Truths

## Core Principles

- **Contain active incidents first:** While users are being affected, capture the evidence that containment would destroy (logs, metrics, process state), then propose the safest reversible mitigation from Step 4 and get approval before touching production. Lead the response with it, label it as mitigation, and continue through the four duties for the permanent fix.
- **Follow the four duties in order:** Do not propose permanent fixes (Magga) before defining the problem (Dukkha), isolating the cause (Samudaya), and setting measurable success criteria (Nirodha). Jumping straight to solutions hides root causes and leads to recurring incidents.
- **Stay blameless:** Focus strictly on systems, code, design, data, and processes rather than blaming individuals. Fixing the system prevents recurrence even when humans make mistakes.
- **Separate facts from assumptions:** Ground every claim in logs, metrics, traces, reproduction steps, or direct observations. Label any unverified hypothesis clearly so the user knows what still needs confirmation.
- **Match depth to severity:** For everyday bugs or quick troubleshooting, deliver a concise 4-section analysis in chat. For major incidents or formal reviews, use the full template in `references/postmortem-rca-template.md`.

## Steps

### 1. Dukkha (ทุกข์) - Parinna: Define and Scope the Problem

Understand the observable problem completely before guessing why it happened.

- State the exact symptoms and how the issue was detected.
- Quantify scope and impact across users, system metrics (error rate, latency, downtime), and business or data integrity.
- Gather concrete evidence: error messages, stack traces, logs, metrics, timelines, and minimal steps to reproduce.
- If critical facts are missing (such as environment, exact symptoms, or reproduction steps), ask targeted clarifying questions before declaring a root cause.

### 2. Samudaya (สมุทัย) - Pahana: Isolate the Root Cause to Eliminate

Trace from symptoms down to the causal mechanism that, once removed, stops the problem from recurring.

- Separate the **Trigger** (the event that sparked the failure, such as a deployment or traffic spike) from the **Root Cause** (the underlying flaw that allowed the trigger to cause damage).
- Apply causal chaining (such as 5 Whys) backed by evidence to verify that the cause logically produces the exact symptoms in Step 1.
- Inspect three dimensions so systemic causes are not missed: **Technical / Code** (logic bugs, race conditions, N+1 queries, memory leaks, misconfigurations), **Architecture / Design** (tight coupling, missing timeouts or circuit breakers, single points of failure), and **Process / Tooling** (missing tests, monitoring blind spots, unsafe deployment steps).
- Label each candidate cause as **Verified** (backed by evidence) or **Hypothesis** (requires diagnostic check, and specify the exact check or command to verify it).

### 3. Nirodha (นิโรธ) - Sacchikiriya: Define Measurable Target State

Make the desired resolved state concrete and testable so everyone agrees on what "done" means.

- Define quantitative Acceptance Criteria comparing broken metrics against target thresholds (for example, error rate below 0.1%, P95 latency under 400 ms, or zero data loss).
- Specify non-regression constraints and operational boundaries (such as zero downtime, backward compatibility, or resource limits).
- State the exact verification method (automated tests, load test, canary observation window, or data reconciliation query) that proves the target state is met.

### 4. Magga (มรรค) - Bhavana: Propose Action Plan and Guardrails

Design a disciplined path that eliminates Samudaya and sustains Nirodha over time.

- **Immediate Mitigation (Stop the bleeding):** Provide safe short-term containment (rollback, feature flag, rate limit, scaling) if users are actively impacted. Distinguish this clearly from a permanent fix.
- **Permanent Remediation (Eliminate Samudaya):** Specify the concrete code, query, config, or architectural changes mapped directly to each root cause, along with a rollout and rollback plan.
- **Preventative Guardrails (Prevent recurrence):** Recommend regression tests, static checks, alerts, or runbook updates so the same class of failure is caught earlier next time.
- Prioritize actions clearly (P0 immediate fix, P1 testing and observability, P2 process and documentation improvements).

## Output Format

Respond in the user's language using this default structure:

1. **Dukkha (ทุกข์ - Problem & Scope):** Observable symptoms, impact, evidence, and any missing facts.
2. **Samudaya (สมุทัย - Root Cause Analysis):** Trigger vs. Root Cause, causal chain, contributing factors, and status (Verified vs. Hypothesis).
3. **Nirodha (นิโรธ - Target State & Success Criteria):** Measurable targets, non-regression constraints, and verification method.
4. **Magga (มรรค - Action Plan & Prevention):** Immediate mitigation (if needed), permanent fix, preventative guardrails, and rollout/rollback plan.

When the user asks for a formal Incident Post-mortem or RCA document, read `references/postmortem-rca-template.md` and work through all sections consistently with this workflow. Fill a field only from evidence or what the user provided. Otherwise write "Unknown" (ไม่ทราบ) with who or what could answer it, or "N/A" when the field does not apply.

## Gotchas

- **Symptom fixing as Magga:** Restarting a crashed service or adding RAM without fixing a memory leak is mitigation, not a permanent fix. Always separate containment from root-cause removal.
- **Confusing Trigger with Samudaya:** Stopping at "the outage happened because we deployed v2.4" identifies only the trigger. Dig into why the defect passed review/CI and why the rollout lacked safeguards.
- **Skipping Nirodha:** Proposing fixes without measurable verification criteria leads to unverified patches and regressions. Always define how to prove the issue is resolved.
- **Presenting guesses as facts:** When logs or code are unavailable, mark hypotheses explicitly and provide the diagnostic steps needed to confirm them.
- **Blaming individuals:** Avoid conclusions like "developer forgot to add an index." Reframe into systemic gaps like "migration review and CI lacked automated query-plan checks."
