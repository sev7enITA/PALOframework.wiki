# Getting Started

## Use the live website

The fastest route is the [PALO Stakeholder Onboarding](https://paloframework.org/designs/theory-to-practice-infographic/#onboarding). It starts from your role and objective, recommends a practical next action, identifies the expected artifact, and links to the relevant PALO modules.

Experienced users can browse the [Platform Map](https://paloframework.org/PALO_PlatformMap.html) or open any module directly from [paloframework.org](https://paloframework.org).

## Build and run the website locally

Use Node.js 22 or 24 (CI pins 22.22.0), npm and Python 3. Build the same allowlisted publication artifact used by GitHub Pages:

```bash
git clone https://github.com/sev7enITA/PALOframework.git
cd PALOframework
npm ci
npm ci --prefix governance-hub --ignore-scripts
npm run sources:age
npm run validate
npm run build
npm run validate:dist
npm run build:check
python3 -m http.server 8000 --directory dist
```

Open `http://localhost:8000`. Serving `dist` over HTTP includes the built Governance Hub and supports JSON loading. Edit source files and rebuild; do not edit generated files in `dist`.

`sources:age` marks expired source checkpoints `review-due` without pretending the source was checked again. It verifies both release manifests before updating the affected digests. See [Automation and Deployment](Automation-and-Deployment).

## Run the full local release gate

After installing the root dependencies, install the browser and run the P0 checks:

```bash
npx playwright install chromium
npm run sources:age
npm run p0
```

P0 installs the locked Governance Hub dependencies and checksum-verified OPA binary, validates the reference runtime and source, checks the deterministic build, and runs browser smoke tests. On Linux, Playwright may also need operating-system browser dependencies. PostgreSQL RLS tests require a dedicated test database via `PALO_HUB_TEST_DATABASE_URL`; without it, the optional database tests are skipped. The GitHub Linux job provisions its own PostgreSQL service and runs these checks. The [release checklist](https://github.com/sev7enITA/PALOframework/blob/main/docs/production-release-commit-checklist.md) covers the wider release procedure.

## Evaluate the PALO-AI developer preview

The current repository requires Node.js 22 or 24 and OPA. Use the reference runtime only with synthetic data and non-consequential tools.

```bash
npm ci
npm run opa:install
export PALO_OPA_URL=http://127.0.0.1:8181
export PALO_HMAC_KEYS_JSON='{"key-support-2026":"replace-with-a-secret-from-your-secret-manager"}'
npm run palo:mcp
```

Do not connect the preview to production agents, sensitive data, privileged credentials, or consequential systems. Review the [production-readiness route](https://paloframework.org/PALO_AIProductionReadiness.html) before designing any deployment.

PALO-AI v2.7 includes an executable data-assurance reference path for Action Claim 1.4. It binds current Data Fitness and signed Disclosure Contract digests to the claim, emits disclosure receipts, and invalidates prior allows after relevant assurance signals. These mechanisms remain prototypes and do not make the bundled SQLite/in-process runtime production-ready.

## Suggested learning path

1. Read [Governance Routes](Governance-Routes).
2. Complete the stakeholder onboarding.
3. Use the Assessment Path to create a local evidence bundle.
4. Review the Documentation Library, Platform Map, and [release verification record](Release-Verification).
5. For delegated actions, continue to [PALO-AI and Agentic Assurance](PALO-AI-and-Agentic-Assurance).
