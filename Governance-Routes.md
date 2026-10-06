# Governance Routes

PALO exposes three connected entry routes based on the governance problem to solve.

## 1. PALO Framework — govern the AI lifecycle

Use the complete framework when the primary need is organizational AI governance across ideation, assessment, development, deployment, monitoring, incident response, and decommissioning.

Typical outputs include risk classification, FRIA preparation, control plans, evidence artifacts, KPI/KRI sets, review gates, and accountable lifecycle records.

## 2. PALO-AM — govern agentic systems

PALO-AM is the agentic governance modality inside the PALO Framework. It focuses on systems that observe, decide, plan, delegate, call tools, or act with varying autonomy.

It adds explicit treatment of:

- agent and operator identity;
- delegated authority and scope;
- autonomy and action-space boundaries;
- human approval and meaningful oversight;
- agentic risk and control mapping;
- decision, execution, and outcome evidence.

## 3. PALO-AI — enforce and verify agent actions

PALO-AI is the technical control-plane developer preview. It operationalizes selected PALO-AM controls through versioned contracts and reference runtime patterns.

Its full-cycle assurance path includes:

1. immutable Action Claim, including the Action Claim 1.4 data-assurance profile where applicable;
2. authority context, tenant binding, Effect Contract, and current evidence digests;
3. purpose-bound Data Fitness Decision and signed Data Disclosure Contract for governed data use;
4. fail-closed policy evaluation;
5. digest-bound human approval where required;
6. one-time execution capability;
7. trusted executor and disclosure receipts;
8. authoritative post-state and disclosure verification;
9. verified, mismatch, or inconclusive outcome;
10. Case File evidence, continuous invalidation, and incident hold.

## Relationship among the routes

| Layer | Scope | Primary audience | Status |
|---|---|---|---|
| PALO Framework | Complete AI lifecycle governance | Executives, governance, risk, legal, product, audit | Public framework and tools |
| PALO-AM | Agentic governance methodology | Governance architects, assurance teams, system owners | Public modality |
| PALO-AI | Technical enforcement and outcome-assurance patterns | Developers, platform engineers, security engineers | Developer preview |

PALO-AI does not replace the complete framework, and PALO-AM is not a competing product. Both are governed extensions within the PALO umbrella.

The August PALO-AI 2.7 baseline tracks 40 capabilities. The current matrix additionally displays six prototype rows from the separate unreleased swarm snapshot. None is classified as production-ready; the bundled runtime remains denied by its strict production profile. See the [dated evidence assessment](https://github.com/sev7enITA/PALOframework/blob/main/docs/palo-status-2026-09-17.md) before interpreting these scopes as one release.
