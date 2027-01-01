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

I set the direction for AI systems that support consequential decisions. I am a
Senior Principal AI/ML Engineer at Northrop Grumman, where the systems I lead
serve about 1,000 users, with an estimated $5M+ a year in cost savings. Before
that I led a 15-person AI team at PwC that delivered for four S&P 500 financial
institutions. U.S. citizen.

One rule runs through every project below: the model reads and explains, code
decides, a person approves, and the result is measured. In my public work I
publish the evidence and the limits.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg">
  <img src="./assets/metrics-light.svg" alt="Led a 15-person AI team at PwC; served four S&P 500 financial institutions; systems used by about 1,000 users; PhD in Physics, Florida State University." width="100%">
</picture>

## What I am responsible for

| Area | What I do |
|---|---|
| **Direction** | I set AI architecture standards and the roadmap. More than 10 teams in more than 5 programs build on this work. |
| **Decisions with leaders** | I brief executives on what to build, what to stop, and what each choice costs. |
| **Design authority** | I lead technical design reviews, as I also did at PwC. |
| **Delivery** | I took the first phase of a decision-support system from prototype to production in six months. |
| **People** | I mentor a principal data scientist. Before this, I led a 15-person AI team at PwC. |
| **Scientific rigor** | I choose models by measuring them on the task, and I state the limits with the result. |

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
I say so. If the data is not owned, current, or traceable, we fix it first. I
start with one or two domains where the pain is already felt, and demand decides
what comes next. [How I lead an AI program](https://newking9088.github.io/work/request-to-workable-solution/)

## Agentic systems

Personal projects on made-up data, except the insurance agent, which a team
built with an industry partner.

#### 1. [Risk and control assessment platform](https://github.com/newking9088/risk_control_assessment_agentic_solution)

It turns a business-process document into a rated risk register in seven
reviewed steps. The model answers 96 questions in two passes and picks from
fixed labels. Code looks up every rating, so the same labels always give the
same rating. When the model and the evidence disagree, a person is asked to
review. The database itself keeps each tenant's data apart, and tests check it.

**Limit:** the quality of the model's suggestions is not measured yet, and
changes are not yet written to the audit log.
[Design and limits](https://github.com/newking9088/risk_control_assessment_agentic_solution/blob/main/docs/AI_DESIGN.md)

**React · FastAPI · PostgreSQL row-level security**

#### 2. [Its Azure infrastructure](https://github.com/newking9088/risk_control_assessment_agentic_solution_iac)

One Terraform module serves four environments. Services are off by default,
firewalls deny by default, and services are reached through private endpoints.
Anyone can run every check without a cloud account.

**Limit:** validated and tested, but never applied to a real subscription.

**Terraform · Azure · Trivy**

#### 3. [LineageOps](https://github.com/newking9088/LineageOps-Deep-Agent)

An early warning for parts shortages on an assembly line, and a test of whether
an agent is worth its cost. In simulation, reading supplier messages gave about
[9 more days of warning](https://github.com/newking9088/LineageOps-Deep-Agent/blob/main/docs/comparison.md) than planning data
alone, at a 15% false-alert target. A second test compared ways of listing the
coming line stops:

| Approach | Coming stops found |
|---|---|
| Fixed extraction pass, one model step | **85%** |
| Planning data, no model | 75% |
| Redesigned agent, lookups moved into code | 68% |
| One agent | 51% |
| Planner with subagents | 38% |

The [agents lost, and the repository says why](https://github.com/newking9088/LineageOps-Deep-Agent/blob/main/docs/agent-comparison.md).
The data sits behind shared MCP servers that check the person and the program on
every call, and an action is recorded only after a person approves it.

**Limit:** invented data, one model, and 40 questions. The redesigned agent was
tested on questions whose earlier results were already known. Not deployed.

**LangChain Deep Agents · MCP · Python**

#### 4. [Email triage](https://github.com/newking9088/email-triage-agent)

It classifies support email, drafts replies, and holds them for a person to
approve. I chose a fixed workflow over an agent, because an email is untrusted
text and should not be able to pick an action. A separate guard raised the share
of risky email held for a person from 61% to 100%. The design is recorded in 13
decision records.

**Limit:** the emails were written for this project, and new attacks can still
pass.

**LangGraph · FastAPI · Postgres**

#### 5. [Insurance verification voice agent](https://github.com/newking9088/dental_office_ai_agent)

I led a team of five on a prototype that holds an eligibility conversation by
voice and records 17 coverage fields. Code holds the order of questions, and the
model only reads the answers.
([write-up](https://nycdatascience.com/blog/student-works/the-smart-solution-to-health-insurance-verification-ai-powered-intelligence/))

**Limit:** it uses a local microphone, not a phone line, and its accuracy is not
measured.

**Gemini · Whisper · FAISS**

## Machine learning and data

| Project | What it shows | Result and limit |
|---|---|---|
| [Customer ranking](https://github.com/newking9088/marketing_campaign_customer_segmentation_classification) | Finding and correcting a flawed evaluation | On a random sample, 44% of subscribers are in the first 10% of calls, against 25% for a simple rule. On the latest calls the simple rule wins, so I would not deploy the model |
| [Battery test analytics](https://github.com/newking9088/Battery-Intelligence-and-Automation) | Turning test data into savings | Weekly analysis fell from 40 hours to 2, saving $85K a year. Finding failures early saved $500K a year in testing. Shared in redacted form |
| [Retail data pipeline](https://github.com/newking9088/retail-medallion-pipeline-databricks) | Data engineering with quality rules | More than 43 million records and 17 quality rules in one job. Public sample data |
| [Language model experiments](https://github.com/newking9088/gpt_llama_rag_fine_tuning_classification) | Hands-on range | Fine-tuning, distillation, and retrieval notebooks with Llama-3, BERT, and FLAN-T5. Experiments, not production models |

## Decisions you can check

| Decision | Instead of | Evidence and limit |
|---|---|---|
| [A fixed workflow](https://github.com/newking9088/email-triage-agent/blob/main/docs/decisions/0001-workflow-not-autonomous-agent.md) | An agent that chooses its own tools | An email can change a draft's wording, but not which actions exist |
| [A separate guard that screens each email](https://github.com/newking9088/email-triage-agent/blob/main/docs/decisions/0005-separate-guard.md) | Better prompts alone | Risky email held for review went from 61% to 100% on emails written for the project; new attacks can still pass |
| [A judge that checks each claim](https://github.com/newking9088/email-triage-agent/blob/main/docs/decisions/0013-claim-by-claim-judge.md) | One verdict per reply | Agreement rose from 64% to 88% on the replies used for tuning; not yet validated |
| [Shared MCP servers](https://github.com/newking9088/LineageOps-Deep-Agent/blob/main/docs/decisions/0002-shared-mcp-servers.md) | Tools built into one agent | Another agent can use the same data under the same access checks; tested on one computer only |
| [Fixed lookups in code](https://github.com/newking9088/LineageOps-Deep-Agent/blob/main/docs/decisions/0006-gather-in-code.md) | Subagents that decide what to look up | Runs with no answer fell from 16 and 27 to 2 of 80; planning data alone still found more stops |

To see how I plan and ship, follow one change from
[issue](https://github.com/newking9088/email-triage-agent/issues/27) to [pull request](https://github.com/newking9088/email-triage-agent/pull/28) to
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

The [case study](https://newking9088.github.io/work/governed-decision-system/) describes each layer and what happens when it fails.

### Decisions that shape it

| Decision | Instead of | Reason |
|---|---|---|
| Compute decisions in the pipeline and store them with the data | Computing them at request time | Queries stay fast, and the screen shows exactly what the data holds |
| One rule engine shared by pipeline and application | Two implementations kept in step by tests | A result cannot differ between the two |
| Promoted rules live in an append-only event log | A mutable rules table | The audit trail exists by construction, with no write conflicts |
| Reads pinned to a data version; candidate, validate, publish | Reading the latest table | No half-published or mixed state is ever served |
| The model never runs a query or writes a decision | Letting the model write SQL | Answers stay grounded in governed data and every decision has an owner |

## Research

PhD in Physics, Florida State University. Deep-learning computer vision on
electron microscope images at the National High Magnetic Field Laboratory,
funded by the U.S. Department of Energy. I also contributed to a research
proposal at the laboratory that was funded.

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
<tr><td><b>Measurement</b></td><td><img src="https://img.shields.io/badge/Experiment_design-24292f?style=flat-square" alt="Experiment design"> <img src="https://img.shields.io/badge/Held--out_tests-24292f?style=flat-square" alt="Held-out tests"> <img src="https://img.shields.io/badge/Confidence_intervals-24292f?style=flat-square" alt="Confidence intervals"> <img src="https://img.shields.io/badge/Baselines-24292f?style=flat-square" alt="Baselines"> <img src="https://img.shields.io/badge/Error_analysis-24292f?style=flat-square" alt="Error analysis"></td></tr>
</table>
