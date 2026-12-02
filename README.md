# Compliance Sentinel

**Multi-agent AI system for automated regulatory horizon scanning.**

[![Status](https://img.shields.io/badge/status-proof%20of%20concept-yellow)](#roadmap)
[![Python](https://img.shields.io/badge/python-3.11+-3776AB?logo=python&logoColor=white)](#)
[![License](https://img.shields.io/badge/license-TBD-lightgrey)](#license)

---

## Problem

<!-- TODO: Insertar análisis regulatorio -->

A compliance function tracking MiCA, DORA, the EU AI Act and SEPBLAC guidance faces a
continuous stream of regulatory output. The challenge is not access to information —
it is **triage, impact assessment and traceability** at a scale human review cannot sustain.

| Dimension | Manual process | Consequence |
|---|---|---|
| Volume | Hundreds of pages per month | Analysts read selectively, by necessity |
| Relevance | Judgement per document | Inconsistent prioritisation across the team |
| Traceability | Ad-hoc notes | Audit trail reconstructed after the fact |
| Latency | Weeks between publication and assessment | Obligations identified late |

> [!IMPORTANT]
> Missing an applicable obligation carries supervisory consequences. Over-collecting
> carries alert fatigue, which produces the same outcome by a different route.

<!-- TODO: Insertar métricas de referencia del proceso de horizon scanning -->

## Multi-Agent Architecture

<!-- TODO: Insertar análisis regulatorio del alcance de fuentes -->

```mermaid
%% TODO: Insertar diagrama de arquitectura multi-agente
```

| Agent | Responsibility | Output |
|---|---|---|
| <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |

Design documents: [`docs/architecture.md`](docs/architecture.md) · [`docs/regulatory-scope.md`](docs/regulatory-scope.md)

## AI Governance Controls (Human-in-the-Loop)

<!-- TODO: Insertar análisis regulatorio (EU AI Act, ISO/IEC 42001) -->

> [!WARNING]
> The system drafts and prioritises. A qualified compliance officer decides. No automated
> judgement may reach an obligation register without human sign-off.

| Control | Description | Evidence produced |
|---|---|---|
| Human-in-the-loop | Every impact assessment requires officer approval | Approval record with rationale |
| Traceability | No output without citation to source article/paragraph | Source pointer per claim |
| Explainability | Reasoning chain stored, not only conclusion | Reasoning log |
| Reversibility | Discarded documents recoverable and justified | Discard log |
| Data minimisation | No client data enters the pipeline | Architecture review |

```mermaid
%% TODO: Insertar diagrama de flujo de aprobación human-in-the-loop
```

<!-- TODO: Insertar matriz de riesgos de IA y controles ISO/IEC 42001 asociados -->

## Roadmap

- [ ] Source connectors (EUR-Lex, ESMA, SEPBLAC)
- [ ] Relevance classifier baseline
- [ ] Obligation extraction and mapping
- [ ] Audit trail and explainability layer
- [ ] Executive report generator
- [ ] Evaluation harness (precision / recall on labelled set)

> [!NOTE]
> The evaluation harness precedes any accuracy claim. Without a labelled set, performance
> statements are marketing rather than engineering.

<!-- TODO: Insertar criterios de aceptación por hito -->

## Repository layout

```
compliance-sentinel/
├── docs/
│   ├── architecture.md
│   └── regulatory-scope.md
├── src/
│   ├── agents/
│   └── tasks/
├── examples/
│   └── sample_alert_report.md
└── requirements.txt
```

## License

<!-- TODO: Decidir licencia (MIT / Apache 2.0 / propietaria) -->
