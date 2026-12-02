# 🏗️ System Architecture & Governance Design

> [!NOTE]
> This document outlines the functional and technical architecture of **Compliance Sentinel**. It is designed under a **Compliance-by-Design** approach, prioritizing auditability, deterministic outputs, and data sovereignty.

---

## 1. Core Design Principles

1. **Separation of Duties (Multi-Agent):** Ingestion, legal mapping, and risk scoring are isolated into distinct agent roles to prevent single-prompt bias and improve traceability.
2. **Deterministic Schemas (Pydantic):** Agents cannot output free-form prose. All inter-agent communication and final reports must validate against strict Pydantic models.
3. **Zero Autonomous Enforcement:** Sentinel is a decision-support tool. It **never** modifies live KYT rules, blocks transactions, or submits regulatory filings without explicit **Human-in-the-Loop (HITL)** sign-off.
4. **Data Sovereignty (Air-Gapped Ready):** The architecture supports local LLM inference (e.g., via Ollama) so sensitive internal risk matrices and compliance policies remain within the entity's perimeter.

---

## 2. End-to-End Data Flow

```mermaid
sequenceDiagram
    autonumber
    participant S as Official Sources<br/>(EUR-Lex / ESMA / SEPBLAC)
    participant A1 as Regulatory Scout<br/>(Agent 1)
    participant A2 as Compliance Analyst<br/>(Agent 2)
    participant A3 as Risk Scorer<br/>(Agent 3)
    participant H as MLRO / DPO<br/>(Human-in-the-Loop)
    S->>A1: Raw regulatory feed / PDF / HTML
    A1->>A1: Extract metadata & filter procedural noise
    A1->>A2: Structured Update (Source, Date, Reference)
    A2->>A2: Cross-map against MiCA, DORA, RIA, AML, GDPR
    A2->>A3: Impacted Domains & Obligations
    A3->>A3: Calculate Materiality Score (1-10)
    A3->>H: Generate Draft Alert Report (Markdown/JSON)
    H-->>A3: Approve / Recalibrate / Dismiss (False Positive)
```

---

## 3. Target Output Schema (Conceptual Pydantic Model)

To guarantee citation traceability and prevent LLM hallucination, every alert is serialised
against a single contract. Fields are non-optional unless a default is declared: an agent that
cannot populate `statutory_reference` cannot emit a report.

```python
from pydantic import BaseModel, Field
from typing import List, Literal
from datetime import datetime

class RegulatoryAlert(BaseModel):
    alert_id: str = Field(..., description="Unique identifier, e.g., SENTINEL-2026-AML-042")
    generated_at: datetime
    primary_source: str = Field(..., description="Issuing authority (e.g., ESMA, SEPBLAC, EBA)")
    statutory_reference: List[str] = Field(..., min_length=1, description="Mandatory exact articles/recitals")
    impacted_domains: List[Literal["MiCA", "DORA", "EU_AI_Act", "AML_CFT", "GDPR"]]
    materiality_score: float = Field(..., ge=0.0, le=10.0)
    executive_summary: str
    recommended_actions: List[str]
    hitl_status: Literal["PENDING_REVIEW", "APPROVED", "RECALIBRATED", "DISMISSED"] = "PENDING_REVIEW"
```

<!-- TODO: Insertar ejemplos de validación y casos límite del esquema -->

### Enforcement notes

| Constraint | Enforced by | Failure mode |
| :--- | :--- | :--- |
| At least one statutory reference | `min_length=1` | Report rejected before persistence |
| Materiality bounded 0–10 | `ge=0.0, le=10.0` | Out-of-range score cannot be stored |
| Controlled domain vocabulary | `Literal[...]` | Unknown framework cannot be invented |
| Human decision states | `Literal[...]` | No intermediate/ambiguous status possible |

<!-- TODO: Insertar validadores adicionales (formato de alert_id, coherencia temporal) -->

---

## 4. Deployment & Privacy Model

| Mode | Model | Scope | Data boundary |
| :--- | :--- | :--- | :--- |
| **Cloud / Hybrid** | Frontier models via API | Public regulatory texts only (EUR-Lex, ESMA guidelines) | No internal PII, no proprietary risk thresholds transmitted |
| **Local / Sovereign** | Quantized local models (Llama-3, Qwen, Gemma via Ollama) | Cross-referencing public updates against confidential internal policies | Nothing leaves the entity's perimeter |

<!-- TODO: Insertar criterios de selección de modo y análisis de riesgos asociado -->

> [!IMPORTANT]
> Mode selection is a data-protection decision, not an infrastructure one. Any workflow
> touching confidential internal policies is bound to the local mode.

---

## 5. Related Documents

- [`regulatory-scope.md`](regulatory-scope.md) — monitored sources and materiality matrix
- [`../examples/sample_alert_report.md`](../examples/sample_alert_report.md) — reference output
