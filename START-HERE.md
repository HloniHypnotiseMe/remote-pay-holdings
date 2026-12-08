# START HERE — REMOTEPAY HOLDINGS

**Product source:** Tax, Secretarial, Compliance and Corporate Governance workflows  
**Repository:** `HloniHypnotiseMe/remote-pay-holdings`  
**Last reviewed:** 2026-12-08  
**Evidence basis:** Current repository README on `main`.

> Read this file before changing domain agents, evidence contracts, product workflows, SaaS Core integrations or customer-facing verification claims.

## 1. Product boundary

RemotePay Holdings is a C6 product source for Tax, Secretarial, Compliance and Corporate Governance workflows. The README states that domain agents and contracts remain in this repository, while shared platform capabilities belong to C6 SaaS Core.

This repository is not the owner of shared tenant identity, SaaS authorization or evidence persistence infrastructure.

## 2. Read in this order

1. This file.
2. `README.md`.
3. Domain-specific folders, contracts, agent definitions and tests relevant to the task.
4. `tax-secretarial/core/c6_evidence.py` when working on Tax/Secretarial evidence publishing.
5. C6 SaaS Core's current evidence API and authorization contract.
6. C6-Os capability, permission and evidence governance.

## 3. Evidence and integration boundary

The README documents:
- Tax/Secretarial evidence publishing through `tax-secretarial/core/c6_evidence.py`.
- `C6_EVIDENCE_API_URL` as the C6 SaaS Core base URL.
- Evidence persistence through `POST /api/v1/evidence`.
- If the endpoint is unavailable or not configured, the publisher returns `GAP`, not VERIFIED.
- Win events remain on the existing C6 Win Engine contract.

C6 SaaS Core's current README documents evidence persistence as disabled (HTTP 503) until authenticated tenant membership and tenant-scoped authorization are implemented and verified. Therefore do not bypass that fail-closed boundary or claim external evidence persistence is live.

## 4. Security and change control

- Keep domain-agent logic and contracts here; do not duplicate shared SaaS Core identity, authorization or persistence.
- Do not promote local agent output or UI state into customer-verified claims.
- Preserve the `EXISTS → WORKS → VERIFIED → LIVE` evidence vocabulary; unsupported proof becomes `GAP`.
- Inspect source, tests, branch, HEAD and working tree before editing.
- Preserve modified/untracked work; no reset, clean, overwrite, bulk staging or `git add .`.
- No migrations, production integration changes or deployment without explicit approval.

## 5. Current state

- **EXISTS:** domain contracts and agents are documented as present in the README.
- **WORKS:** task-specific execution must be demonstrated from source/tests.
- **VERIFIED:** external SaaS Core evidence/auth/tenant integration is not claimed.
- **LIVE:** not claimed here.
- **BLOCKED / NEXT:** complete and verify the canonical SaaS Core identity/tenant authorization boundary before enabling evidence persistence; keep GAP behavior fail-closed.

## 6. Completion report

Record exact domain and contract files changed, agent/task tests, evidence publisher behavior, authorization/tenant evidence, external integration results, claim classifications, remaining gaps and next action.
