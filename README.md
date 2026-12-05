# Nawaraj Paudel, PhD

Senior Principal AI/ML Engineer, Northrop Grumman

I am responsible for the architecture of AI decision-support systems that
engineers rely on to make design choices: the data underneath them, the rules
and models that produce an answer, the controls on who can change those rules,
and the delivery path to production. The systems I build serve thousands of
users.

Before Northrop Grumman I led a 15-person AI team at PwC that delivered for
four S&P 500 financial institutions. I hold a PhD in physics from Florida State
University. U.S. citizen.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-nawarajpaudel-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nawarajpaudel)
[![Email](https://img.shields.io/badge/Email-newking9088%40gmail.com-555?style=flat&logo=gmail&logoColor=white)](mailto:newking9088@gmail.com)
[![Publications](https://img.shields.io/badge/Publications-Physical_Review_Materials-2f6f9f?style=flat)](https://doi.org/10.1103/PhysRevMaterials.8.084801)

## Positions I hold as an architect

Most enterprise AI failures are data failures that show up in the model. I
make the data correct and traceable before anything is built on it, and I
keep missing data missing. A blank field is not a "no", and a value is never
borrowed from a similar record.

A model is chosen by evaluation on the task it will do. The model plans and
explains; ordinary code queries governed data and owns every decision that is
recorded. A model never writes a classification.

Rules that decide outcomes get the controls we give code: a named author, an
independent approver, impact analysis before approval and an audit trail that
cannot be edited.

An architecture has to outlast its first use case. I define the contracts
between components, give each concern one home, and leave templates that let
other teams deliver the same way.

## How I design a governed decision system

The systems I build answer one kind of question for engineers: which option
should I use, and why. The source records are usually incomplete and
sometimes wrong, the supporting evidence sits in several other systems, and
every answer has to trace back to that evidence. The pattern below is how I
design for that.

```mermaid
flowchart LR
    subgraph Sources
        REC[System of record]
        EV1[Usage evidence]
        EV2[Market evidence]
    end
    KB[(Verified knowledge base<br/>primary sources,<br/>expert reviewed)]
    PIPE[Pipelines<br/>clean, join, classify]
    PUB[(Validated, versioned<br/>published data)]
    APP[Read-only application<br/>search, review, assistant]
    LOG[(Rule event log<br/>maker/checker)]

    REC --> PIPE
    EV1 --> PIPE
    EV2 --> PIPE
    KB --> PIPE
    PIPE --> PUB --> APP
    APP -- promoted rule --> LOG --> PIPE
```

How it works:

- Pipelines clean a copy of the source data against a knowledge base built
  only from primary sources and reviewed by subject-matter experts. The system
  of record is never written. A repair with one possible reading is applied
  and counted; a repair that needs a judgment goes to a data steward with the
  evidence.
- Evidence from other systems joins at the final build, the decision rules
  run, and one validated data product is published per domain. A failed build
  publishes nothing.
- The application only reads. It serves a snapshot pinned to one data
  version, published atomically after validation. An invalid or oversized
  candidate is rejected, never sampled, and the last good snapshot stays in
  service.
- One rule engine, built on versioned decision tables, runs in both the
  pipeline and the application, so the result a user sees is the result the
  data holds.
- A rule change carries impact analysis and must pass a set of golden cases
  before it can be submitted. A different person approves it. Promotion
  appends to an event log that the application and the pipeline both read,
  which makes the audit trail a property of the design.
- The assistant runs on an open-weight model hosted in-house. It turns a
  question into a query and explains the result; code runs the query against
  governed fields. When capacity is full it says so rather than degrading
  every user's answer.
- New domains plug in as modules with their own vocabulary and rules. Shared
  code never branches on a domain name.
- Delivery is GitOps to Kubernetes. Images are built once and deployed by
  digest, one registry file drives every CI path, and production has a single
  promotion workflow.

Decisions that shape it:

| Decision | Reason |
|---|---|
| Decisions are computed in the pipeline and stored with the data | Queries stay fast, and the screen shows exactly what the data holds |
| One rule engine shared by pipeline and application | A result cannot differ between the two |
| Promoted rules live in an append-only event log | The audit trail exists by construction, with no write conflicts |
| Reads pinned to a data version; candidate, validate, publish | No half-published or mixed state is ever served |
| The model never runs a query or writes a decision | Answers stay grounded in governed data and every decision has an owner |

## Other work

- [Retail medallion pipeline on Databricks](https://github.com/newking9088/retail-medallion-pipeline-databricks).
  Bronze, silver and gold layers on Delta Lake and Unity Catalog with
  streaming tables, 17 data-quality expectations and change-data capture.
  Processes more than 43 million records as one orchestrated job.
- [Battery test analytics](https://github.com/newking9088/Battery-Intelligence-and-Automation).
  Automated analysis on AWS cut weekly effort from 40 hours to 2, saving $85K
  a year. Detecting early failures within the first 100 cycles reduced testing
  costs by $500K a year. Shared in redacted form.
- [Insurance verification voice agent](https://github.com/newking9088/dental_office_ai_agent).
  Led a team of five building an agent that places the eligibility call,
  transcribes it and extracts the benefits. It saved 10 minutes per
  verification.
  ([write-up](https://nycdatascience.com/blog/student-works/the-smart-solution-to-health-insurance-verification-ai-powered-intelligence/))
- [LLM fine-tuning, retrieval and evaluation](https://github.com/newking9088/gpt_llama_rag_fine_tuning_classification).
  Fine-tuning Llama-3 8B, BERT and FLAN-T5, knowledge distillation, retrieval
  over a vector store, and methods for evaluating generated output.
- [Property valuation and recommendation](https://github.com/newking9088/real_estate_cost_estimation_and_property_recommendation)
  and [sentiment-aware product recommendation](https://github.com/newking9088/product_recommendation_nlp_roberta_vader),
  which improved recommendation accuracy by 17% over rating-based ranking.

## Research

- First author. "Influence of Nb alloying on Nb recrystallization and the
  upper critical field of Nb₃Sn," *Physical Review Materials* 8, 084801
  (2024). [Paper](https://doi.org/10.1103/PhysRevMaterials.8.084801)
- Co-author. "Ta, Ti and Hf effects on Nb₃Sn high-field performance,"
  *Superconductor Science and Technology* 32, 124003 (2019).
  [arXiv](https://arxiv.org/abs/1908.07548)
- Led a deep-learning computer-vision effort on electron microscope images at
  the National High Magnetic Field Laboratory, funded by the U.S. Department
  of Energy.

## Working range

Agent and LLM systems (tool calling, MCP, multi-agent orchestration, LangGraph,
retrieval, model evaluation, open-weight model serving); data platforms
(Databricks, Spark, Delta Lake, Unity Catalog, Snowflake, Redshift, PostgreSQL,
Redis); delivery (Kubernetes, OpenShift, Helm, ArgoCD, GitHub Actions,
Terraform, AWS, Azure); software (Python, TypeScript, React, FastAPI, SQL);
machine learning (PyTorch, TensorFlow, scikit-learn, MLflow).
