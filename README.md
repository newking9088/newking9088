<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img src="./assets/header-light.svg" alt="Nawaraj Paudel, PhD. Senior Principal AI/ML Engineer." width="100%">
</picture>

<br>

[![Portfolio](https://img.shields.io/badge/Portfolio-newking9088.github.io-1f2328?style=flat&logo=githubpages&logoColor=white)](https://newking9088.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nawarajpaudel-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nawarajpaudel)
[![Email](https://img.shields.io/badge/Email-newking9088%40gmail.com-555?style=flat&logo=gmail&logoColor=white)](mailto:newking9088@gmail.com)
[![Publications](https://img.shields.io/badge/Publications-Physical_Review_Materials-2f6f9f?style=flat)](https://doi.org/10.1103/PhysRevMaterials.8.084801)

</div>

<br>

I am responsible for the architecture of AI decision-support systems that
engineers rely on to make design choices: the data underneath them, the rules
and models that produce an answer, the controls on who can change those rules,
and the delivery path to production. I am a Senior Principal AI/ML Engineer at
Northrop Grumman, where the systems I lead serve about 1,000 users. The first
phase went from prototype to production in six months, with an estimated $5M+ a
year in cost savings. Before that I led a 15-person AI team at PwC that delivered
for four S&P 500 financial institutions. U.S. citizen.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg">
  <img src="./assets/metrics-light.svg" alt="Led a 15-person AI team at PwC; served four S&P 500 financial institutions; systems used by about 1,000 users; PhD in Physics, Florida State University." width="100%">
</picture>

## How I lead a program

Before any build, I put four questions to executives and to the people who will
use the work, and each answer is written down.

| Question | What it fixes |
|---|---|
| What decision are we changing, and for whom? | A problem statement and a list of non-goals |
| Who uses it, and what gets in their way today? | What the first release must do, and what is parked |
| What can we commit to with this data, these people, and this time? | A first release with clear edges and named dependencies |
| How will we know it is worth keeping? | An owner, a measure, and a stop rule |

Some requests need a rule, a report, or a process change instead of a model, and
I say so. If the data is not owned, current, or traceable, we fix it first.
[How I lead an AI program](https://newking9088.github.io/work/request-to-workable-solution/)

## How I work with teams

- The people who understand the data and the people who own the decision often
  see AI differently. Shared definitions, recorded decisions, and clear
  approvers let them move together.
- My architecture, delivery templates, and reviews are used by 10+ teams across
  5+ programs, and I mentor engineers.
- I start with one or two domains where the pain is already felt. Demand decides
  what comes next.

## Decisions you can check

These come from [email-triage-agent](https://github.com/newking9088/email-triage-agent),
a personal project that started from LangChain's LangGraph course. I extended it
with production concerns in mind. All its email is fictional.

| Decision | Instead of | Evidence and limit |
|---|---|---|
| [A fixed workflow](https://github.com/newking9088/email-triage-agent/blob/main/docs/decisions/0001-workflow-not-autonomous-agent.md) | An agent that chooses its own tools | An email can change a draft's wording, but not which actions exist |
| [A separate guard that screens each email](https://github.com/newking9088/email-triage-agent/blob/main/docs/decisions/0005-separate-guard.md) | Better prompts alone | Risky email held for review went from 61% to 100% on emails written for the project; new attacks can still pass |
| [A judge that checks each claim](https://github.com/newking9088/email-triage-agent/blob/main/docs/decisions/0013-claim-by-claim-judge.md) | One verdict per reply | Agreement rose from 64% to 88% on the replies used for tuning; not yet validated |

To see how I plan and ship, follow one change from
[issue](https://github.com/newking9088/email-triage-agent/issues/27) to
[pull request](https://github.com/newking9088/email-triage-agent/pull/28) to
[release](https://github.com/newking9088/email-triage-agent/releases/tag/v0.1.2).

## Positions I hold as an architect

<table>
<tr>
<td width="50%" valign="top">

**Data before models**

Most enterprise AI failures are data failures that show up in the model. I
make data correct and traceable first, and keep missing data missing: a blank
field is not a "no", and a value is never borrowed from a similar record.

</td>
<td width="50%" valign="top">

**Models explain, code decides**

A model is chosen by evaluation on the task it will do. It plans and explains;
ordinary code queries governed data and owns every recorded decision. A model
never writes a classification.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Rules get the controls code gets**

A named author, an independent approver, impact analysis before approval, and
an audit trail that cannot be edited.

</td>
<td width="50%" valign="top">

**Built to outlast the first use case**

Clear contracts between components, one home for each concern, and templates
that let other teams deliver the same way.

</td>
</tr>
</table>

## How I design a governed decision system

The systems I build answer one question for engineers: which option should I
use, and why. Source records are usually incomplete and sometimes wrong, the
supporting evidence sits in other systems, and every answer has to trace back
to that evidence.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "14px", "primaryColor": "#ffffff", "primaryBorderColor": "#0969da", "primaryTextColor": "#1f2328", "lineColor": "#8c959f", "clusterBkg": "#f6f8fa", "clusterBorder": "#d0d7de", "edgeLabelBackground": "#ffffff"}}}%%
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

| Layer | Design |
|---|---|
| **Cleaning** | A copy of the source data is cleaned against a knowledge base built only from primary sources and reviewed by subject-matter experts. The system of record is never written. A repair with one reading is applied and counted; one that needs judgment goes to a data steward with the evidence. |
| **Publication** | Evidence from other systems joins at the final build, the decision rules run, and one validated data product is published per domain. A failed build publishes nothing. |
| **Serving** | The application only reads a snapshot pinned to one data version, published atomically after validation. An invalid or oversized candidate is rejected, never sampled, and the last good snapshot stays in service. |
| **Rules** | One rule engine on versioned decision tables runs in both the pipeline and the application, so what a user sees is what the data holds. |
| **Governance** | A rule change carries impact analysis and must pass golden cases before submission. A different person approves it, and promotion appends to an event log both sides read. |
| **Assistant** | An open-weight model hosted in-house turns a question into a query and explains the result; code runs the query against governed fields. At capacity it says so rather than degrading every answer. |
| **Extension** | New domains plug in as modules with their own vocabulary and rules. Shared code never branches on a domain name. |
| **Delivery** | GitOps to Kubernetes. Images are built once and deployed by digest, one registry file drives every CI path, and production has a single promotion workflow. |

### Decisions that shape it

| Decision | Instead of | Reason |
|---|---|---|
| Compute decisions in the pipeline and store them with the data | Computing them at request time | Queries stay fast, and the screen shows exactly what the data holds |
| One rule engine shared by pipeline and application | Two implementations kept in step by tests | A result cannot differ between the two |
| Promoted rules live in an append-only event log | A mutable rules table | The audit trail exists by construction, with no write conflicts |
| Reads pinned to a data version; candidate, validate, publish | Reading the latest table | No half-published or mixed state is ever served |
| The model never runs a query or writes a decision | Letting the model write SQL | Answers stay grounded in governed data and every decision has an owner |

## Selected work

#### [LineageOps](https://github.com/newking9088/LineageOps-Deep-Agent)
An early warning for parts shortages on an assembly line. Code computes which
operations a late part will block, and a model extracts claims from supplier
messages. An agent investigates and proposes a recovery action, which is
recorded only after a person with the right role approves it. The data sits
behind separate MCP servers that check the person and the program on every
call, and an audit log records each tool call and approval. In simulation,
reading supplier messages gave about 9 more days of warning than planning data
alone, at a 15% false-alert target. The
[comparison](https://github.com/newking9088/LineageOps-Deep-Agent/blob/main/docs/comparison.md)
includes the errors found along the way. It does not yet test whether the agent
beats a simpler approach. A personal project on made-up data, with no employer
data.

**LangChain Deep Agents · MCP · Python**

#### [Agentic risk and control assessment platform](https://github.com/newking9088/risk_control_assessment_agentic_solution) · [infrastructure](https://github.com/newking9088/risk_control_assessment_agentic_solution_iac)
A fraud risk and control assessment platform for any industry; sample packs
ship for banking, e-commerce and insurance. A guided seven-step workflow takes
a business-process document through a questionnaire, risk identification,
inherent rating, control evaluation and residual rating to an exported
register. The design stance: the LLM classifies and explains, deterministic
matrices produce every rating, a flag sends model-versus-evidence conflicts
to a person, and tenant isolation is enforced in Postgres row-level security.
The repository documents the architecture, the AI design with its known
limitations, and the decision records. Its companion repository provisions
the Azure platform with Terraform across four environments, with
OIDC-federated plan and apply pipelines. Built on synthetic data.

**React · FastAPI · PostgreSQL with RLS · Terraform on Azure**

<table>
<tr>
<td width="50%" valign="top">

#### [Retail medallion pipeline](https://github.com/newking9088/retail-medallion-pipeline-databricks)
Bronze, silver and gold layers on Delta Lake and Unity Catalog with streaming
tables, 17 data-quality expectations and change-data capture.

**43M+ records** in one orchestrated job

</td>
<td width="50%" valign="top">

#### [Battery test analytics](https://github.com/newking9088/Battery-Intelligence-and-Automation)
Automated analysis on AWS, with early-failure detection inside the first 100
cycles. Shared in redacted form.

**40 h to 2 h** weekly analysis · **$85K** and **$500K** a year saved

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Insurance verification voice agent](https://github.com/newking9088/dental_office_ai_agent)
Led a team of five building an agent that places the eligibility call,
transcribes it and extracts the benefits.
([write-up](https://nycdatascience.com/blog/student-works/the-smart-solution-to-health-insurance-verification-ai-powered-intelligence/))

**10 minutes** saved per verification

</td>
<td width="50%" valign="top">

#### [LLM fine-tuning, retrieval and evaluation](https://github.com/newking9088/gpt_llama_rag_fine_tuning_classification)
Fine-tuning, knowledge distillation, retrieval over a vector store, and
evaluation of generated output.

**Llama-3 8B · BERT · FLAN-T5**

</td>
</tr>
</table>

Also: [property valuation and recommendation](https://github.com/newking9088/real_estate_cost_estimation_and_property_recommendation)
and [sentiment-aware product recommendation](https://github.com/newking9088/product_recommendation_nlp_roberta_vader)
(17% more accurate than rating-based ranking).

## Research

PhD in Physics, Florida State University. Deep-learning computer vision on
electron microscope images at the National High Magnetic Field Laboratory,
funded by the U.S. Department of Energy.

- **First author.** "Influence of Nb alloying on Nb recrystallization and the
  upper critical field of Nb₃Sn," *Physical Review Materials* 8, 084801
  (2024). [Paper](https://doi.org/10.1103/PhysRevMaterials.8.084801)
- **Co-author.** "Ta, Ti and Hf effects on Nb₃Sn high-field performance,"
  *Superconductor Science and Technology* 32, 124003 (2019).
  [arXiv](https://arxiv.org/abs/1908.07548)

## Working range

<table>
<tr><td><b>AI systems</b></td><td><img src="https://img.shields.io/badge/LLM_tool_calling-24292f?style=flat-square" alt="LLM tool calling"> <img src="https://img.shields.io/badge/MCP-24292f?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/LangGraph-24292f?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph"> <img src="https://img.shields.io/badge/RAG-24292f?style=flat-square" alt="RAG"> <img src="https://img.shields.io/badge/Model_evaluation-24292f?style=flat-square" alt="Model evaluation"> <img src="https://img.shields.io/badge/vLLM-24292f?style=flat-square" alt="vLLM"></td></tr>
<tr><td><b>Data</b></td><td><img src="https://img.shields.io/badge/Databricks-24292f?style=flat-square&logo=databricks&logoColor=white" alt="Databricks"> <img src="https://img.shields.io/badge/Spark-24292f?style=flat-square&logo=apachespark&logoColor=white" alt="Spark"> <img src="https://img.shields.io/badge/Delta_Lake-24292f?style=flat-square&logo=delta&logoColor=white" alt="Delta Lake"> <img src="https://img.shields.io/badge/Snowflake-24292f?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Redis-24292f?style=flat-square&logo=redis&logoColor=white" alt="Redis"></td></tr>
<tr><td><b>Delivery</b></td><td><img src="https://img.shields.io/badge/Kubernetes-24292f?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes"> <img src="https://img.shields.io/badge/OpenShift-24292f?style=flat-square&logo=redhatopenshift&logoColor=white" alt="OpenShift"> <img src="https://img.shields.io/badge/Helm-24292f?style=flat-square&logo=helm&logoColor=white" alt="Helm"> <img src="https://img.shields.io/badge/Argo_CD-24292f?style=flat-square&logo=argo&logoColor=white" alt="Argo CD"> <img src="https://img.shields.io/badge/GitHub_Actions-24292f?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Terraform-24292f?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"> <img src="https://img.shields.io/badge/AWS-24292f?style=flat-square" alt="AWS"> <img src="https://img.shields.io/badge/Azure-24292f?style=flat-square" alt="Azure"></td></tr>
<tr><td><b>Software</b></td><td><img src="https://img.shields.io/badge/Python-24292f?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/TypeScript-24292f?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/React-24292f?style=flat-square&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/FastAPI-24292f?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/SQL-24292f?style=flat-square" alt="SQL"></td></tr>
<tr><td><b>ML</b></td><td><img src="https://img.shields.io/badge/PyTorch-24292f?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/TensorFlow-24292f?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"> <img src="https://img.shields.io/badge/scikit--learn-24292f?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"> <img src="https://img.shields.io/badge/MLflow-24292f?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"></td></tr>
</table>
