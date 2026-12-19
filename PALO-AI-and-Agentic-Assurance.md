# PALO-AI and Agentic Assurance

PALO-AI is the independently versioned technical developer preview within the PALO umbrella. The current public baseline is PALO-AI 2.7.0.

## Try the browser examples

Compare Direct execution, Verified outcome and Mismatch held in the same synthetic case. [Why PALO-AI](https://paloframework.org/PALO_AIWhy.html#comparison)

Use the PALO-AM simulator to choose an action scope and autonomy level, see the suggested governance tier, save the case in the browser and export JSON or Markdown. [Agentic Governance Modality](https://paloframework.org/PALO_AgenticGovernance.html#simulator)

Follow the control path from the proposal to the observed effect. The Copilot Pilot provides a bounded synthetic case with a machine-readable record and a historical film with English captions. [PALO-AI Governance](https://paloframework.org/PALO_AIGovernance.html#control-path) · [Copilot Pilot evidence](https://paloframework.org/PALO_CopilotPilot.html#evidence)

Use the read-only Reader guide to copy the IBM Bob configuration, inspect the examples and download the walkthrough. [PALO Reader in IBM Bob](https://paloframework.org/PALO_IBMBob.html#setup)

See how Knowledge, Context and Procedure connect evidence to the next authorized action. [Context Engineering](https://paloframework.org/PALO_ContextEngineering.html#model)

See the mobile results and the status of the next illustrated pages. [19 December website release](https://github.com/sev7enITA/PALOframework/wiki/Release-Verification#illustrated-website-release-on-19-december-2026)

## Full-cycle workflow

```text
Action Claim + Authority Context + Effect Contract
          + current Data Fitness / Disclosure digests
                         |
                         v
Fail-closed policy evaluation
                         |
              allow / deny / approval
                         |
                         v
Digest-bound approval + one-time capability
                         |
                         v
Trusted executor + signed receipt
          + signed disclosure receipt
                         |
                         v
Authoritative post-state verification
                         |
        verified / mismatch / inconclusive
                         |
                         v
Case File evidence + incident hold when required
```

## Core assurance concepts

### Action Claim

An immutable description of the requested action, arguments, resource, authority, scope, and expected effect. Material changes require a new claim rather than mutation behind an existing approval.

### Effect Contract

A machine-readable declaration of the intended business effect and the authoritative state that must be read after execution.

### One-time capability

A short-lived, action-bound authorization that permits only the approved execution path and reduces replay risk.

### Trusted receipt

Evidence produced by the governed executor and correlated to the exact claim, decision, capability, and execution.

### Authoritative outcome verification

An independent read of business state. Tool success messages and policy verdicts are not treated as sufficient proof that the requested effect occurred.

## Data assurance in PALO-AI 2.7

Action Claim 1.4 binds agent authority and the requested data operation to current, purpose-bound assurance records before policy evaluation and one-time capability issuance.

The reference implementation includes:

- payload-minimized external context evidence with source-payload digests;
- deterministic Data Fitness Decisions tied to purpose, policy version, freshness, quality, classification, lineage, and access claims;
- signed Data Disclosure Contracts covering rows, fields, sensitive categories, redaction, provider, model, endpoint, region, retention, export, and output schema;
- signed Disclosure Receipts correlated with the Execution Receipt;
- AI system, agent, tenant, policy, and evidence registry records;
- continuous-assurance signals that invalidate prior fitness decisions and revoke matching unused capabilities;
- held incidents for row, field, provider, region, replay, or post-effect disclosure mismatches;
- digest-only persistent execution state for Action Claim 1.4 executor results rather than retained row payloads.

The Context Bridge normalizes claims from supported catalog or observability sources. It does not make the source system authoritative, and the in-process connector is not independently attested.

## Possible outcomes

| Outcome | Meaning | Typical response |
|---|---|---|
| `verified` | Observed state matches the Effect Contract | Close the action with linked evidence |
| `mismatch` | Execution was allowed, but observed state is wrong or partial | Open an assurance incident and hold the resource |
| `inconclusive` | Authoritative verification could not establish the result | Escalate for review and preserve uncertainty |

## Developer-preview boundary

PALO-AI is published for isolated technical evaluation. It is not a production authorization service, certification, or independently assessed security boundary. Production adoption requires a threat model and organization-owned controls for identity, access, key custody, tenant isolation, monitoring, durability, recovery, retention, and independent assurance.

The August baseline contains 40 capabilities: 5 implemented, 28 prototype, 7 specified, and 0 production-ready. The current matrix adds six prototype rows explicitly labelled as a separate unreleased swarm snapshot; these do not expand the published runtime. The bundled SQLite, process-held keys, single-instance tasks, reference connectors, and same-host evidence boundary are explicit production gaps.

- [Why PALO-AI](https://paloframework.org/PALO_AIWhy.html)
- [PALO-AI Quickstarts](https://paloframework.org/PALO_AIQuickstarts.html)
- [Capability Matrix](https://paloframework.org/PALO_AgenticCapabilityMatrix.html)
- [Production Readiness](https://paloframework.org/PALO_AIProductionReadiness.html)
- [Data Assurance Control Plane](https://github.com/sev7enITA/PALOframework/blob/main/docs/palo-data-assurance-control-plane.md)
- [Release verification record](Release-Verification)
