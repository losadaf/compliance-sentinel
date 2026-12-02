# ⚖️ Regulatory Scope & Cross-Framework Mapping

> [!IMPORTANT]
> **Scope Boundary:** Compliance Sentinel monitors European Union and Spanish regulatory developments applicable to **Banking, FinTechs, and Crypto-Asset Service Providers (CASPs)**.

---

## 1. Monitored Primary Sources

| Authority / Source | Jurisdiction | Focus Area |
| :--- | :--- | :--- |
| **EUR-Lex** | European Union | Regulations, Directives, and Delegated Acts (MiCA, DORA, EU AI Act, AMLR). |
| **ESMA / EBA** | European Union | Regulatory Technical Standards (RTS), Implementing Technical Standards (ITS), and Q&As. |
| **SEPBLAC** | Spain | AML/CFT directives, Travel Rule enforcement, and Suspicious Transaction Report (STR) criteria. |
| **AEPD / EDPB** | Spain / EU | Data protection guidelines, DPIA criteria, and AI/GDPR intersection. |
| **CNMV / Banco de España** | Spain | National CASP supervision, MiCA transition periods, and ICT risk oversight. |

---

## 2. Cross-Framework Materiality Matrix

Sentinel evaluates incoming updates against five core regulatory pillars:

| Framework | Key Statutory Anchor | Primary Materiality Triggers |
| :--- | :--- | :--- |
| **MiCA** | Reg. (EU) 2023/1114 | CASP authorization, Whitepaper requirements (Title II), custody segregation, and reserve rules. |
| **AML/CFT & Travel Rule** | Law 10/2010 · Reg. (EU) 2023/1113 | Unhosted wallet thresholds (> EUR 1,000), KYC/KYB updates, and KYT risk-scoring calibration. |
| **DORA** | Reg. (EU) 2022/2554 | ICT incident reporting timelines, third-party risk management (TPRM), and resilience testing. |
| **EU AI Act (RIA)** | Reg. (EU) 2024/1689 | High-risk AI classification (e.g., credit scoring, AML profiling), transparency, and ISO/IEC 42001 alignment. |
| **GDPR / LOPDGDD** | Reg. (EU) 2016/679 | International data transfers, Travel Rule PII minimization, and automated decision-making (Art. 22). |

---

## 3. Noise Filtering Criteria (False Positive Reduction)

To prevent alert fatigue, the **Regulatory Scout Agent** is instructed to discard or downgrade:

- Purely administrative notices (e.g., internal agency staffing, routine calendar announcements).
- Non-binding speeches or opinion pieces lacking supervisory follow-up.
- Updates outside the entity's licensed perimeter (e.g., insurance-only solvency rules when configured for a CASP profile).

---

## 4. Related Documents

- [`architecture.md`](architecture.md) — agents, schemas and deployment model
- [`../examples/sample_alert_report.md`](../examples/sample_alert_report.md) — reference output
