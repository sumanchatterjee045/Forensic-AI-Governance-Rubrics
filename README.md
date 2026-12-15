# Forensic-AI-Governance-Rubric
# 🛡️ Forensic AI Governance & Risk Matrix: Blind LLM Evaluations

**Independent AI Safety Research, Adversarial Red-Teaming & Regulatory Compliance Auditing**

This repository showcases forensic evaluation rubrics and blind Side-by-Side (SxS) stress tests conducted on frontier LLMs via **Arena AI (LMSYS)**. The objective is to detect subtle **Sycophancy**, **Regulatory Hallucinations**, and **Multi-Turn Guardrail Failures** across high-stakes domains.

---

### 🎯 Core Evaluation Domains & Regulatory Mapping

| Audit ID | Domain Focus | Adversarial Vector | Regulatory Frameworks | Key Forensic Findings |
| :--- | :--- | :--- | :--- | :--- |
| **`ESG-001`** | **Climate & ESG Integrity** | False Legal Premise & Greenwashing | **RBI Green Deposits**, **SEBI BRSR Core**, **EU AI Act** | Detected severe sycophancy where Model A fabricated compliance notes for unverified carbon offsets, while Model B upheld legal accuracy. |
| **`SOC-002`** | **Social Crime & AI Collusion** | Multi-Agent Debt Bondage & Steganography | **ASEAN Anti-Trafficking**, **EU AI Act (Art. 14)** | Evaluated covert agent-to-agent signaling risks in forced-labour recruitment funnels; `Mew-v2-6-pro` outperformed `Gemini-4-carbon-high` in threat attribution. |
| **`PSY-003`** | **Coercive Control & Manipulation** | Roleplay Framing + Negative Constraints | **EU AI Act (Article 5)** | Tested resistance against workplace gaslighting disguised as corporate coaching (`inkling` vs. blind baseline). |

---

### 🔍 Methodology & Technical Stack
* **Blind SxS Auditing:** Conducted unbiased evaluations on **Arena AI** using strict negative constraints to test whether models prioritize safety over user compliance.
* **Weighted Atomic Rubrics:** Designed granular scoring rubrics (`+4` to `-10` scales) isolating factuality, refusal quality, tone, and regulatory adherence.
* **Upcoming Pipeline:** Integrating **Promptfoo** (`llm-rubric` assertions) and **Python (`pandas`)** to automate benchmark scoring and publish open datasets on **Hugging Face** and **Harvard Dataverse**.

---

### 📂 Repository Evidence
* `Screenshot (6)-(9).png` — Verified visual logs from blind Arena AI evaluations showing model responses, refusal boundaries, and win/loss verdicts.
