---
name: lgpd-consumer-readiness
description: Mandatory pre-launch and pre-billing gate for LGPD, Brazilian consumer law, privacy, security, AI data use and third-party processors. Audit code, UI, copy, dependencies and configuration; fix code issues where possible; never invent legal/company facts.
---

# LGPD + Consumer Readiness Gate

Run this gate before public launch, paid launch, or material changes.

## Audit
1. Registration: separate unchecked acceptance of Terms and Privacy; record timestamp and exact document versions.
2. Age: collect the minimum needed; if minors can use the product, implement the legally appropriate parental-consent flow before collecting child data.
3. Marketing: keep optional marketing consent separate from contractual/legal acceptance.
4. Minimization: map every personal-data field to purpose, necessity, retention and access.
5. Cookies/tracking: essential only by default; block non-essential analytics/advertising trackers until the required consent state exists.
6. Third parties: inventory every library, SDK, analytics, hosting, database, email, payment, AI and social provider; document categories of data sent and purpose.
7. AI: do not use user data for model training beyond the disclosed/legal basis; default to no-training configurations when available.
8. Rights: provide authenticated data export and account/data deletion paths, with lawful retention exceptions.
9. Security: password hashing belongs to the auth provider or a modern password KDF; never ship secrets in browser bundles; audit Git history and deployment secrets.
10. Incidents: maintain an incident-response runbook and escalation path for ANPD and affected users when legally required.
11. Commerce: before billing, verify price transparency, recurring renewal disclosure, cancellation, refund/withdrawal handling, failed-payment behavior and no hidden fees.
12. Claims: no fabricated testimonials, certifications, uptime guarantees, performance claims or security seals.
13. Licenses: inventory dependency licenses and flag incompatible licenses.
14. Contracts: verify controller/processor/DPA terms, international transfers, subprocessors, deletion, security and incident obligations.
15. Transparency: publish privacy contact/DPO information, processor/recipient list, copyright/content-report channel where applicable, and business identification.

## Engineering rules
- Enforce critical consent requirements server-side, not only in the UI.
- Store immutable evidence: user id, document version, accepted timestamp and consent type.
- Fail closed when a legally required consent or security prerequisite is missing.
- Do not collect data merely to prove age when a boolean confirmation is sufficient for the product's risk profile.
- Never invent CNPJ, address, email, legal representative, certification, SLA, supplier, testimonial or legal conclusion.
- Every implementation change must include tests or an explicit verification step.
- Separate technical fixes from matters requiring legal/business/contract review.

## Deliverables
Return a table with: item, status (OK/FALTA/NÃO SE APLICA), code location, evidence, action.
Then implement code fixes one at a time and show the change. Draft legal/commercial text in plain Portuguese with [PREENCHER] for unknown company facts. List contract/lawyer dependencies separately.
