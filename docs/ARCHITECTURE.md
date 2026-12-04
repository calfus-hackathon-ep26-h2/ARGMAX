# Architecture

Litmus has two services, one governed data boundary and one workflow owner. Aetherion is a client of the Litmus API, not a second orchestrator.

## System overview

```mermaid
flowchart LR
    subgraph EXT["External services (policy-filtered)"]
        LLM["AWS Bedrock LLM"]
        WEB["Web search"]
        AE["Aetherion chats"]
        MEM["Memsy"]
    end

    subgraph AGENT["Agent Service"]
        LG["LangGraph workflow"]
        GATE["Outbound policy gate"]
        CK[("SQLite checkpoints + FTS5")]
        LG --- CK
        LG --> GATE
    end

    subgraph DATA["Private Data Service (no internet)"]
        ING["Ingestion + Data Cards"]
        OPS["Allowlisted operators"]
        VER["Independent verifier"]
        ML["ML training + evaluation"]
        STORE[("DuckDB + Parquet")]
        ING --> STORE
        OPS --> STORE
        ML --> STORE
        VER --> STORE
    end

    UI["Streamlit UI (authorized users)"]

    GATE --> LLM
    GATE --> WEB
    GATE --> AE
    GATE --> MEM
    LG <-- "typed jobs / safe results" --> DATA
    UI <-- "authorized data path" --> DATA
    UI <--> LG
```

## Service responsibilities

| Component | Responsibilities |
|---|---|
| Agent Service | Safe context, planning, workflow checkpoints, approvals, public research, audit, approved memory retrieval |
| Private Data Service | Ingestion, original values, exact profiling, operator execution, independent verification, ML, artifacts |
| Aetherion | Chat interface for monitoring runs, approving stages and querying past runs |
| Memsy | Store of approved, generalized lessons. It is not the source of truth for metrics or approvals |

Design rules:

- Raw uploads never pass through graph state or Aetherion.
- Data Service endpoints are never exposed directly to external tools.
- One disclosure policy engine is shared by both services. The Data Service builds safe results, and the Agent Service validates every outbound payload, including history, logs, search terms and memory events.

## Execution model

Litmus builds a complete sequential baseline first. The job contract stays the same when parallel execution is added.

| Version | Execution |
|---|---|
| P0: sequential | One worker, topological order, bounded retries, checkpoint after verification, no distributed queue |
| P1: parallel reasoning | LangGraph `Send` with reducers for independent scouts, research and feature hypotheses; start with 2–4 branches |
| P1: parallel compute | Bounded local queue, 2 jobs at first, with dependencies and barriers for joins and assembly |
| Future | Distributed scheduling, sized to measured bottlenecks rather than worker count |

Concurrency rules:

- Inputs are immutable versions, and each job writes to its own output directory.
- Artifacts are registered centrally, with a single writer for each database.
- Independent DuckDB processes never write to the same file.
- LLM concurrency and CPU workers are limited separately. On 8 vCPUs, at most two training jobs run at about 3 threads each.
- Tests confirm that serial and parallel runs produce equivalent output.

## Tool registry

Every tool, whether native Python, a reviewed self-hosted MCP server or a custom function, sits behind one interface.

```yaml
tool_id: train_model
backend: native_python
allowed_stage: model
dataset_version: GOLD_3
params: { model: lightgbm, split_id: SPLIT_1, feature_id: FE_2 }
job_id: RUN_01/MODEL/EXP_03
limits: { threads: 3, timeout_s: 180 }
output_policy: approved_validation_summary
result: { status: passed, artifact_id: MODEL_3, receipt_id: REC_9 }
```

Each registry entry defines:

- typed inputs and outputs
- the executor
- the stages and roles allowed to use it
- resource limits and dependencies
- a verification function
- a disclosure policy

The LLM proposes structured operators and parameters, and the graph selects an approved tool. External LLMs never bind directly to unrestricted tool results.

### Build versus reuse

| Litmus builds | Litmus reuses |
|---|---|
| Semantic Data Cards, Gold and task contracts, alias vault, relationship verification, temporal and feature contracts, execution and disclosure policies, safe output adapters, stage review logic, experiment reasoning, evidence references, verification receipts, Aetherion and Memsy adapters | Algorithms, parsers, charting, ML fitting, checkpoint primitives, the MCP protocol |

### Libraries

| Domain | P0 | Optional |
|---|---|---|
| Intake and transform | DuckDB, Pandas or Polars, PyArrow, python-calamine | pyjanitor, RapidFuzz, SQLGlot |
| Quality and statistics | Pandera, SciPy, statsmodels | YData Profiling (local reports only) |
| Features | Trusted expression operators, MLForecast | Feature-engine, Featuretools, tsfresh |
| Models | scikit-learn, LightGBM, StatsForecast | CatBoost, AutoGluon, FLAML, Optuna |
| Orchestration and API | LangGraph, Pydantic, FastAPI, SQLite | MCP Python SDK, langchain-mcp-adapters |
| Tracking and charts | SQLite run ledger, Plotly | MLflow (local) |

## Storage

| Store | Contents |
|---|---|
| Private DuckDB + Parquet on EBS | Raw, staged and Gold data, features, exact reports, model artifacts, identity map. Raw files are read-only and outputs are versioned |
| Agent SQLite / FTS5 | Safe context, graph checkpoints, stage state, plan versions, approval requests, sanitized run summaries, public skill library |
| Private run ledger (MLflow optional) | Exact splits, seeds, configurations, metrics, receipts, provenance |
| Memsy (external) | Approved general lessons, confirmed feedback and safe evidence references only |
