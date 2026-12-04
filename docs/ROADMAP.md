# Roadmap

**P0** means required for the integrated demonstration. **P1** is attempted only after the sequential end-to-end slice and the safety checks pass.

## Scope

| Workstream | P0 | P1 / Future |
|---|---|---|
| Prepare | Data Cards, bounded inputs, composable operators, reference Gold, receipts | More layouts, fuzzy keys, connectors |
| Analyze and ML | EDA, baseline plus two approaches, dynamic features, leakage checks, one follow-up, report | Transfer task, deeper feature engineering and tuning, more models |
| Governance and review | Isolation, Privacy Shield, payload audit, two autonomy modes, stage versions, reviews, canary tests | Fully autonomous mode, formal differential privacy |
| Execution | Sequential LangGraph worker, typed job contract, retries, checkpoints | Parallel `Send`, bounded compute pool |
| Integrations | Aetherion Monitor and Knowledge, Memsy learnings, domain research or cache | Notifications, more connectors, MCP adapter, NoDory prompt and skill optimization |

### Out of scope for V1

- ERP and API connectors, arbitrary spreadsheets, OCR, entity resolution, streaming, distributed ETL
- open-ended BI chat and causal claims
- every ML task, deep learning, production serving, exhaustive tuning
- formal differential privacy, compliance certification, unrestricted Python execution

## Generalization

Litmus treats three things as separate:

- the business domain (retail, automotive, maintenance)
- the ML task (forecasting, classification, regression)
- reusable operations (joins, rolling windows, model fitting)

P0 covers one primary domain plus a renamed and restructured variant of the same input. P1 attempts transfer to a maintenance classification or RUL regression task. Universal support is not claimed.

## Acceptance tests

| Area | Required evidence |
|---|---|
| Gold correctness | Reference grain and target reconciliation; correct join relationships; duplicates and coverage explained; renamed-schema variant |
| Analysis | Every finding backed by local evidence; uncertain findings labeled; report reproducible from stored artifacts |
| ML | Same horizons and splits for all approaches; at least one feature-led revision; MAE, WMAPE and bias; final test run once after freeze |
| Temporal safety | Future actuals rejected; multi-step horizon tested; train-only fitting; perturbation test |
| Privacy | Planted personal and commercial canaries never appear in outbound requests, search, memory, chat or telemetry; raw requests blocked; errors sanitized; injection and repeated-query tests |
| Human control | Both modes pause correctly; corrections produce revised plans and receipts; stale approvals are rejected; upstream changes invalidate downstream artifacts |
| Reliability | Checkpoint resume without duplicate effects; bounded failed jobs; reproducible artifacts |
| Integrations | Aetherion status and approval; Knowledge chat retrieves a Memsy lesson with provenance, or the local fallback is shown |

## Open decisions

- [ ] Team size and workstream ownership
- [ ] Demo dataset, task, horizon and input size limits
- [ ] Precision of approved summaries and group-size thresholds
- [ ] AWS account, region, Bedrock model IDs and quotas
- [ ] Aetherion tool, authentication and network details
- [ ] Memsy scope and retention policy
- [ ] Internal integration judging requirements
