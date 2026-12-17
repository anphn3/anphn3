<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Phan Ba An — AI Engineer" src="./assets/banner-light.svg" width="100%" />
  </picture>

  <br /><br />

  <a href="https://www.linkedin.com/in/an-phan-ba-447b24248/">
    <img src="https://img.shields.io/badge/LinkedIn-Phan%20Ba%20An-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:anp29239@gmail.com">
    <img src="https://img.shields.io/badge/Email-anp29239%40gmail.com-0D7A8A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Location-Vietnam-1A2E4A?style=for-the-badge" alt="Vietnam" />
  <img src="https://img.shields.io/badge/Open%20to-AI%20Engineer%20Roles-16A34A?style=for-the-badge" alt="Open to AI Engineer Roles" />
</div>

---

### 👋 About Me

Hi! I'm **Phan Ba An** — an **AI Engineer** who loves turning AI ideas into clean, reliable, production-ready systems.

- 🤖 **What I build:** LLM applications, hybrid RAG pipelines, tool-calling AI agents, evaluation harnesses, and Computer Vision models.
- 🎓 **Background:** B.Sc. in IT (Artificial Intelligence) from **FPT University**, currently in the **AI20K Build Phase (Cohort 5)** at **VinUniversity**, and previously an **AI Engineer Intern** at **FPT Software**.
- 🧪 **Engineering mindset:** *Measure before shipping.* I care deeply about deterministic guardrails, trustworthy LLM evaluation, and clean observability.
- 💬 **Let's connect:** Always glad to chat about AI engineering, LLM evals, or collaborate on interesting projects!

---

### 🚀 Featured Project

#### [**OpsPilot (`opspilot-fde`)**](https://github.com/anphn3/opspilot-fde) — *Multi-Tenant Enterprise AI Ops & Document Agent Platform*
> *"The model proposes; deterministic code disposes."*

A production-hardened, multi-tenant AI operations platform for document-heavy enterprise workflows (refunds, vendor invoice matching, IT incident triage), paired with a full observability console.

- **Zero-Leak Hybrid RAG:** SQL-level RBAC pre-filtering + BM25 & `pgvector` RRF fusion with layout-aware PDF parsing.
- **Durable HITL & Exactly-Once Execution:** DB-persisted workflow state machine, optimistic locking, transactional idempotency, and distributed entity leases.
- **Defense-in-Depth Security:** Sandboxed policy rules, per-tenant Fernet PII vault, and indirect prompt-injection detectors.
- **Ops & Eval Dashboard:** Next.js console with Live Agent Console, HITL Approval Inbox, Trace Waterfall, and Statistical Eval benchmarks.

<sub>`Python 3.12` · `FastAPI` · `PostgreSQL / pgvector` · `Next.js` · `TypeScript` · `Docker` · `pytest`</sub>

---

### 🛠️ Selected Labs & Builds

| Repository | Area | What's Inside |
| :--- | :--- | :--- |
| [**Deployment, Benchmark & Observability**](https://github.com/anphn3/K5-L3A-DAY14-PhanBaAn-2A202603375-Deployment-Benchmark-Observability) | MLOps & Infra | Dockerized agent API with Redis, auth, rate/budget limits, 1–100 user load testing, Prometheus/Grafana/Jaeger & CI accuracy gate |
| [**Evaluation & Failure Analysis**](https://github.com/anphn3/K5-L3A-DAY09-PhanBaAn-2A202603375-Evaluation-and-Failure-Analysis) | LLM Evals | LLM-judge audit against human labels & paired-bootstrap release gate blocking seeded regressions |
| [**Guardrails, HITL & Responsible AI**](https://github.com/anphn3/K5-L3A-DAY11-PhanBaAn-2A202603375-Guardrails-HITL-Responsible-AI) | AI Safety | Prompt-injection detection, PII/secret redaction, rate limiting & red-teaming test suite |
| [**Retrieval & Context Engineering**](https://github.com/anphn3/K5-L3A-DAY07-PhanBaAn-2A202603375-RetrievalContext) | RAG | BM25, dense & hybrid RRF retrieval comparison on `pgvector` plus context-budget optimization |
| [**Lane & Object Detection**](https://github.com/anphn3/Lane-Detection-and-Object-Detection) | Computer Vision | Real-time lane detection (UFLDv2) integrated with object detection in Python & OpenCV |
| [**Đảo Đèn Lồng (AI-Assisted SDLC)**](https://github.com/anphn3/K5-L3A-DAY12-PhanBaAn-2A202603375-AI-SDLC-Dao-Den-Long) | 3D Game / SDLC | Python & Panda3D 3D game delivered across 4 structured phases with specs, tests & benchmarks |

---

### 🧰 Tech Stack

<table>
  <tr>
    <td width="190"><b>AI, LLMs &amp; Vision</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
      <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
      <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic Claude" />
      <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
      <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
    </td>
  </tr>
  <tr>
    <td><b>Backend &amp; Data</b></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic" />
      <img src="https://img.shields.io/badge/PostgreSQL%20%2F%20pgvector-316192?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    </td>
  </tr>
  <tr>
    <td><b>Infra &amp; Observability</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
      <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana" />
      <img src="https://img.shields.io/badge/Jaeger-66CFE3?style=flat-square&logo=jaeger&logoColor=1A2E4A" alt="Jaeger" />
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
    </td>
  </tr>
</table>

---

<div align="center">
  <sub>Thanks for stopping by! Feel free to connect on <a href="https://www.linkedin.com/in/an-phan-ba-447b24248/">LinkedIn</a> or reach out via <a href="mailto:anp29239@gmail.com">email</a>.</sub>
</div>
