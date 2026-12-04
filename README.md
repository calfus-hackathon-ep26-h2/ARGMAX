<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
  <img alt="Litmus" src="docs/assets/logo-light.svg" width="380">
</picture>

**From raw structured data to validated datasets, insights and forecasting models, with controlled disclosure and human review at every stage.**

[![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/orchestration-LangGraph-1C3C3C)](https://github.com/langchain-ai/langgraph)
[![Status](https://img.shields.io/badge/status-early%20development-orange)](docs/ROADMAP.md)

[Architecture](docs/ARCHITECTURE.md) · [Workflow](docs/WORKFLOW.md) · [Machine Learning](docs/ML.md) · [Privacy](docs/PRIVACY.md) · [Integrations](docs/INTEGRATIONS.md) · [Roadmap](docs/ROADMAP.md)

</div>

---

> [!NOTE]
> Litmus is in early development as part of a 36-hour hackathon. The documents in this repository describe the agreed product direction and planned design. No integration, security or performance tests have been run yet.

## Why Litmus

Data preparation, analytics and AutoML tools already exist. Litmus combines them in a single governed workflow:

- **Task-aware data preparation.** Uploaded tables become a validated Gold dataset built for the stated objective, with verification receipts for each step.
- **Evidence-grounded analysis.** Every finding links to the local computation that produced it, or is marked as a hypothesis.
- **Leakage-aware modelling.** Temporal controls apply during Gold construction, feature computation, validation and model selection, not as one scan at the end.
- **Controlled disclosure.** Original values stay in an isolated data plane. LLMs, web search and chat tools receive only aliases and approved summaries.
- **Human control.** Every meaningful stage ends in a review, and reviewers can approve, revise, roll back or stop.

## Capabilities

| Capability | What it delivers |
|---|---|
| **Prepare** | Turns 2–4 CSV or Excel tables into a validated, versioned Gold dataset and a repeatable transformation plan. |
| **Analyze** | Profiles data quality, distributions, relationships and temporal patterns, and produces an evidence-linked report. |
| **Model** | Compares seasonal-naive, statistical and lag-regression forecasting models, plus a feature-led follow-up experiment. |
| **Protect** | Applies policy-mediated disclosure, network isolation, payload auditing and canary testing across the whole workflow. |

Users can stop after any capability, or start from an existing Gold dataset.

## How it works

```mermaid
flowchart LR
    U["User + files"] --> C["Context"]
    C --> P["Prepare<br/>Bronze → Silver → Gold"]
    P --> A["Analyze"]
    A --> M["Model"]
    M --> D["Deliver"]
    P -. review .-> H(("Human"))
    A -. review .-> H
    M -. review .-> H
```

Litmus runs as two services:

- **Agent Service.** LangGraph owns the workflow, planning, checkpoints, approvals and the outbound policy gate.
- **Private Data Service.** Ingestion, transformations, verification and ML training run here, on original data, with no unrestricted internet access.

See [Architecture](docs/ARCHITECTURE.md) for the full design.

## Getting started

> [!IMPORTANT]
> The implementation has not started yet. The commands below show the intended developer experience and will change once the code exists.

```bash
git clone <repository-url> litmus && cd litmus

# Install dependencies (Python 3.11 or 3.12)
pip install -e .

# Start the private data service and the agent service
litmus data-service start
litmus agent-service start

# Open the review UI
streamlit run app/main.py
```

Use public or synthetic datasets only. Litmus must not be run on client data during this phase.

## Tech stack

| Layer | Core libraries |
|---|---|
| Data | DuckDB, Polars / Pandas, PyArrow, python-calamine, Pandera |
| Machine learning | scikit-learn, LightGBM, StatsForecast, MLForecast |
| Orchestration and API | LangGraph, Pydantic, FastAPI, SQLite |
| Interface | Streamlit, Plotly |
| Platform | AWS EC2, AWS Bedrock, Aetherion, Memsy |

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Services, trust boundary, execution model, tool registry, storage |
| [Workflow](docs/WORKFLOW.md) | Stage contracts, Bronze → Silver → Gold, analysis, human review |
| [Machine Learning](docs/ML.md) | Forecasting experiments, dynamic features, leakage controls |
| [Privacy](docs/PRIVACY.md) | Privacy Shield, disclosure rules, enforcement, threat model |
| [Integrations](docs/INTEGRATIONS.md) | Aetherion chats, Memsy learning, web research, MCP tools |
| [Roadmap](docs/ROADMAP.md) | P0 and P1 scope, acceptance tests, open decisions |
| [Hackathon plan](docs/HACKATHON_PLAN.md) | 36-hour schedule, infrastructure, costs, demo script |

## Related work

Litmus overlaps with Databricks Lakeflow, dbt, DataRobot, Featuretools, AutoGluon Assistant and AI Data Science Team. It does not claim exclusivity or better performance. Its focus is a single governed journey from raw files to models, with controlled disclosure, verification and reproducibility.

## License

A license has not been chosen yet.
