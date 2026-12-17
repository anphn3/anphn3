<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Phan Ba An — AI Engineer & Forward Deployed Engineer" src="./assets/banner-light.svg" width="100%" />
  </picture>

  <br />

  <a href="https://www.linkedin.com/in/an-phan-ba-447b24248/">
    <img src="https://img.shields.io/badge/LinkedIn-Phan%20Ba%20An-0A66C2?style=flat-square" alt="LinkedIn" />
  </a>
  <a href="mailto:anp29239@gmail.com">
    <img src="https://img.shields.io/badge/Email-anp29239%40gmail.com-0D7A8A?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Location-Vietnam-1A2E4A?style=flat-square" alt="Vietnam" />
  <img src="https://img.shields.io/badge/Open%20to-AI%20Engineer%20%26%20FDE%20Roles-15803D?style=flat-square" alt="Open to AI Engineer & FDE Roles" />
</div>

---

### 👋 About Me

Hi! I'm **Phan Ba An** — an **AI Engineer** interested in **Forward Deployed Engineering (FDE)** and practical LLM systems. I enjoy working at the intersection of real operational workflows, safe agent control planes, and measurable evaluation.

- 🤖 **What I build:** LLM applications, RAG pipelines, deterministic agent control planes, evaluation harnesses, and Computer Vision models.
- 🎓 **Background:** B.Sc. in IT (Artificial Intelligence) from **FPT University**, currently in the **AI20K Build Phase (Cohort 5)** at **VinUniversity**, and previously an **AI Engineer Intern** at **FPT Software**.
- 🧪 **Engineering mindset:** *The model proposes; deterministic code disposes.* I care about explicit permission boundaries, safe tool execution against external systems, config-driven multi-tenancy, and honest evaluation.
- 💬 **Let's connect:** Always glad to chat about AI engineering, FDE architecture, LLM evals, or collaborate on interesting builds!

---

### 🚀 Featured Project

#### [**OpsPilot (`opspilot-fde`)**](https://github.com/anphn3/opspilot-fde) — *Reference Implementation for Safe, Multi-Tenant Enterprise AI Agents*
> *"The model proposes; deterministic code disposes."*

An architecture reference implementation exploring how to integrate document-heavy operational workflows (customer refunds, vendor invoice matching, IT incident triage) safely with external ERP/ITSM systems without forking core code per tenant.

- **Config-Driven Multi-Tenancy (FDE Pattern):** Zero tenant conditionals in core code (CI-enforced) — distinct workflows (`FinOps`, `IT Support`) run from Pydantic-validated YAML configs with strict startup config checks.
- **SQL-Level RBAC Retrieval:** Pre-filters chunks by `tenant_id`, department, and clearance rank directly in SQL before context assembly, paired with layout-aware PDF parsing.
- **Safe Action Control Plane:** DB-checkpointed HITL approval state machine, transactional idempotency keys, sorted-order entity leases (re-verifying evidence under lease before writes), and per-connector circuit breakers.
- **Defense-in-Depth & Ops Console:** Sandboxed AST policy engine, reversible PII vault, Unicode injection detectors, deterministic control-plane test & eval harness (`MockLLM`), and a Next.js Console / HITL Inbox / Trace UI.

<sub>`Python 3.12` · `FastAPI` · `PostgreSQL / pgvector` · `Next.js` · `TypeScript` · `Docker` · `pytest`</sub>

<details>
<summary>📸 Preview the OpsPilot Ops & Observability Dashboard</summary>
<br />
<a href="https://github.com/anphn3/opspilot-fde">
  <img src="https://raw.githubusercontent.com/anphn3/opspilot-fde/main/docs/assets/01-live-console.png" alt="OpsPilot Live Agent Console" width="100%" />
</a>
</details>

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
