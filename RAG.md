# Retrieval‑Augmented Generation (RAG) Demo  
## AI Governance — Model Lifecycle Governance

This portfolio artifact demonstrates how **Retrieval‑Augmented Generation (RAG)** can be used to support **AI model lifecycle governance** by grounding AI responses in authoritative governance artifacts.

The goal is to show **how governance knowledge is retrieved, validated, and explained**, not merely generated.

---

## Use Case

Enable an AI assistant to answer governance questions such as:
- When is a model allowed to move to production?
- Who approves model risk exceptions?
- What documentation is required at each lifecycle stage?

All answers must be **traceable to approved governance documents**.

---

## Source Documents (Governance Corpus)

| Document ID | Title | Description |
|------------|-------|-------------|
| GOV‑001 | Model Lifecycle Policy | Defines lifecycle stages and approval gates |
| GOV‑002 | Model Risk Management Standard | Risk classification and controls |
| GOV‑003 | Model Validation Runbook | Validation and testing requirements |
| GOV‑004 | AI Incident Response Plan | Post‑deployment monitoring and escalation |

---

## Chunking Rules

Documents are chunked to preserve **governance meaning**, not arbitrary token limits.

### Chunking Strategy

- Chunk by **governance concept**, not paragraph length
- Each chunk represents **one enforceable rule or requirement**
- Preserve section headers as metadata
- Avoid mixing lifecycle stages in a single chunk

### Example Chunk

```text
Chunk ID: GOV‑001‑STAGE‑PROD‑01
Text:
"Models may only be promoted to production after successful completion of validation testing, documented risk assessment, and approval by the Model Risk Committee."````

### Metadata Schema
Each chunk is stored with structured metadata to support filtering and traceability.

````chunk_id: string
document_id: string
document_title: string
lifecycle_stage: [Ideation | Development | Validation | Deployment | Monitoring | Retirement]
governance_domain: [Risk | Compliance | Security | Ethics]
approval_authority: string
control_type: [Preventive | Detective | Corrective]
last_reviewed: date
owner_role: string````


