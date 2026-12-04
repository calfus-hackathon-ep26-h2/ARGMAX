# Hackathon Plan

Internal planning for the 36-hour build: schedule, infrastructure, access requests and the demo script.

## Schedule

The plan assumes four people working in parallel.

```mermaid
gantt
    title Litmus 36-hour build
    dateFormat  H
    axisFormat  %Hh
    section A: Data preparation
    Gold contract and reference   :a1, 0, 4h
    Data Cards and operators      :a2, after a1, 8h
    Gold verification and publish :a3, after a2, 8h
    Integrate and fix             :a4, after a3, 6h
    Reference and variants        :a5, after a4, 6h
    Stabilize                     :a6, after a5, 4h
    section B: Analysis and ML
    Splits and model contract     :b1, 0, 4h
    Baseline and EDA              :b2, after b1, 8h
    Dynamic features and models   :b3, after b2, 8h
    Iteration and report          :b4, after b3, 6h
    Benchmark and freeze          :b5, after b4, 6h
    Results                       :b6, after b5, 4h
    section C: Graph and Privacy Shield
    State, security, AWS          :c1, 0, 4h
    Sequential graph and gate     :c2, after c1, 8h
    Review, receipts, egress      :c3, after c2, 8h
    End-to-end tests              :c4, after c3, 6h
    Privacy and leakage tests     :c5, after c4, 6h
    Rehearse and teardown         :c6, after c5, 4h
    section D: UI and integrations
    UI and access checks          :d1, 0, 4h
    Review UI and Aetherion stub  :d2, after d1, 8h
    Memsy and Knowledge chat      :d3, after d2, 8h
    Artifact and monitor demo     :d4, after d3, 6h
    Integration tests             :d5, after d4, 6h
    Pitch and fallback            :d6, after d5, 4h
```

### Milestones

| Hour | Milestone |
|---|---|
| 4 | Contracts agreed. ML work starts on the manual reference Gold without waiting for automation |
| 20 | Sequential end-to-end slice running |
| 26 | Full workflow, including approval-driven revision |
| 26–36 | Reserved for integration and testing |

Workstreams C and D carry the heaviest load, so rebalance if the team size differs.

**Cut order if time runs short:**

1. repeated Challenger reviews
2. extra layouts
3. extra tuning
4. parallelism
5. optional MCP tools
6. the second task

Always keep the baseline, Gold verification, the core privacy and review controls, and the evidence report. If Gold automation fails, use the reference Gold explicitly as a fallback rather than claiming success.

## Infrastructure

| Resource | Initial (P0) | Scale-up |
|---|---|---|
| Agent EC2 | `m7i.xlarge`: 4 vCPU, 16 GiB, 100 GB encrypted gp3 | `m7i.2xlarge` if profiling shows the need |
| Data EC2 | `m7i.2xlarge`: 8 vCPU, 32 GiB, 200 GB encrypted gp3 | `m7i.4xlarge`; storage up to 500 GB only if justified |
| Network | VPC, private subnets, security groups, SSM access, no public SSH, isolated data plane | Approved HTTPS bridge for Aetherion |
| IAM and secrets | Separate least-privilege roles; Bedrock invoke permission on the Agent host only; private storage with KMS | Secrets Manager, private S3 backup, ECR |
| Runtime | Linux x86_64, Python 3.11/3.12 (pinned after tests), Docker, prebuilt images | No GPU, SageMaker or RDS required |

## Cost estimate

Mumbai region, Linux on-demand, 72 hours (including setup and rehearsal). All figures are in USD.

| Scenario | Compute | EC2 cost |
|---|---|---|
| Minimum | One `m7i.2xlarge` (needs stronger container isolation) | $30.54 |
| Recommended | `m7i.xlarge` ($0.2121/h) + `m7i.2xlarge` ($0.4242/h) | $45.81 |
| Scale data | `m7i.xlarge` + `m7i.4xlarge` (about $0.8484/h) | $76.36 |

On top of the recommended compute:

| Item | Estimate |
|---|---|
| Storage (300 GB) | about $2.96 |
| Networking and logs allowance | $20 |
| LLM budget | $250 |
| **Total** | **about $319** |

The initial request is $350, with up to $600 in contingency if approved. Compute rates are third-party estimates, so confirm regional pricing, EBS, NAT and endpoint charges, taxes and search costs before submitting. Budget alerts are not a hard cap. Rely on app-level limits, and stop instances after use.

## Access requests

| Request | Details |
|---|---|
| Bedrock models | A Sonnet-class primary model, an optional Opus-class model for hard planning, a smaller fallback. Verify model IDs, region and invoke endpoint |
| LLM quotas | Sequential first, 4–6 concurrent calls later. Target 60 RPM, 300k input TPM and 50k output TPM where available |
| Spend control | Per-run limits on calls, tokens, experiments, revisions and timeouts; central rate limiting; budget alerts at 50% and 90% |
| Aetherion | Dev/test workspace, SDK and docs, custom tool connector, two chat agents, authentication, publishing, approval UI, audit trace |
| Memsy | Sandbox organization, scoped actors and roles, SDK/API keys, ingestion and search, retention and deletion |
| Public research | Approved Tavily or internal search access (1,000–4,000 search credits); cached skill fallback |
| Development | Shared repository, package and container registry access during setup, public or synthetic sample datasets, a teardown owner |

## Pre-event checks

- [ ] Instances provisioned and IAM roles verified
- [ ] Bedrock model call and quotas confirmed
- [ ] Private routing and the isolated compute container tested
- [ ] Aetherion custom tool round trip with a synthetic approval
- [ ] Memsy ingest and retrieval of a scoped, approved event
- [ ] Synthetic reference Gold and expected receipts prepared
- [ ] Pinned dependencies preinstalled for offline use
- [ ] File size, CPU/RAM and end-to-end latency measured

If an API or network path is blocked:

- fall back to the manual skill file, the local monitor and history views, SQLite memory and an approved fallback model
- if no safe LLM access is available, demonstrate the deterministic pipeline and clearly label the missing reasoning integration

## Demo script

1. Upload 2–4 unfamiliar public or synthetic files.
2. Select an objective and an autonomy mode.
3. Resolve an ambiguity with the agent.
4. Review the Gold plan and its verification against the reference.
5. Review the EDA findings and their evidence.
6. Run the baseline, then a feature-led experiment.
7. Show Litmus blocking a future-leaking feature and a raw-data request.
8. Accept and export the artifacts.
9. Check status and approve a stage in the Aetherion Monitor chat.
10. Ask the Knowledge chat about previous runs and retrieve a Memsy lesson.

Show the optional second task only if it is stable.
