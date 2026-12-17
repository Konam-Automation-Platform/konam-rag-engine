# Inherited KONAM and KAP Policies

**Project:** Konam RAG Engine  
**Repository:** https://github.com/Konam-Automation-Platform/konam-rag-engine  
**Parent structure:** Konam Automation Platform (KAP)  
**Project status:** Repository foundation; implementation maturity and capabilities not yet verified.

This file records the policy inheritance chain. Parent repositories remain authoritative; this file does not duplicate their policy text or grant execution authority.

## Governance hierarchy

Applicable law, binding contracts and legal instruments take precedence where required, followed by KONAM parent governance, KAP structure governance and project-level implementation. Lower levels may add stricter controls but must not weaken higher-level requirements. Pause and escalate conflicts or uncertain authority.

## KONAM parent policies

| Policy ID | Authoritative source |
|---|---|
| KONAM-CHARTER-001 | [Group Charter](https://github.com/Konam-Solutions/konam/blob/main/governance/GROUP_CHARTER.md) |
| KONAM-POL-001 | [Global Principles](https://github.com/Konam-Solutions/konam/blob/main/governance/GLOBAL_PRINCIPLES.md) |
| KONAM-GOV-002 | [Policy Inheritance Model](https://github.com/Konam-Solutions/konam/blob/main/governance/POLICY_INHERITANCE_MODEL.md) |
| KONAM-POL-002 | [Group Governance Policy](https://github.com/Konam-Solutions/konam/blob/main/governance/GROUP_GOVERNANCE_POLICY.md) |
| KONAM-GOV-003 | [Delegation and Authority](https://github.com/Konam-Solutions/konam/blob/main/governance/DELEGATION_AND_AUTHORITY.md) |
| Register | [KONAM Policy Register](https://github.com/Konam-Solutions/konam/blob/main/governance/POLICY_REGISTER.md) |

## KAP structure policies

- [KAP Structure Governance](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/STRUCTURE_GOVERNANCE.md)
- [KAP Inherited Policies](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/INHERITED_POLICIES.md)

## Project-specific implementation

- **Purpose:** Reusable, model-independent retrieval-augmented generation and knowledge intelligence infrastructure for Konam AI applications.
- **Scope:** Shared retrieval, ingestion, indexing, ranking, grounding and evidence interfaces only as implemented and approved. This document does not assume connectors, production services or model providers are operational.
- **Data:** Source documents, embeddings, indexes, metadata, queries, citations and possibly private knowledge. Apply source-level access controls through retrieval; do not expose private content through shared indexes.
- **Controls:** Treat documents and retrieved text as untrusted. Preserve source attribution, permissions, deletion propagation and tenant boundaries. Do not train models on retrieved content by default. No unrestricted ingestion, public exposure of private corpora, paid services or production migrations without explicit approval.
- **Dependencies:** Integrates with KAP applications and model providers through documented, replaceable interfaces. Define contracts and access-control propagation before onboarding consumers.

## Maintenance and exceptions

Review these references when parent policies change. Record the versions reviewed and local evidence in `PROJECT_GOVERNANCE.md`. A project cannot waive law or higher-level policy. Exceptions require documented scope, rationale, risk treatment, compensating controls, authorized approval, expiry and review.

## Unassigned matters

Project owner, formal approval roles, standing agent permission level, financial thresholds and review cadence remain unassigned unless separately approved and recorded. Do not infer them from repository access or this document.


## KAP structure policies

This project also inherits the following KAP structure-level governance documents:

| Policy ID | Version | Authoritative source |
|---|---:|---|
| KAP-GOV-001 | 1.0 | [KAP Inherited Policies](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/INHERITED_POLICIES.md) |
| KAP-GOV-002 | 1.0 | [KAP Structure Governance](https://github.com/Konam-Automation-Platform/automation-business-control-centre/blob/main/docs/governance/STRUCTURE_GOVERNANCE.md) |
