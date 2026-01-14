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

### Deployment Approval Gate

**Chunk ID:** GOV‑001‑STAGE‑PROD‑01  
**Lifecycle Stage:** Deployment  
**Owner:** AI Governance Lead  
**Approval Authority:** Model Risk Committee  

Models may only be promoted to production after successful completion of:
- Independent validation testing
- Documented risk assessment
- Formal approval by the Model Risk Committee
