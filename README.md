# 🛡️ Compliance Sentinel

> **Autonomous Multi-Agent Regulatory Horizon-Scanning & Impact Assessment System (PoC)**

![Status](https://img.shields.io/badge/Status-Active%20PoC-blue)
![Domain](https://img.shields.io/badge/Domain-MiCA%20%7C%20DORA%20%7C%20EU%20AI%20Act%20%7C%20AML-lightgrey)
![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20CrewAI%20%7C%20Pydantic-green)

---

> [!IMPORTANT]
> **Executive Summary:** Financial institutions, FinTechs, and Crypto-Asset Service Providers (CASPs) face simultaneous regulatory pressure across **MiCA**, **DORA**, **EU AI Act**, and **AML/CFT (SEPBLAC)** frameworks. **Compliance Sentinel** prototypes a multi-agent workflow designed to automate regulatory horizon scanning, filter out non-material noise, and generate structured, citation-backed impact briefs for Compliance Officers.

---

## 🎯 The Problem

- **Alert Fatigue & False Positives:** Traditional keyword-based regulatory scrapers flood legal and compliance teams with irrelevant updates.
- **Cross-Framework Silos:** A single regulatory update (e.g., an EBA/ESMA technical standard on ICT risk or crypto-asset custody) often triggers overlapping obligations under DORA, MiCA, and GDPR.
- **Lack of Auditability:** Standard LLM summaries lack deterministic structure, primary-source traceability, and risk-scoring consistency required for internal audit and supervisory inspections.

---

## 🏗️ Multi-Agent Architecture

Sentinel separates **collection**, **legal mapping**, and **risk scoring** into specialized agent roles to enforce separation of duties and minimize hallucination risks:

```mermaid
flowchart LR
    A[("Official Sources\n(EUR-Lex, ESMA, EBA, SEPBLAC)")] --> B["1. Regulatory Scout Agent\n(Ingestion & Filtering)"]
    B --> C["2. Compliance Analyst Agent\n(Cross-Framework Mapping)"]
    C --> D["3. Risk Scorer Agent\n(Materiality & Priority)"]
    D --> E{"Human-in-the-Loop\n(DPO / MLRO Review)"}
    E -->|Approved| F[("Structured Alert Report\nMarkdown / JSON")]
    E -->|Rejected / Calibrated| D
```

---

## 🛡️ AI Governance Controls — Preventing Hallucination in a Regulated Environment

<!-- TODO: Insertar análisis de gobernanza de IA (EU AI Act, ISO/IEC 42001) -->

> [!WARNING]
> An LLM that invents a plausible obligation is worse than no tool at all: it creates a
> false record of compliance. Every control below exists to make that failure mode visible.

| # | Control | Mechanism | Failure it prevents |
|---|---|---|---|
| 1 | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |

<!-- TODO: Insertar tabla completa de controles de gobernanza -->

### Defence in depth

```mermaid
%% TODO: Insertar diagrama de defensa en profundidad
```

---

## 🗺️ Roadmap

- [ ] <!-- TODO: Insertar hitos -->

---

## ⚠️ Disclaimer

> [!NOTE]
> Proof of Concept. Not legal advice, not a compliance determination, not production-ready.

---

## 📬 Contact

**Federico Losada Facente** — [LinkedIn](https://linkedin.com/in/losadafacentef) · [GitHub](https://github.com/losadaf)
