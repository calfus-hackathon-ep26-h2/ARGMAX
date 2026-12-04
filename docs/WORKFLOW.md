# Workflow

A **stage** is a meaningful unit of work. A **task** is a smaller executable action inside a stage. Every stage produces a versioned artifact and ends in a review.

## Stages

```mermaid
flowchart LR
    C["Context"] --> P["Prepare"]
    P --> A["Analyze"]
    A --> M["Model"]
    M --> D["Deliver"]
    G(["Existing Gold"]) -. "contract validated" .-> A
```

| Stage | Inputs → outputs | Minimum acceptance |
|---|---|---|
| Context | Objective and safe source cards → confirmed task, constraints, availability | Ambiguities are resolved or the run is blocked; no private context goes to research |
| Prepare | Files and Gold contract → versioned Gold, transformation plan, receipts | Unique grain, key coverage, reconciliation, temporal checks |
| Analyze | Approved Gold → charts, evidence, hypotheses | Every claim traces to a local computation; facts are kept separate from hypotheses |
| Model | Gold, split plan and feature plan → models, metrics, feature lineage | Fair baseline, validation iterations, locked final test |
| Deliver | Accepted stage versions → exports, safe learnings | User review; exact artifacts stay private; only approved items go to memory |

Supported journeys are Prepare only; Prepare and Analyze; the full Prepare, Analyze and Model workflow; or starting from an existing Gold dataset.

## Context and Data Cards

Users provide:

- the objective and the files
- the output grain (or confirm a proposed one)
- the target definition, time column and horizon
- entity keys, the metric, data availability and business rules

If something is unclear, Litmus asks a question rather than inferring silently.

Uploads go directly to the private Data Service. Original files are kept read-only, parsed with Calamine, Pandas or Polars, converted to Parquet and fingerprinted. Table and column identifiers are mapped to stable, project-scoped aliases.

| Data Card component | Example of an approved description |
|---|---|
| Structure | `T01`, `F01` identifier, `F02` date, `F03` numeric quantity |
| Semantics | Transaction grain, possible target, unit class, availability; user-confirmed where unclear |
| Statistics | Coarse missingness, zero frequency, distribution shape, cardinality bands. Exact statistics stay private |
| Relationships | `T01.F01 → T02.F01`, candidate many-to-one, supported by local overlap and uniqueness evidence |
| Task | Forecast four weeks ahead at entity × location × week |

### Task contract

```yaml
project_id: PRJ-01
task: forecasting
domain: retail
grain: [F_ENTITY, F_SITE, F_WEEK]
horizon: 4 weeks
target: F_QTY
availability: { F_QTY: reported_history }
known_future: [F_CALENDAR]
unknown: [F_ACTUAL_STOCK]
metric: WMAPE
selected_stages: [prepare, analyze, model]
autonomy: { prepare: collaborative, analyze: stage_auto }
```

### Domain research

Domain research works like this:

- Litmus generates generic questions from approved task semantics and sends them through the policy gate to an approved search API.
- Source-linked facts, candidate feature drivers and modelling techniques are extracted into versioned Markdown skills.
- Results are cached in SQLite/FTS5; no vector database is needed.
- Retrieved text is untrusted. It cannot grant permissions, change instructions or authorize disclosure.

## Bronze → Silver → Gold

Preparation follows a Scout → Architect → Challenger → Worker → Verifier pattern over a constrained transformation language.

| Step | What happens |
|---|---|
| Scout / intake | Recognize supported layouts (single header, month columns, multi-row headers), check parse quality, reject unsupported inputs |
| Silver | Cast, rename, reshape, normalize dates, detect nulls; deduplicate only under confirmed business rules; keep lineage |
| Gold design | The Architect proposes the target, grain, relationships, aggregation, label cutoff and missing-period semantics. The Challenger reviews the major risks |
| Relationships | Check type compatibility, key uniqueness, overlap and cardinality locally; ambiguous keys need user confirmation |
| Execution | Compose allowlisted operators and compile them to trusted SQL or native functions; check each output; bounded repair retries |
| Gold validation | Schema, unique grain, row counts, join coverage, reconciliation, point-in-time constraints, comparison against a reference |
| Publish | Versioned Gold Parquet, data dictionary, transformation JSON/SQL, quality report, verification receipts |

**P0 operator families:**

