# PALO-AI and Agentic Assurance

PALO-AI addresses a central control problem in agentic automation: permission to act is not proof that the intended outcome occurred.

## Full-cycle workflow

```text
Action Claim + Authority Profile + Effect Contract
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

## Possible outcomes

| Outcome | Meaning | Typical response |
|---|---|---|
| `verified` | Observed state matches the Effect Contract | Close the action with linked evidence |
| `mismatch` | Execution was allowed, but observed state is wrong or partial | Open an assurance incident and hold the resource |
| `inconclusive` | Authoritative verification could not establish the result | Escalate for review and preserve uncertainty |

## Developer-preview boundary

PALO-AI is published for isolated technical evaluation. It is not a production authorization service, certification, or independently assessed security boundary. Production adoption requires a threat model and organization-owned controls for identity, access, key custody, tenant isolation, monitoring, durability, recovery, retention, and independent assurance.

- [Why PALO-AI](https://paloframework.org/PALO_AIWhy.html)
- [PALO-AI Quickstarts](https://paloframework.org/PALO_AIQuickstarts.html)
- [Capability Matrix](https://paloframework.org/PALO_AgenticCapabilityMatrix.html)
- [Production Readiness](https://paloframework.org/PALO_AIProductionReadiness.html)
