# Nawaraj Paudel, PhD

### AI Software & Systems Architect · Agentic AI Platforms · AI/ML Technical Leader

I design AI systems that hold up in production: LLM tool-calling and Model Context Protocol (MCP) agents, multi-agent orchestration, and the governed data foundations they depend on. Today I'm a **Sr. Principal AI/ML Engineer at Northrop Grumman**, taking AI decision-support platforms from prototype to production for thousands of users. Before that I led a 15-person AI team at **PwC** serving four S&P 500 financial institutions. PhD in Physics, Florida State University. U.S. Citizen.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-nawarajpaudel-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nawarajpaudel)
[![Email](https://img.shields.io/badge/Email-newking9088%40gmail.com-555?style=flat&logo=gmail&logoColor=white)](mailto:newking9088@gmail.com)
[![Publications](https://img.shields.io/badge/Publications-Physical_Review_Materials-2f6f9f?style=flat)](https://doi.org/10.1103/PhysRevMaterials.8.084801)

---

## 🧭 How I build AI systems

```mermaid
flowchart LR
    A[Messy enterprise data] --> B[Governed, validated data products]
    B --> C[Agents and tools<br/>LLM tool-calling · MCP]
    C --> D[Evaluation before rollout<br/>open-weight vs. closed models]
    D --> E[Human-in-the-loop checkpoints]
    E --> F[GitOps delivery<br/>Kubernetes · OpenShift]
    F -->|feedback and monitoring| B
```

- **Data first.** Most AI failures are data failures. I make data dependable before building on it.
- **Measure before shipping.** Models are compared side by side on the task, not chosen by reputation.
- **People stay in control.** Agents propose; reviewers approve where decisions carry risk.
- **Standards that scale.** Reusable delivery templates and architecture reviews let many teams ship the same way.

---

## 🚀 Featured work

### 🛡️ [Agentic Risk & Control Assessment Platform](https://github.com/newking9088/risk_control_assessment_agentic_solution) · [Infrastructure as code](https://github.com/newking9088/risk_control_assessment_agentic_solution_iac)
**Problem:** Risk and control assessments in financial services are spreadsheet-driven, slow and inconsistent between analysts.
**Built:** A reference implementation of an AI-assisted assessment platform: a guided seven-step workflow (identify risks, rate inherent risk, evaluate controls, rate residual risk, export the register) with LLM assistance streamed throughout, semantic matching of risks to a controls library (pgvector, FAISS), and role-based access. Its companion repository provisions the Azure platform with Terraform across dev, QA, stage and prod, with OIDC-federated GitHub Actions plan/apply pipelines.

```mermaid
flowchart LR
    U[Analyst] --> FE[React wizard]
    FE --> API[FastAPI<br/>streaming LLM assist]
    API --> V[(PostgreSQL + pgvector<br/>taxonomy · controls)]
    API --> LLM[OpenAI-compatible model]
    FE --> AU[Auth service<br/>roles]
    IAC[Terraform · 4 environments<br/>OIDC GitHub Actions] -.provisions.-> API
```

**Stack:** React 18, FastAPI, PostgreSQL 16 + pgvector, Redis, Terraform on Azure. Built with sample data only.

### 🦷 [Dental Insurance Verification AI Agent](https://github.com/newking9088/dental_office_ai_agent)
**Problem:** Front-desk staff spend minutes per call verifying insurance eligibility, and eligibility errors drive claim denials.
**Built:** An autonomous voice agent that holds the verification call, transcribes it and extracts the benefits data, combining Gemini language models with speech-to-text and text-to-speech. Led a five-person team.
**Result:** Cut verification time by 10 minutes per transaction. · [Write-up](https://nycdatascience.com/blog/student-works/the-smart-solution-to-health-insurance-verification-ai-powered-intelligence/)

### 🏗️ [Retail Analytics Medallion Pipeline on Databricks](https://github.com/newking9088/retail-medallion-pipeline-databricks)
**Problem:** Analysts need trusted, query-ready tables from raw transactional data.
**Built:** A Bronze → Silver → Gold pipeline with Delta Lake, Unity Catalog and streaming tables, 17 data-quality expectations and change-data capture.

```mermaid
flowchart LR
    S[(8 source tables)] --> B[Bronze<br/>append-only streaming<br/>audit columns]
    B --> SV[Silver<br/>17 data-quality rules<br/>SCD Type 1 CDC]
    SV --> G[Gold<br/>revenue · customer · product marts]
```

**Result:** Processes 43+ million records as one orchestrated, multi-task job.

### 🧠 [LLM Fine-Tuning, RAG and Evaluation Framework](https://github.com/newking9088/gpt_llama_rag_fine_tuning_classification)
Fine-tuning Llama-3 8B, BERT and FLAN-T5, knowledge distillation, a RAG chatbot over a vector database, and evaluation methods for generative output. The groundwork for choosing models on evidence.

### 🔋 [Battery Intelligence and Analysis Automation](https://github.com/newking9088/Battery-Intelligence-and-Automation)
Automated battery-test analysis on AWS (Redshift, QuickSight, Grafana), cutting weekly analysis from 40 hours to 2 and saving $85K a year; early-failure detection within the first 100 cycles reduced testing costs by $500K a year. Shared in redacted form.

### 🏠 [Real Estate Valuation and Recommendation Pipeline](https://github.com/newking9088/real_estate_cost_estimation_and_property_recommendation) · 🛍️ [Sentiment-Enhanced Product Recommendations](https://github.com/newking9088/product_recommendation_nlp_roberta_vader)
End-to-end ML pipelines: an ensemble property-valuation model with a nearest-neighbor recommender, and a RoBERTa vs. VADER sentiment comparison that improved recommendation accuracy by 17% over rating-based ranking.

---

## 🧰 Toolbox

| Area | Tools |
|---|---|
| **Agentic & generative AI** | LLM tool-calling, MCP, multi-agent orchestration, LangGraph, LangChain, OpenAI SDK, LiteLLM, RAG, Azure OpenAI, Ollama, Gemini |
| **Platforms & delivery** | Kubernetes, OpenShift, Helm, ArgoCD, GitOps, GitHub Actions, Terraform, Docker, AWS, Azure |
| **Software** | Python, TypeScript, React, FastAPI, REST, GraphQL, SQL |
| **Data** | Databricks, PySpark, Delta Lake, Unity Catalog, PostgreSQL, pgvector, Redis, Snowflake, Redshift |
| **Machine learning** | PyTorch, TensorFlow, scikit-learn, AutoGluon, MLflow, MLOps, NLP, computer vision, time series |

---

## 🔬 Research

- **First author:** "Influence of Nb alloying on Nb recrystallization and the upper critical field of Nb₃Sn," *Physical Review Materials* 8, 084801 (2024). [Paper](https://doi.org/10.1103/PhysRevMaterials.8.084801)
- **Co-author:** "Ta, Ti and Hf effects on Nb₃Sn high-field performance," *Superconductor Science and Technology* 32, 124003 (2019). [arXiv](https://arxiv.org/abs/1908.07548)
- Led a deep-learning computer-vision initiative on electron microscope images at the National High Magnetic Field Laboratory, funded by the U.S. Department of Energy.

---

## 🤝 Let's talk

Open to conversations about **AI architecture, agentic systems and technical leadership roles**. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/nawarajpaudel) or [email](mailto:newking9088@gmail.com).
