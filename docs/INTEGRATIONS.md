# Integrations

The core workflow must keep running if any integration is unavailable. Each integration below has a documented local fallback.

## Aetherion

LangGraph remains the single source of workflow truth. Aetherion provides two chat agents that call the Litmus API.

| Chat | Purpose |
|---|---|
| Litmus Monitor | List authorized runs, show the current stage and status, the approved plan and summary, and pending reviews; collect feedback and approvals |
| Litmus Knowledge | Query previous runs, validated experiments, failures and reusable lessons. Exact metrics come from the run store and qualitative lessons from scoped Memsy memory |

### Proposed tool surface

These tool names are proposals. The actual Aetherion methods have not been verified.

| Read | Write / review |
|---|---|
| `list_runs`, `get_run_status`, `get_stage_plan`, `get_stage_summary`, `get_pending_reviews`, `get_verification_summary` | `submit_feedback`, `approve_stage` (P0), `pause_run` / `resume_run` (P1) |
| `list_experiments`, `compare_experiments`, `get_safe_experiment`, `search_approved_learnings` | None. The Knowledge chat has no arbitrary query, memory-write or code-execution tools |

Rules for every call:

- Each call authenticates the service, the end user and project authorization.
- Mutations include `run_id`, `stage_version`, `approval_request_id`, `action`, `feedback` and an idempotency key.
- Stale or unauthorized actions are rejected.
- Responses contain safe status, reason codes, evidence IDs and review options only.

### Prerequisites

- dev and test workspaces
- SDK and documentation access
- custom typed HTTP or MCP tools
- service credentials and role mapping
- a human approval UI and audit traces
- model quotas and timeout limits
- approved network reachability from Aetherion to the Litmus status and review API (SSM access alone is not an integration endpoint)

**Fallback:** the Litmus Streamlit monitor, review and history views.

## Memsy

Memory holds useful learnings. It is not the source of truth for exact measurements or approvals.

```mermaid
flowchart LR
    A["Candidate learning"] --> B["Verify"] --> C["Scope"] --> D["Review"] --> E["Privacy Shield"] --> F["Ingest"] --> G["Retrieve in scope"] --> H["Revalidate"]
```

```yaml
event: verified_experiment_learning
scope: team
source: RUN_01 / EXP_03
status: verified_for_this_run
learning: "Short and long historical windows were compared."
evidence_ref: SAFE_RECEIPT_09
approved_for_sharing: true
```

This is an illustrative internal event, not the actual Memsy SDK shape.

Rules for stored lessons:

- Source IDs must not reveal sensitive identities.
- Stale lessons are corrected or revoked after upstream revisions.
- Session grouping alone is not authorization. Access uses approved actors, roles, scopes and project mapping.
- Failed experiments are stored as evidence, not as universal rules.

**Prerequisites:**

- a sandbox organization
- scoped actors and roles
- SDK/API credentials
- ingestion and search quotas
- extraction status and source metadata
- correction, deletion and retention policies
- company approval for external processing

**Fallback:** local SQLite/FTS5 with source-linked, verified lessons.

## NoDory

[NoDory](https://github.com/calfus-hackathon-ep26-h2/Mobius-Private) is a self-improving layer for AI agents. It runs a versioned agent against a fixed task set, scores the results, uses [GEPA](https://github.com/gepa-ai/gepa) to propose better instructions or skills, replays the same tasks against each candidate and validates the winner on held-out tasks. Every change is stored with its evidence, and nothing is promoted without human approval and a rollback path.

Litmus already keeps versioned planning prompts and Markdown skills, and it already requires a review at every stage. NoDory can improve those prompts and skills offline without changing the workflow.

```mermaid
flowchart LR
    A["Litmus prompt or skill vN"] --> B["Replay fixed task set"] --> C["Score with Litmus checks"] --> D["GEPA proposes vN+1"] --> E["Validate on held-out tasks"] --> F["Human review"] --> G["Publish vN+1 or keep vN"]
```

### What Litmus provides

| Input | Source in Litmus |
|---|---|
| Versioned components | Planning prompts and domain or modelling skills from the public skill library |
| Task set | 20–50 synthetic or public cases (Data Card, objective, expected plan), split into train and held-out |
| Evaluator | Existing deterministic checks: operator plan validity, temporal and leakage rules, receipt status. An LLM judge is optional |
| Traces | Sanitized run summaries and stage outcomes only |

### What NoDory returns

- a candidate component version and its diff
- scores for each task against the current version, on train and held-out tasks
- the stored evidence for the change: the failures it targets, the predicted fixes and the observed results

Rules:

- NoDory runs offline against the Agent Service, never inside a live run.
- Inputs pass through the outbound policy gate like any other external call. Raw values, the alias vault and the private run ledger are never sent.
- A candidate is published to the skill library only after a Litmus reviewer approves it. The previous version stays available for rollback.
- Held-out tasks are never shown to the optimizer.

**Prerequisites:**

- a frozen task set and the evaluation rubric
- a callable entry point for the planning step that takes a component version
- Bedrock model access for the proposer and judge, inside the same quotas

**Fallback:** keep the manually written prompts and skills.

## Web research

Domain research uses an approved Tavily API or an internal web-search tool through the outbound policy gate. Results are cached, and a manually written skill file serves as the fallback.

## Local MCP tools

Only free, open-source, self-hosted tools are considered for data processing. A local MCP process is not a privacy boundary in its own right.

| Candidate | Useful for | Decision |
|---|---|---|
| MCP AutoML | DuckDB, PyCaret, SQL, model training | P1 evaluation; no arbitrary query or preview to the LLM |
| DevRay DataLab | Data quality, preprocessing, model comparison | P1; test dependencies, temporal split and outputs |
| AI Data Science Team | Cleaning, EDA and feature-engineering patterns | Review for code reuse only, not as a second agent |
| MotherDuck MCP | Local DuckDB SQL and inspection | Development on synthetic data; prefer native operators |
| Jupyter MCP | Notebook execution and reproducible scripts | Stretch goal; unrestricted code risk |
| MLflow MCP | Trace tools and feedback | Optional, with filtered read views |
| AutoGluon Assistant | End-to-end ML agent | Benchmark on public or synthetic data only |

**Evaluation gate (60–90 minutes in total):**

- pinned release, license and dependencies
- local and offline runtime
- no hidden telemetry
- allowed paths, typed parameters and result interception
- a smoke test on synthetic data, including a forced raw-row request and a forced error

If a tool fails any check, Litmus uses the native Python library instead. No candidate becomes a P0 dependency unless it clearly saves time.