- select, rename and cast
- filter
- reshape and unpivot
- deduplicate under confirmed keys
- aggregate
- exact-key join and as-of join
- date and calendar expressions
- safe arithmetic and conditional expressions
- lag and rolling transformations
- validation helpers

### Example: catching a fan-out join

Joining five sales transactions directly to seven inventory snapshots for one product, store and week produces 35 rows. The corrected plan:

1. Aggregate sales to weekly grain.
2. Attach the inventory snapshot as known at the forecast origin.
3. Verify quantity totals and key uniqueness.

```yaml
step_id: JOIN-04
input_versions: [SALES_2, MASTER_1]
operator: join
expected_cardinality: many_to_one
checks: [grain_unique, target_reconciled, coverage]
result: pass
output_artifact: GOLD_3
code_hash: ...
```

A receipt records which checks were performed. It does not prove that every business rule is correct. Exact counts and paths stay private; only approved status and coarse diagnostics leave the data plane.

## Analysis

Analysis is a deliverable in its own right and the shared reasoning base for modelling.

| Area | Local computation |
|---|---|
| Quality | Missingness, duplicates, invalid types, coverage, suspicious outliers |
| Distribution | Histograms, quantiles, skew, zero frequency |
| Relationships | Correlation and association measures, with missingness and confounding flagged; no causal claims |
| Temporal | Trend, seasonality, autocorrelation, intermittency, gaps, drift |
| Domain | Observed patterns related to approved domain skills, stated as sourced hypotheses |
| Model diagnostics | Error by segment and horizon, residuals, feature importance, robustness |

```yaml
finding_id: FIND-12
status: hypothesis            # observed | hypothesis | confirmed_business_fact
evidence: [PROFILE_07, CHART_04]
summary: "Intermittent observations may merit a sparse-demand model."
limitation: "Zero demand and unavailable products are not yet distinguished."
next_action: "Confirm meaning of zero periods; compare a baseline."
```

Reporting rules:

- Every report statement either links to an evidence ID or is marked as a hypothesis.
- Exact values and model comparisons come from deterministic templates.
- Charts are rendered locally for authorized users and are never uploaded to external models.

## Human review

Two autonomy modes are available at every meaningful stage. Both keep mandatory policy gates and escalate blockers.

| | Collaborative | Stage-autonomous |
|---|---|---|
| Before the stage | Propose a plan and wait for approve, revise or reject | Plan internally and run allowed work; ask if blocked |
| During the stage | Escalate risky plan changes | Escalate ambiguity or restrictions |
| After the stage | Show actions, results, evidence, issues and the next plan | Same; never proceed without review |
| User actions | Approve, revise the current or an upstream stage, stop, clarify | Same |

A fully autonomous mode, which skips routine gates when the user opts in, is planned for P1.

### How feedback is handled

- Confirmed business facts and user preferences take priority.
- Hypotheses need evidence.
- When feedback conflicts with sound method, such as random splits for forecasting, Litmus explains the concern and offers alternatives.
- Privacy and leakage policies cannot be bypassed by feedback.
- Each piece of feedback is recorded with its category, author, scope, evidence, status and decision.

### Stage states

```mermaid
stateDiagram-v2
    [*] --> PLANNED
    PLANNED --> WAITING_PLAN_APPROVAL: collaborative
    PLANNED --> RUNNING: stage-autonomous
    WAITING_PLAN_APPROVAL --> RUNNING: approved
    RUNNING --> BLOCKED: needs human
    BLOCKED --> RUNNING: clarified
    RUNNING --> WAITING_RESULT_REVIEW
    RUNNING --> FAILED
    WAITING_RESULT_REVIEW --> ACCEPTED
    WAITING_RESULT_REVIEW --> PLANNED: revise
    WAITING_RESULT_REVIEW --> STOPPED
    ACCEPTED --> STALE: upstream change
    STALE --> PLANNED
```

- Each stage stores its `stage_version`, `plan_hash`, artifact IDs, feedback and decision.
- An upstream change to the target or a join marks downstream artifacts as stale. Old versions are archived and only the affected stages rerun.
- Approvals are bound to the run, stage version, request ID and authorized identity. Duplicate or stale approvals are rejected.
- Review gates use LangGraph `interrupt()` and `Command(resume=...)` with a persistent SQLite checkpointer. Side-effecting jobs are kept separate from interrupt nodes because resumed nodes can restart.
- A single review controller handles all pauses. Workers return `needs_human` instead of pausing on their own.
