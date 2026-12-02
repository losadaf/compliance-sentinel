# 🛡️ Compliance Sentinel

> **Autonomous Multi-Agent Regulatory Horizon-Scanning & Impact Assessment System (PoC)**

![Status](https://img.shields.io/badge/Status-Design%20%26%20Prototyping-blue)
![Domain](https://img.shields.io/badge/Domain-MiCA%20%7C%20DORA%20%7C%20EU%20AI%20Act%20%7C%20AML-lightgrey)
![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20CrewAI%20%7C%20Pydantic-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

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

Detailed design: [`docs/architecture.md`](docs/architecture.md) · Scope and sources: [`docs/regulatory-scope.md`](docs/regulatory-scope.md)

### Agent roles

- **Regulatory Scout Agent:** Monitors designated primary sources, extracts metadata (publication date, issuing authority, statutory reference), and discards purely procedural noise.
- **Compliance Analyst Agent:** Maps the extracted text against internal compliance domains (MiCA, DORA, EU AI Act, AML/CFT, GDPR) and identifies affected business lines.
- **Risk Scorer Agent:** Assigns a preliminary materiality score (Low / Medium / High / Critical) based on enforcement deadlines, sanction exposure, and operational impact.

---

## ⚖️ AI Governance & Risk Controls

*EU AI Act / ISO 42001 Alignment*

Because Sentinel operates in a regulated GRC environment, the architecture embeds specific safeguards by design:

- **Mandatory Primary-Source Citations:** Every generated brief must reference the exact article, recital, or supervisory guideline. Uncited claims are automatically flagged.
- **Structured Outputs (Pydantic):** Agents are constrained to deterministic schemas (JSON/Markdown templates) rather than free-form chat responses.
- **Human-in-the-Loop (HITL):** The system never triggers automated policy changes or external filings. Final materiality validation remains strictly under the Compliance Officer / DPO / MLRO.
- **Data Sovereignty:** Designed to support local/offline LLM execution (e.g., via Ollama) so sensitive internal risk matrices never leave the organization's perimeter.

---

## 📂 Repository Structure

```
compliance-sentinel/
├── docs/
│   ├── architecture.md             # Detailed agent design & Pydantic schemas
│   └── regulatory-scope.md         # Statutory mapping (MiCA, DORA, RIA, SEPBLAC)
│                                   #   RIA = EU AI Act (Reglamento IA)
├── examples/
│   └── sample_alert_report.md      # Sanitized executive output example
├── src/
│   ├── agents/                     # Agent role definitions
│   └── tasks/                      # Task prompts & validation rules
└── requirements.txt
```

---

## 🗺️ Roadmap

- [x] Functional architecture & multi-agent role definition
- [x] AI Governance & HITL control framework
- [x] Sample executive alert report (`examples/sample_alert_report.md`)
- [ ] Python PoC implementation with CrewAI & Pydantic
- [ ] Local LLM integration (Ollama) for air-gapped regulatory analysis

---

## ⚠️ Disclaimer

> [!NOTE]
> **Proof of Concept.** This repository documents a compliance-engineering design, not a
> finished product. It is not legal advice, does not constitute a compliance determination,
> and is not production-ready. Regulatory interpretation requires qualified counsel and
> remains the responsibility of the Compliance Officer / DPO / MLRO.

---

## 📄 License

[MIT](LICENSE) © 2026 Federico Losada Facente

---

## 📬 Contact

**Federico Losada Facente** — [LinkedIn](https://linkedin.com/in/losadafacentef) · [GitHub](https://github.com/losadaf)
